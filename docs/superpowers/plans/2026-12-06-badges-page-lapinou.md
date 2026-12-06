<!-- SPDX-License-Identifier: MIT -->
# Les badges sur la page LapiNou : plan d'implémentation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** une vue « Badges » (`#badges`) sur la page LapiNou du lapin, qui fait tout ce que fait la
carte « RFID tags » de `avance.html`, en français.

**Architecture:** du JavaScript dans `image/core/usr/www/lapinou/app.js` (ses outils `call`, `el`,
`run`, `say`, `t`), une section `view-badges` dans `index.html`, les textes dans `fr.json`. Aucun
programme neuf : la vue appelle les `cgi-bin/rfid_*`, `clear_rfid`, `lapinlibre/tag_action`,
`lapinlibre/status`, `sound_list`, `moods_list`, `stories_list` existants.

**Tech Stack:** JavaScript sans dépendance, unittest (`tests/image/test_lapinou_web.py`), un faux
lapin en Python pour l'essai dans le navigateur.

**Spec:** `docs/superpowers/specs/2026-12-06-badges-page-lapinou-design.md`

## Global Constraints

- Toute valeur va dans la page comme texte (`textContent`, attributs) ; jamais `innerHTML` (test).
- Changements en POST, lectures en GET ; mêmes paramètres que l'ancienne page (`app.js` l. 612-949).
- Tous les textes dans `fr.json`, préfixe `badges.` ; aucun texte en dur dans `app.js`.
- Page entière (LapiNou + `avance.html`, `app.js`, `style.css`) sous 150 Ko ; 125 Ko aujourd'hui.
- Un mot de passe d'appel n'est jamais affiché ni renvoyé dans la page.
- `avance.html` et `app.js` de LapinLibre inchangés.
- Commits avec `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

- Un nom de badge avec `<b>`, guillemets ou accents : affiché tel quel, en texte.
- Un badge oublié depuis un autre navigateur pendant que l'éditeur est ouvert : l'éditeur se ferme
  au prochain rafraîchissement de la liste.
- La page rechargée pendant l'apprentissage : le compte à rebours reprend d'après `learning_left`.
- Quitter la vue (`#accueil`) pendant l'apprentissage : la minuterie de la vue s'arrête.
- Le lapin refuse (application en cours, mot de passe manquant) : le message du lapin s'affiche
  dans le résultat de la vue, rien ne casse.

---

### Task 1: la vue, la navigation et les tests statiques

**Files:**
- Modify: `image/core/usr/www/index.html` (lien `#badges` dans `nav`, section `view-badges`)
- Modify: `image/core/usr/www/lapinou/app.js` (`route()`, `renderBadges()` vide)
- Modify: `image/core/usr/www/lapinou/fr.json` (`nav.badges`, `badges.title`, `badges.intro`)
- Test: `tests/image/test_lapinou_web.py` (`FilesTest.test_texts_come_from_fr_json`)

**Interfaces:**
- Produces: `#view-badges` contenant `#badges-panel` ; `route()` montre `view-badges` pour
  `#badges`, met `aria-current` sur `[data-nav="badges"]`, appelle `badges.open()` ; en quittant la
  vue, `badges.leave()` (arrête la minuterie).

- [ ] **Step 1: test** — dans `test_texts_come_from_fr_json` : `assertIn('href="#badges"', page)`,
  `assertIn('id="view-badges"', page)` ; ajouter à la liste des programmes vérifiés `rfid_start_record`,
  `rfid_stop_record`, `rfid_list_ext`, `rfid_rename`, `rfid_assign_karotz`, `rfid_assign_url`,
  `rfid_test_url`, `rfid_unassign`, `rfid_delete`, `clear_rfid`, `lapinlibre/tag_action`,
  `sound_list`, `moods_list`, `stories_list` ; clés fabriquées : `badges.color.<code>` pour les
  codes de `TAG_COLORS`, `badges.kind.<valeur>` pour chaque action de `TAG_KINDS` (l'endpoint
  avec `/` remplacé par `_`).
- [ ] **Step 2:** `python -I -B tests/image/test_lapinou_web.py FilesTest` → FAIL.
- [ ] **Step 3:** le lien, la section, `route()`, les textes de base ; `TAG_COLORS` (codes 1-10, 51)
  et `TAG_KINDS` (`tts`, `sound`, `sound_control`, `leds`, `ears`, `ears_reset`, `ears_random`,
  `sleep`, `wakeup`, `snapshot`, `apps/clock`, `apps/moods`, `stories`, `url`) déclarés.
- (Pas de commit séparé : les étapes 2-3 passent avec la Task 2.)

### Task 2: apprentissage, liste et éditeur

**Files:**
- Modify: `image/core/usr/www/lapinou/app.js` (objet `badges`), `fr.json`, `lapinou/style.css`

**Interfaces:**
- Consumes: Task 1.
- Produces: `badges = { open(), leave(), refresh(), learning(untilMs), edit(tag), close() }`.

- [ ] **Step 1:** apprentissage : boutons Apprendre / Arrêter, compte à rebours ; tant qu'il dure,
  toutes les 3 s `rfid_list_ext` et `lapinlibre/status` (`learning_left`) ; `open()` lit
  `learning_left` d'abord.
- [ ] **Step 2:** liste : une carte par badge (nom ou `badges.noname`, identifiant, type en
  minuscules, `badges.color.<code>`, action en mots : `badges.act.none|url|karotz`), bouton
  Modifier ; `badges.empty` si vide ; éditeur fermé si son badge a disparu.
- [ ] **Step 3:** éditeur : nom + couleur → `rfid_rename` ; liste Action, champs de l'action choisie
  seuls visibles ; `lapinlibre/tag_action` remplit les champs ; listes de sons, humeurs, histoires ;
  Donner (`rfid_assign_url` ou `rfid_assign_karotz` avec `btoa("/cgi-bin/<kind>?<query>")`) ;
  Tester l'appel (`rfid_test_url`, réponse dans un `pre.log`, `badges.test_empty` si vide) ;
  Retirer l'action ; Oublier (après `confirm`) ; Fermer ; Tout oublier (`clear_rfid` après
  `confirm`). Note « mot de passe enregistré » quand `password_set === "1"`.
- [ ] **Step 4:** `python -I -B tests/image/test_lapinou_web.py FilesTest` → OK (taille comprise).
- [ ] **Step 5:** essai dans le navigateur contre un faux lapin (un petit serveur Python dans le
  dossier de travail de la session, hors du dépôt, qui sert `www/` et répond aux `cgi-bin/*` en
  JSON) : apprendre, le compte à rebours, un badge nommé `<b>"é</b>`, chaque sorte d'action
  envoyée avec les bons paramètres, la note du mot de passe, oublier, tout oublier, une erreur du
  lapin affichée.
- [ ] **Step 6: commit** `page: les badges sur la page LapiNou`.

### Task 3: documentation

**Files:**
- Modify: `docs/lapinou/page-web.md` (la vue Badges et ses programmes), `docs/lapinou/mqtt.md`
  (apprendre le badge sur la page LapiNou, vue Badges), `CHANGELOG.md` (Unreleased, Added).

- [ ] **Step 1:** les trois textes.
- [ ] **Step 2:** `python -I -B tests/image/test_lapinou_web.py` → OK (au moins `FilesTest`).
- [ ] **Step 3: commit** `docs: les badges sur la page LapiNou`.
