---
name: regles-lemlist
description: >
  Règles de structure de Romain pour toute campagne Lemlist, multicanale ou email seul :
  tout en test A/B, condition « a ouvert » après chaque email puis « a cliqué » si ouvert,
  les cliqueurs sortent de la campagne, emails aérés avec une phrase par ligne. À appliquer
  dès qu'on crée, structure, relit ou corrige une campagne Lemlist (« monte la campagne »,
  « fais la séquence », « vérifie la structure », « règles lemlist »). Prime sur
  outbound-campaign-architect et copy-lemlist pour l'arbre et la mise en forme.
---

# Règles Lemlist de Romain

Ces règles valent pour **toutes** les campagnes, multicanales ou email seul.
Elles fixent l'arbre et la mise en forme. Le fond du copy reste à copy-lemlist et
cold-email-writer ; les canaux et délais à outbound-campaign-architect.
En cas de conflit sur l'arbre ou la mise en forme, ce fichier gagne.

## 1. Chaque campagne est un test A/B
- Chaque étape qui porte un texte (emails principaux, relances, messages LinkedIn) a
  une version B.
- B teste **une seule** vraie différence : objet, accroche, lien ou question de fin.
  Jamais A identique à B, jamais deux changements à la fois.
- Noter dans le journal du client ce que chaque B teste, pour pouvoir lire le résultat.

## 2. Conditions systématiques : ouverture, puis clic
Après **chaque** email, dans cet ordre :

```
Email N
└─ a ouvert ? (emailsOpened, attente « within » quelques jours)
   ├─ non → Email N+1 (nouvel objet, nouveau fil : il n'a pas lu le N)
   └─ oui → a cliqué ? (emailsClicked)
      ├─ oui → branche vide : le contact sort de la campagne
      └─ non → relances de la branche « ouvert » (même fil, objet vide)
```

- **Les cliqueurs sortent** : c'est voulu. La branche « a cliqué » reste **vide**, on
  n'y ajoute aucune étape. Le suivi des cliqueurs se fait hors séquence (appel,
  CRM).
- L'email N+1 n'est lu que par quelqu'un qui n'a pas lu le N : il peut reprendre le
  même pitch et doit tenir seul.
- Les relances s'adressent à quelqu'un qui a ouvert : elles changent d'angle, la
  dernière est un mail de rupture poli qui laisse la porte ouverte.
- Une réponse arrête toujours la séquence.
- Multicanal : la même paire de conditions suit chaque email ; les étapes LinkedIn
  gardent leurs propres conditions (invitation acceptée, etc.).
- L'ouverture est un signal bruité (préchargement Apple Mail, scanners). Romain garde
  la condition quand même : ne pas la retirer, juger les versions au clic et à la
  réponse plutôt qu'à l'ouverture.

## 3. Emails aérés
- **Une phrase par ligne.**
- Une ligne vide entre chaque idée.
- Phrases courtes, pas de bloc de texte.
- Les règles de style propres au client (gras, liens, variables, signature) se lisent
  dans son repo avant d'écrire.

## 4. Par l'API
- Condition : `POST /sequences/{seqId}/steps` avec `type: "conditional"`,
  `conditionKey` (`emailsOpened` puis `emailsClicked`), `delayType: "within"`, `delay`.
  La réponse donne `conditions[]` : branche « oui » puis branche fallback (« non »).
  Créer les étapes de chaque branche dans son `sequenceId`.
- A/B : `POST .../steps/{stepId}/ab-test` (copie A en B), puis `PATCH` même chemin
  avec `subject` + `message`.
- 20 requêtes / 2 s. Relire ensuite avec `GET /campaigns/{cid}/sequences`.

## 5. Contrôle avant de rendre la main
- [ ] Chaque étape à texte a une B différente de A, sur un seul élément.
- [ ] Chaque email est suivi de « a ouvert » puis, côté oui, de « a cliqué ».
- [ ] Toutes les branches « a cliqué → oui » sont vides.
- [ ] Les relances sont dans le même fil (objet vide), la dernière est une rupture.
- [ ] Chaque email : une phrase par ligne, une ligne vide entre les idées.
- [ ] Aucune étape écrite, lancée ou modifiée dans Lemlist sans le go de Romain sur
  l'opération exacte.
