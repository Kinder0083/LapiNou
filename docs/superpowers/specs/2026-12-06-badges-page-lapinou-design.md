<!-- SPDX-License-Identifier: MIT -->
# Les badges sur la page LapiNou (conception courte)

## Intention

Pour apprendre un badge RFID et lui donner une action, le propriétaire doit aujourd'hui passer par
l'ancienne page LapinLibre, en anglais, sous « Avancé » (`avance.html`). Notre page
(`index.html`, `lapinou/app.js`) n'a pas cette fonction. Il veut tout faire depuis notre page,
en français et dans notre style. Le cas qui l'a fait remarquer : un badge qui appelle un webhook
de Home Assistant. `docs/lapinou/mqtt.md` dit déjà d'apprendre le badge « sur la page du lapin
(Badges) », ce qui est faux aujourd'hui.

## Objectifs, non-objectifs

- Objectifs (validés par le propriétaire le 2026-12-06, « écran complet ») : une vue **Badges**
  qui fait tout ce que fait la carte « RFID tags » de l'ancienne page :
  - lancer et arrêter l'apprentissage, avec le compte à rebours du lapin (2 min au plus) ;
  - la liste des badges : nom, identifiant, type, couleur, action ;
  - pour un badge : son nom et sa couleur, son action, retirer l'action, l'oublier ;
  - les actions : dire un texte, jouer un son, arrêter le son, la couleur du nez (fixe ou
    pulsée), les oreilles, recalibrer les oreilles, oreilles au hasard, s'endormir, se réveiller,
    prendre une photo, dire l'heure, une humeur, une histoire, appeler une adresse (URL, avec
    identifiant et mot de passe facultatifs) ;
  - tester l'appel d'une adresse et montrer la réponse ;
  - oublier tous les badges, après confirmation.
- Non-objectifs : changer le micrologiciel, l'API ou le magasin des badges (`web-tags.sh`,
  `tag_listener`) ; une nouvelle sorte d'action ; toucher à l'ancienne page, qui reste telle quelle
  sous « Avancé ».
- Anti-objectifs : un comportement différent de l'ancienne page pour la même action (les deux
  appellent les mêmes programmes `cgi-bin/rfid_*`) ; un mot de passe d'appel qui revient dans la
  page ; une valeur mise dans la page comme HTML.

## Approches

- **A. Écran complet sur notre page, sur l'API existante** : retenue par le propriétaire. Plus de
  détour par « Avancé ». Environ 300 lignes de JavaScript et une centaine de textes.
- B. Version courte (apprendre, nommer, appeler une adresse, oublier ; le reste sous « Avancé ») :
  écartée, il faudrait encore jongler entre les deux pages.
- C. Un simple lien vers la carte de l'ancienne page : écartée, c'est ce qui existe déjà.

## Conception

- **Navigation** : un lien « Badges » dans le menu du haut (`#badges`), entre « Réglages » et
  « Mises à jour ». Une vue `view-badges` à part, comme `view-settings`. `route()` la montre pour
  `#badges`.
- **Apprentissage** : un bouton « Apprendre des badges » (`rfid_start_record`), « Arrêter »
  (`rfid_stop_record`). Le compte à rebours suit `learning_left` de `lapinlibre/status`, relu toutes
  les 3 s pendant l'apprentissage, avec la liste. Le texte rappelle que le nez clignote en vert pour
  un nouveau badge, en jaune pour un badge connu, et qu'aucun badge ne lance son action pendant
  l'apprentissage. Le dessin du lapin n'est pas dans cette vue.
- **Liste** : `rfid_list_ext`. Une carte par badge : le nom (ou « Sans nom »), l'identifiant,
  le type, la couleur (noms en français), l'action en mots (« Appelle une adresse », « Dit un
  texte »…). Un bouton « Modifier » ouvre l'éditeur sous la liste. « Aucun badge appris » si vide.
- **Éditeur** : nom (64 caractères) et couleur (les codes de l'ancienne page) → `rfid_rename`.
  Une liste « Action » ; seuls les champs de l'action choisie apparaissent. L'action actuelle est
  relue avec `lapinlibre/tag_action`. Les listes de sons, humeurs et histoires viennent de
  `sound_list`, `moods_list`, `stories_list`. « Donner cette action » → `rfid_assign_url` pour une
  adresse, sinon `rfid_assign_karotz` avec `/cgi-bin/<programme>?<requête>` en base64, comme
  l'ancienne page. « Tester l'appel » → `rfid_test_url`, réponse dans un bloc. Un mot de passe déjà
  enregistré est signalé (« laisser vide pour le garder »), jamais montré. « Retirer l'action »
  (`rfid_unassign`), « Oublier ce badge » (`rfid_delete`, après confirmation), « Fermer ».
- **Tout oublier** : `clear_rfid`, après `window.confirm`, comme le redémarrage des réglages.
- **Code** : dans `lapinou/app.js`, avec ses outils (`call`, `el`, `run`, `say`, `t`). Les
  changements en POST, les lectures en GET. Les erreurs du lapin s'affichent dans le résultat de
  la vue. Les textes vont dans `fr.json` (préfixe `badges.`). Le style réutilise les classes
  existantes (`field`, `fields`, `actions`, `button`, `result`, `log`, `chip`) ; peu de CSS neuf.
- **Taille** : la page entière fait 125 Ko pour une limite de 150 Ko (test
  `test_page_is_self_contained_and_small`). L'ajout doit tenir dans la marge.
- **Docs** : `docs/lapinou/page-web.md` (la vue Badges), `docs/lapinou/mqtt.md` (le chemin juste
  pour apprendre un badge), `CHANGELOG.md`.
- **Tests** : `tests/image/test_lapinou_web.py` vérifie déjà les textes, la taille et l'absence de
  HTML injecté. Il gagne : les programmes `rfid_*` et `lapinlibre/tag_action` présents dans
  `app.js`, le lien `#badges` dans `index.html`, et les clés de texte fabriquées par préfixe
  (couleurs, actions). Un essai sur un vrai lapin après la mise à jour : apprendre un badge, lui
  donner le webhook Home Assistant, le poser.

## Laissé au constructeur

La disposition exacte de la vue, les mots des textes, le découpage du code dans `app.js`.
