# YouthSpeak Case 2026 - site de l'événement (AIESEC)

Site d'une page pour **YouthSpeak Case**, les Speak Cases étudiants d'AIESEC, le **25 novembre 2026**
de 14 h à 18 h à l'**auditoire Agora 12**, Place Agora, 1348 Louvain-la-Neuve.
Participation gratuite. Réalisé par [Scribeo](https://scribeo.be), page `/scribeo`.

HTML, CSS et JavaScript écrits à la main, dans `index.html`. Aucune dépendance, aucune étape de build.

## En ligne

- Adresse : **https://youthspeakcase.com**. `www.youthspeakcase.com` redirige en 301 vers le domaine nu
  (enregistrement proxifié et règle de redirection Cloudflare), http redirige vers https.
- Hébergement : projet **Cloudflare Pages `youthspeak-case`**, compte principal Scribeo, relié à ce dépôt.
  **Chaque push sur `main` met le site en ligne** en moins d'une minute. Adresse de secours :
  https://youthspeak-case.pages.dev
- Une adresse inconnue répond un vrai 404 (`404.html`).

## Structure

```
index.html              toute la page : contenu, style, scripts, textes FR et EN (data-i18n)
404.html                page d'erreur
scribeo.html            page « Site réalisé par Scribeo » (/scribeo), version anglaise en/scribeo.html (/en/scribeo)
offline.html            page affichée hors connexion
manifest.webmanifest    manifeste de l'app (id, standalone, icônes any et maskable, 3 raccourcis)
sw.js                   service worker : pages réseau d'abord, images cache d'abord
icons/                  icônes de l'app
img/og-youthspeak-case.jpg   image de partage 1200 x 630 (réseaux sociaux, JSON-LD)
img/team/               photos de l'équipe (voir img/team/LISEZ-MOI.txt)
outputs/, qr-*.png      QR codes vers le site
robots.txt, sitemap.xml, llms.txt   fichiers de découverte
```

## Modifier le contenu

- **Date, heures, lieu** : bloc `const EVENT = {…}` en bas de `index.html` (sert au décompte et à l'ajout
  à l'agenda), à répercuter dans le texte de la page, le JSON-LD `Event` en tête de fichier, l'image de
  partage et `llms.txt`.
- **Inscription** : formulaire Google Forms, lien présent 4 fois dans `index.html` (chercher
  `docs.google.com/forms`).
- **Chiffres** (participants, équipes, jurys) : attributs `data-count` de la section stats. Ceux marqués
  `*` sont indicatifs.
- **Textes FR et EN** : chaque texte traduit porte un `data-i18n` ; les deux versions sont dans le
  dictionnaire du script, en bas de `index.html`.
- **Instagram** : reels intégrés dans le bloc `<div class="ig-embeds">` de la section `#insta`. Pour en
  changer, remplacer le code après `/reel/` dans `data-instgrm-permalink`.
- **Image de partage** : `img/og-youthspeak-case.jpg`, reprise des couleurs du site (dégradé violet,
  bleu AIESEC, turquoise, pastille orange). Si la date ou le lieu changent, la refaire au même format et
  garder le même nom de fichier.

Après chaque livraison, **changer `VERSION` dans `sw.js`**, sinon les visiteurs qui ont installé l'app
gardent l'ancienne version.

## À savoir

- Pages publie tout le dépôt : `README.md`, `wrangler.jsonc` ou `.gitignore` sont lisibles en ligne
  (`.assetsignore` ne sert qu'aux Workers, Pages l'ignore). Rien de secret ici ; ne jamais y ajouter de
  clé ou de donnée personnelle.
- `wrangler.jsonc` et `.assetsignore` décrivent un ancien Worker `youthspeak-case` sur le compte
  Cloudflare dfp-ahmed, qui sert encore une copie du site sur youthspeak-case.dfp-ahmed.workers.dev.
  Ce n'est pas lui qui sert le domaine. Suppression à décider.

## Journal des modifications

- **2026-11-30, ysc-v33** : **les remerciements deviennent la page d'accueil** (choix de David). `merci.html` est renommé `index.html` ; l'ancien accueil devient **`edition-2026.html`** (`/edition-2026`), archive de l'édition, avec ses liens « Merci » qui ramènent à `/`. `/merci` redirige vers `/` (fichier `_redirects`). Canonical, Open Graph, JSON-LD, sitemap et llms.txt suivent. Bouton « Installer l'app » (Android seulement) repris dans le pied de la nouvelle page. Pour 2027 : repartir de `edition-2026.html`.
- **2026-11-30, ysc-v32** : l'événement est passé. Nouvelle page **`/merci`** (FR et EN, même réglage de langue que l'accueil) : remerciements aux speakers, aux intervenants et aux participants, les sept portraits, et rendez-vous en 2027 (date non fixée, annonce sur Instagram). Idée : le tampon « Case closed », puis « Case 2027 ». Sur téléphone, barre du bas (édition 2026, Instagram). Accueil : les boutons d'inscription mènent à `/merci`, le lien « Inscription » du menu devient « Merci », le compteur à zéro et les boutons d'agenda disparaissent, le bloc final remercie. **Reste au futur sur l'accueil** : sections Inscription, Lieu et FAQ, statistiques « attendus » (non touchées, à décider avec David). Sitemap et llms.txt à jour.
- **2026-11-20, ysc-v31** : photos de Vincent Joris, Lou-Anne Bertrand et Augustin Deper (fichiers déposés et nommés par David, recadrés en carré), celle de Guillaume Boulanger refaite depuis un original un peu plus grand. Les sept speakers ont leur photo. Celle de Vincent Joris ne fait que 200 px de côté : à remplacer si une meilleure arrive. Originaux gardés dans `originaux-speakers/` (hors dépôt, hors site).
- **2026-11-20, ysc-v30** : photo de Guillaume Boulanger remise (l'homme aux lunettes de soleil, confirmé par David : le retrait de la v29 venait d'un malentendu). Les trois autres nouveaux speakers restent aux initiales, fichiers attendus.
- **2026-11-20, ysc-v29** : photo retirée de la carte de Guillaume Boulanger. La capture reçue avec son nom (homme aux lunettes de soleil) n'était pas la sienne, David l'a signalé. Carte aux initiales en attendant sa vraie photo. Les quatre nouveaux speakers sont donc tous aux initiales : les photos envoyées dans la conversation ne sont pas arrivées en fichiers.
- **2026-11-20, ysc-v28** : quatrième speaker, **Guillaume Boulanger**, panéliste, CEO et fondateur d'EDN (carte, FR et EN, FAQ, JSON-LD, photo `img/speakers/guillaume-boulanger.jpg` recadrée de la capture envoyée par David). Chiffre « Mentors & speakers » à 4, grille des speakers en 4 colonnes sur ordinateur.
- **2026-11-20, ysc-v28 (suite)** : trois speakers de plus, sept au total. **Vincent Joris**, panéliste, Senior Director Business Strategy chez WPP Media, workshop « Embrace your weirdness (in the AI era) » ; **Lou-Anne Bertrand** et **Augustin Deper**, fondateurs de Socialize, keynote « Construire une équipe sans recruter » (cartes, FR et EN, FAQ, JSON-LD). Chiffre à 7. La grille devient une rangée souple centrée (quatre cartes par rangée sur ordinateur, la dernière rangée centrée). **Photos manquantes** pour ces trois-là : cartes aux initiales en attendant ; à déposer dans `img/speakers/` (`vincent-joris.jpg`, `lou-anne-bertrand.jpg`, `augustin-deper.jpg`, carré de 640 px), puis ajouter la balise `img` et `image` dans le JSON-LD comme pour les autres.
- **2026-11-18, ysc-v27** : **Alexis Kumassi retiré** à la demande de David (carte, traductions FR et EN, réponse de la FAQ, JSON-LD `performer`, photo supprimée). Restent trois speakers : chiffre « Mentors & speakers » à 3, grille en 3 colonnes sur ordinateur.
- **2026-11-18, ysc-v26** : quatrième speaker, **Farid Yomi**, panéliste, développeur full stack, fondateur de TRYAGAIN x B-League (carte, FR et EN, FAQ, JSON-LD, photo `img/speakers/farid-yomi.jpg` recadrée de la capture envoyée par David). Chiffre « Mentors & speakers » passé à 4, grille des speakers en 4 colonnes sur ordinateur.
- **2026-11-05, ysc-v25** : sur téléphone, la page glissait de côté (blobs et bandeau défilant qui dépassent, `overflow-x:hidden` sur body seul). Ajout de `html,body{overflow-x:clip}`.

La plus récente en haut.

### 2026-11-04 : chiffre des speakers ramené à 3 (SW ysc-v24)
- Section chiffres : « Mentors & speakers » passe de 5 à 3, le nombre de speakers présentés. À remonter si d'autres
  s'ajoutent (`data-count` de la stat `st3`).

### 2026-11-04 : troisième speaker, Yuliia Polishchuk (SW ysc-v23)
- Carte ajoutée : Yuliia Polishchuk, créatrice IA, lIIIL AI art community, workshop « l'IA dans l'industrie
  créative ». Photo recadrée en carré 640 px, `img/speakers/yuliia-polishchuk.jpg`.
- La grille passe de deux à trois colonnes sur ordinateur (classe `duo` retirée), une colonne sur téléphone.
- FAQ « Qui sont les speakers ? » et JSON-LD `performer` complétés. FR et EN.

### 2026-11-03 : le lieu devient l'auditoire Agora 12 (SW ysc-v21)
- « Auditoires Agora (Agora 11 Hall + Agora 1) » remplacé par « Auditoire Agora 12 », Place Agora, 1348 Louvain-la-Neuve,
  partout : section Lieu (titre, intro, adresse, titre de la carte), FAQ, JSON-LD, texte « Ajouter à l'agenda »,
  `llms.txt`, pages `/scribeo` FR et EN. FR et EN.
- Les liens Google Maps et Waze gardent la recherche « Auditoires Agora, Place Agora » : même place, même accès.
- L'image de partage ne cite que Louvain-la-Neuve : inchangée.

### 2026-10-27 : page « Site réalisé par Scribeo » (SW ysc-v20)
- Nouvelles pages `/scribeo` (`scribeo.html`) et `/en/scribeo` (`en/scribeo.html`), reliées par hreflang, dans le
  gabarit du site (même en-tête, même pied, styles recopiés de `index.html`) : ce que Scribeo a construit pour
  YouthSpeak Case, puis David Mertens photographe avec les séries attribuées au site (Édimbourg, Casablanca), les
  liens vers davidmertens.com (versions `/en/` en anglais) et la liste des villes. JSON-LD `WebPage`, canonical,
  ajoutées au `sitemap.xml` (avec alternates) et à `llms.txt`. Texte commun : `outils/page-scribeo.md` de
  Scribeo Boarding. Le bouton FR / EN de ces pages mène à l'autre version et retient la langue (`ysc_lang`).
- Crédit du pied de page : « Site réalisé par Scribeo » (EN : « Website created by Scribeo »), lien vers `/scribeo`
  ou `/en/scribeo` selon la langue affichée (`setLang`), même onglet. Il ouvrait scribeo.be dans un nouvel onglet.
- Si le style de `index.html` change, recopier le bloc `<style>` dans les deux pages Scribeo.

### 2026-10-26 : l'événement passe au 25 novembre 2026 (SW ysc-v19)
- Nouvelle date partout : accroche, appel final, descriptions et aperçus de partage, JSON-LD (25/11, 14h-18h), compte à rebours et « Ajouter à l'agenda », manifeste, llms.txt, page hors ligne, FR et EN.
- Image de partage refaite sous un nouveau nom (`img/og-youthspeak-case-2026-11-25.jpg`, l'ancienne gardait le 4 novembre, « case challenge », « une journée » et « jury »).

### 2026-10-13 : demi-journée, Speak Cases, Instagram (SW ysc-v18)
- Chiffres : 50 participants, 5 mentors et speakers, ½ journée ; « Équipes en compétition » retiré (3 chiffres, 3 colonnes aussi sur téléphone).
- « Case challenge » remplacé par « Speak Cases » (badge, descriptions, JSON-LD, pied de page, manifeste, llms.txt), FR et EN.
- Accroche : « Une demi-journée. Une vraie learning experience. Développe ton leadership et fais-toi remarquer par les entreprises. » (EN : « Half a day. A real learning experience. »).
- Instagram : trois publications récentes et complètes à la place des deux anciennes : affiche (11/10), premier speaker Robin Guérit (5/10), thème officiel (24/09).

### 2026-10-09 : deuxième speaker, Alexis Kumassi (ysc-v17)
- Alexis Kumassi, fondateur de Nozélis, consultant en organisation et outils pour indépendants : carte à côté de
  Robin Guérit (photo `img/speakers/alexis-kumassi.jpg`, 640 px), FR et EN, réponse de la FAQ « Qui sont les
  speakers ? », JSON-LD (`performer` devient une liste). Grille des speakers à deux colonnes centrées sur ordinateur
  (`.speaker-grid.duo`), empilées sur téléphone. SW `ysc-v17`.

### 2026-10-06 (en ligne : `ysc-v16`)
- Plus de jury : « jury » remplacé par « speaker » partout (présentation, chiffres clés « Mentors & speakers », programme 16:45 et 17:30, données structurées, llms.txt), FR et EN.

### 2026-10-06 (en ligne : `ysc-v15`)
- Chiffres clés : « Équipes en compétition » passe de 12 à 2.
- Accroche : « Ton équipe face au jury » devient « Ton équipe face au speaker » (EN : « Your team facing the speaker »).

### 2026-09-30 (`ysc-v12` à `ysc-v14`)
- v12 : fin de phrase sur le certificat retirée de « Booste ton CV », carte « Des prix à gagner » supprimée (FR et EN).
- v13 : plus de prix ni de certificat, remise de goodies à la place (ambiance, programme 17:45, avantages, FAQ), FR et EN.
- v14 : « Pourquoi participer », les deux dernières cartes centrées sur ordinateur (grille de 6 colonnes).

### 2026-09-25 (en ligne : `ysc-v11`)
- Photos de l'équipe appelées avec `?v=2` : les images sont mises en cache 4 heures (navigateur,
  Cloudflare, service worker), les anciennes restaient affichées. À chaque remplacement d'image sous
  le même nom, incrémenter ce numéro.
- Équipe : les quatre photos remplacées par des portraits illustrés, recadrés en carré sur le visage
  (tête et haut des épaules), 600 x 600, mêmes noms de fichiers dans `img/team/`.
- Section Speakers : les trois cartes provisoires (« À confirmer ») sont remplacées par Robin Guérit,
  conseiller académique et développeur de Piccolo, l'intelligence artificielle de l'UCLouvain
  (photo dans `img/speakers/robin-guerit.jpg`). Chapeau de section sans mention « provisoire ».
- FAQ « Qui sont les speakers ? » : Robin Guérit (elle répondait Chiara Ahmed).
- JSON-LD `Event` : Robin Guérit ajouté en `performer`.

### 2026-09-24 (en ligne : `ysc-v7`)
- Correctif urgent : « Installer l'app » restait visible sur ordinateur, la règle CSS
  `.nav-install{display:flex}` l'emportait sur l'attribut `hidden`. Ajout de `.nav-install[hidden]{display:none}`.
- Texte d'aide iPhone retiré des traductions (il n'était plus affiché).
- « Installer l'app » n'apparaît plus dans le menu que sur Android, quand le navigateur propose
  l'installation (règle Scribeo). Plus de bouton sur ordinateur, plus d'indication dans le menu sur iPhone.
- Image de partage 1200 x 630 hébergée sur le site : og:image visait logos.aiesec.org, une page HTML,
  et aucun partage n'affichait de vignette. Balises Twitter ajoutées, même image dans le JSON-LD.
- `www.youthspeakcase.com` créé et redirigé en 301 vers le domaine nu.
- README réécrit (il décrivait Tally, ICE Louvain et des hébergeurs jamais utilisés), `_push.command`
  supprimé (il visait un dossier disparu), commentaire de date corrigé dans `index.html`.

### 2026-09-23
- Fichiers de découverte (robots.txt, sitemap.xml, llms.txt, JSON-LD Event), kit app (manifeste,
  service worker, page hors ligne, bouton Installer), vrai 404, adresse canonique sur youthspeakcase.com,
  en-tête mobile allégé.
