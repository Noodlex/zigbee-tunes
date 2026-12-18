# DECISIONS — Choix techniques et justifications

Ce fichier garde la trace des décisions structurantes du projet et leur "pourquoi".
À mettre à jour à chaque choix non-trivial.

---

## D-001 — Stack Node.js + TypeScript

**Date :** 2026-05-20
**Statut :** Acté
**Décision :** Backend en Node.js 20 LTS + TypeScript strict.

**Pourquoi :**
- Zigbee2MQTT lui-même est écrit en Node.js + TypeScript. Rester proche
  techniquement de l'outil qu'on étend simplifie : compréhension du code source,
  réutilisation des libs (`mqtt.js`), et possibilité future de fusionner ou
  contribuer en amont.
- L'utilisateur a déjà une expérience JS/TS.
- Écosystème MQTT mature : `mqtt.js` est la lib utilisée par Z2M, éprouvée
  contre Mosquitto et tous les brokers HA.

**Alternatives écartées :**
- Java / Spring Boot : alourdit l'image Docker (~250 MB vs ~80 MB), aucun
  précédent d'add-on HA significatif en Java, communauté HA peu réceptive.
- Python : excellent fit HA mais l'utilisateur ne connaît pas et apprendre
  en parallèle d'un projet réel multiplie le risque.
- Go : binaire ultra-léger mais courbe d'apprentissage et écosystème HA
  moins fourni que Node.
- Bun / Deno : intéressants mais moins matures pour les libs MQTT/SQLite
  spécifiques. À reconsidérer dans 1-2 ans.

---

## D-002 — Pas de vrai Z2M dans le docker-compose de la Phase 0

**Date :** 2026-05-20
**Statut :** Acté pour la Phase 0
**Décision :** Le docker-compose contient uniquement Mosquitto. Le rôle de
Z2M est joué par un script simulateur Node.js qui publie les payloads
discovery sur le topic source.

**Pourquoi :**
- Zigbee2MQTT a besoin d'un dongle Zigbee USB physique (passthrough host)
  pour fonctionner. Aucun simulateur Zigbee logiciel n'existe officiellement.
- Tester en isolation impose donc de simuler la sortie MQTT de Z2M, pas
  Z2M lui-même.
- Cela isole le test de toute dépendance hardware et permet une boucle
  d'itération rapide.

**Conséquence :**
- Quand la Phase 0 sera validée, étape suivante : capturer des payloads
  réels via `mosquitto_sub` sur le vrai Z2M de l'utilisateur, les comparer
  aux fixtures du simulateur, ajuster si nécessaire.

---

## D-003 — Scripts POC exécutés sur l'hôte, pas en Docker

**Date :** 2026-05-20
**Statut :** Acté pour la Phase 0
**Décision :** Mosquitto tourne dans Docker, mais `simulator`, `proxy` et
`verifier` tournent directement sur la machine de dev via `tsx`.

**Pourquoi :**
- Phase 0 = phase d'itération rapide. Rebuilder une image Docker à chaque
  modification du proxy ralentirait inutilement le cycle.
- Mosquitto n'a aucune raison de tourner sur l'hôte (zéro dépendance utile),
  donc on le containerise.
- Quand le proxy sera stabilisé (fin Phase 1), on le containerisera pour
  la distribution add-on HA.

---

## D-006 — Le helper propose plusieurs stratégies, jamais une valeur unique

**Date :** 2026-05-20
**Statut :** Acté — à implémenter en Phase 2/3 (helper UI), à anticiper
dans le modèle de données dès la Phase 1.
**Décision :** Quand l'utilisateur sélectionne un groupe d'ampoules pour
créer une règle de normalisation, le helper ne suggère **jamais une valeur
unique**. Il propose au minimum 3 stratégies avec leurs trade-offs explicites :

1. **Intersection** — plage que TOUTES les ampoules supportent
   physiquement. Honnête mais conservatrice. Aucune saturation.
2. **Majorité (mode)** — plage du sous-groupe le plus représenté dans
   la sélection. Les minorités saturent aux extrêmes.
3. **Union** — plage la plus large possible. Plusieurs ampoules
   sautireront aux deux bouts. UI HA uniforme mais peu fidèle.

Plus une option **Personnalisée** où l'utilisateur entre des valeurs libres.

**Pourquoi :**
- Un parc d'ampoules est rarement homogène. Forcer l'intersection
  pénalise injustement la majorité quand quelques ampoules ont des
  capacités physiques élargies (ou réduites).
- L'utilisateur doit comprendre ce qu'il choisit — chaque stratégie
  vient avec une phrase explicite sur l'effet pour les minorités.
- Évite l'effet "magic number" où l'utilisateur applique une
  recommandation sans saisir pourquoi.

**Conséquence pour le modèle de données :**
- Le champ `targets` d'une règle est toujours une **liste explicite**
  (jamais "all" implicite). Patterns acceptés : IEEE addresses
  individuelles, `@group:<nom>`, `@vendor:<nom>`, `@model:<nom>`, `*`.
- Une `priority` numérique permet de cumuler plusieurs règles : la
  plus spécifique l'emporte sur la plus générale.

---

## D-005 — Yarn 4 (Berry) via Corepack, linker node_modules

**Date :** 2026-05-20
**Statut :** Acté
**Décision :** Le package manager est **Yarn 4** (alias Berry), bootstrappé
automatiquement par **Corepack** (intégré à Node 16.10+). Le linker est
configuré sur `node-modules` (pas PnP) dans `.yarnrc.yml`.

**Pourquoi Yarn 4 plutôt que npm :**
- Résolveur de dépendances plus fiable et plus rapide.
- `yarn dlx` (équivalent `npx`) sans pollution du registre global.
- Workspaces natifs propres — utile quand on aura backend + frontend.
- L'écosystème Z2M / Home Assistant n'est lié à aucun package manager
  spécifique, donc le choix est libre.

**Pourquoi Corepack plutôt qu'installation globale :**
- Le champ `packageManager` dans `package.json` pinne la version exacte.
- Tout dev qui clone le repo a automatiquement la bonne version de Yarn
  sans rien installer (Corepack télécharge à la volée).
- Reproductibilité parfaite, zéro friction.

**Pourquoi `nodeLinker: node-modules` et pas PnP :**
- Compatibilité maximale avec `tsx`, les outils tiers et VS Code (pas de
  SDK PnP à configurer).
- PnP a des avantages réels (perf, isolation stricte) mais ajoute du
  setup pour zéro gain visible sur un POC de cette taille.
- Décision révisable plus tard si la perf devient un goulot.

---

## D-004 — Anti-loop par cache mémoire de payload

**Date :** 2026-05-20
**Statut :** Acté pour la Phase 0
**Décision :** Le proxy garde une `Map<topic, string>` du dernier payload
publié par topic. Si un message entrant produit un payload sérialisé
identique au dernier publié, on ne republie pas.

**Pourquoi :**
- Évite la boucle infinie si jamais le topic source et le topic cible
  finissaient par se croiser (config utilisateur erronée, multiple
  instances du proxy, etc.).
- Réduit le bruit MQTT inutile.
- Trivial à implémenter, suffit pour Phase 0.

**Limite :** mémoire perdue au redémarrage. C'est volontaire : au démarrage
le proxy republie de toute façon tous les retained, c'est cohérent.

---

## D-007 — L'image de l'app est construite en CI et publiée sur ghcr.io

**Date :** 2026-12-18
**Statut :** Acté (depuis 1.4.6)
**Décision :** `config.yaml` déclare `image: "ghcr.io/noodlex/zigbee-tunes"`,
un manifeste multi-arch (amd64 + aarch64). `.github/workflows/builder.yaml`
la construit avec les actions officielles `home-assistant/builder` — un
runner natif par architecture, signature Cosign — et la publie au push d'un
tag `vX.Y.Z`. Les pull requests et `main` construisent les deux architectures
sans rien pousser. Le Supervisor télécharge l'image ; il ne construit plus
rien sur la machine de l'utilisateur.

**Pourquoi :**
- Jusqu'à 1.4.5 l'app n'avait pas de clé `image:` : chaque installation et
  chaque mise à jour exécutait tout le Dockerfile chez l'utilisateur — deux
  `yarn install` complets, `tsc`, `vue-tsc -b && vite build`, les deux premiers
  étages en parallèle via BuildKit. Le 2026-12-18, la mise à jour 1.4.4 → 1.4.5
  sur un Raspberry Pi de ~3,8 Go de RAM a fait monter `dockerd` à 1,46 Go, le
  swap à 100 %, figé Home Assistant ~15 minutes et fini par une coupure de
  courant. Une mise à jour qui peut faire tomber l'hôte n'est pas acceptable,
  quoi qu'elle apporte.
- La documentation développeur de Home Assistant
  (developers.home-assistant.io/docs/apps/publishing) recommande les images
  pré-construites et réserve le build local aux essais.
- La forme manifeste multi-arch (pas de `{arch}` dans le nom) est celle de
  `home-assistant/apps-example` : un seul package à rendre public, un seul nom
  dans `config.yaml`.
- Le build local n'était reproductible qu'autant que le réseau de
  l'utilisateur : il clonait `main` depuis GitHub à l'installation. L'image
  publiée est construite une fois depuis le tag, et tout le monde exécute les
  mêmes octets.

**Conséquences :**
- **L'ordre devient une règle de release.** Le Supervisor lit `config.yaml`
  sur `main` ; s'il annonce une version dont l'image n'existe pas encore, la
  mise à jour échoue (l'app en cours n'est pas touchée, mais l'utilisateur
  voit une erreur). L'image d'une version doit donc être publique **avant** que
  `config.yaml` à cette version n'arrive sur `main` : tagger la tête de la PR
  de release, attendre la publication, puis merger. Le check `Published image
  is pullable` l'impose — il inspecte `<image>:<version>` anonymement, comme le
  Supervisor, et échoue sur une PR tant que le tag n'a pas été publié.
  Procédure dans `CONTRIBUTING.md` → « Releasing ».
- **Le package ghcr.io doit être public.** Poussés depuis ce dépôt public, les
  packages sont apparus publics dès la première release (1.4.6), sans étape
  manuelle. La visibilité reste modifiable à la main dans les réglages du
  package, et le même check échoue si l'un d'eux devient privé.
- **`/data` survit au changement.** Le Supervisor indexe le dossier de données
  d'une app sur son slug (`path_apps_data/<slug>`), pas sur son image ; une
  mise à jour remplace l'image et laisse le dossier tel quel, qui n'est
  supprimé qu'à la désinstallation. Passer d'un build local à une image
  téléchargée est une mise à jour ordinaire : les règles SQLite sont
  conservées, et l'ancienne image locale et son cache de build sont nettoyés.
- **Le devcontainer télécharge aussi.** Pour tester un changement non publié
  dans un vrai Supervisor, retirer `image:` localement pour qu'il reconstruise
  le Dockerfile (voir `CONTRIBUTING.md`).
- Le Dockerfile de l'app continue de cloner ses sources à `ZIGBEE_TUNES_REF`
  plutôt que de passer à un contexte racine, pour que le Supervisor puisse
  encore le construire lors de ce test local. Le CI passe le tag.
- Le `Dockerfile` standalone (docker compose) reste construit par qui le lance.
  Il n'exécute plus `vue-tsc` — le CI vérifie les types sur le même commit — ce
  qui retire l'étape la plus lourde de son pic.

**Alternatives écartées :**
- Publier à chaque push sur `main` quand la version change : laisse une
  fenêtre où `config.yaml` est en ligne et l'image ne l'est pas.
- L'ancienne action tout-en-un `home-assistant/builder` : dépréciée depuis
  2026.02 et vouée à disparaître.
- Des noms par arch (`{arch}-zigbee-tunes`) dans `config.yaml` : fonctionne,
  mais deux packages publics à garder synchrones au lieu d'un manifeste.
