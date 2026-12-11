# Sous-titres en direct : grec → français / anglais

Page web qui écoute le grec par le micro du téléphone ou de la tablette et affiche la traduction en direct, en français ou en anglais, en grandes lettres sur fond noir (plein écran). Idéal pour sous-titrer un discours ou une cérémonie.

**Lien :** https://hpar33.github.io/sous-titres-live/

## Utilisation

1. Ouvrez le lien dans Chrome (Android) ou Safari (iPhone / iPad).
2. Choisissez la langue d'affichage (français ou anglais).
3. Appuyez sur **Démarrer** et autorisez l'accès au micro.
4. Réglez la taille du texte, et affichez le grec d'origine si vous le souhaitez.

## À savoir

- Une connexion internet est nécessaire.
- La traduction arrive avec 1 à 2 secondes de décalage ; elle est correcte, sans être parfaite.
- Placez le micro près de l'orateur (ou utilisez un micro-cravate).
- Le micro ne fonctionne qu'en HTTPS : utilisez le lien ci-dessus, pas le fichier local.

Les données des invités ou toute autre donnée personnelle ne sont pas stockées par cette page.

---

## Mode cérémonie : le public suit sur son propre téléphone

Pour une salle avec micro, ampli et enceintes : le public scanne un QR code, choisit **Français** ou **English**, et lit les sous-titres du discours grec en direct sur son téléphone.

- **Page orateur** : https://hpar33.github.io/sous-titres-live/orateur.html
- **Page public** : `https://hpar33.github.io/sous-titres-live/public.html?s=IDENTIFIANT` (le lien exact est dans le QR code de la page orateur)

### Le jour J

1. Sur **un seul appareil** (téléphone Android avec **Chrome**, ou ordinateur), ouvrez la page orateur. Un grand **QR code** s'affiche : projetez-le ou montrez-le à la salle.
2. Branchez l'appareil sur la sortie de la table de mixage ou de l'ampli (sortie casque ou ligne, avec un adaptateur jack → USB-C ou Lightning qui comporte une entrée micro). À défaut, posez-le près d'une enceinte ou de l'orateur.
3. Appuyez sur **Démarrer** et autorisez le micro. L'aperçu montre le grec reconnu et ses traductions.
4. Le public scanne le QR code, choisit sa langue, et les sous-titres défilent (les plus récents en bas). Les personnes qui arrivent en retard voient les dernières lignes.
5. À la fin, appuyez sur **Arrêter**.

**Avant la cérémonie**, faites un essai : bouton « Envoyer un test au public » et un téléphone de test.

### Comment ça marche

- La page orateur reconnaît le grec (reconnaissance vocale de Chrome), traduit **une seule fois** en français et en anglais, puis publie les trois versions sur un relais gratuit sans compte (**ntfy.sh**), sur un canal secret `soustitres-<identifiant aléatoire>`.
- Les téléphones du public s'abonnent à ce canal : ils ne font aucune traduction, c'est léger et rapide.
- L'identifiant est tiré au hasard et conservé tant que vous ne cliquez pas sur « Nouvelle session ». Seules les phrases terminées sont envoyées, regroupées toutes les ~5 secondes, donc comptez 3 à 8 secondes de décalage.

### Limites à connaître

- **L'appareil de l'orateur** doit rester allumé, écran déverrouillé, page au premier plan, avec Internet. **Chaque téléphone du public** aussi a besoin d'Internet.
- **Quota gratuit de ntfy.sh : 250 messages par adresse IP et par période (environ 12 h)**. La page espace automatiquement les envois quand il baisse, et le quota restant est affiché. En cas de blocage, changez de réseau (Wi-Fi ↔ données mobiles).
- Le relais gratuit annonce un maximum de 30 connexions ouvertes par adresse IP : si plus de ~30 spectateurs utilisent le **même Wi-Fi**, certains peuvent être refusés. Dans ce cas, demandez-leur de passer en données mobiles.
- La traduction automatique (MyMemory, puis Google en secours) est correcte mais pas parfaite, et la reconnaissance du grec dépend de la qualité du son.
- Toute personne qui a le lien/QR peut lire les sous-titres (le canal est secret mais pas chiffré) ; ne l'utilisez pas pour des propos confidentiels.


---

## Affichage TV d'un texte préparé (téléprompteur)

Page : https://hpar33.github.io/sous-titres-live/tv.html

Pour afficher sur une grande télé (PC branché en HDMI, Chrome ou Edge) une traduction **déjà écrite** : texte blanc très grand sur fond noir, défilement lent réglable ou avance paragraphe par paragraphe.

1. Ouvrez la page, collez le texte anglais (paragraphes séparés par une ligne vide) ou chargez un fichier `.txt`.
2. « Charger le texte de test » charge un discours d'exemple d'environ 30 minutes (`test/`).
3. Indiquez la durée du discours, puis « Afficher sur la télé » et appuyez sur **F** (plein écran).

Touches : **Espace** lecture/pause · **← →** (ou Page préc./suiv.) paragraphe précédent/suivant · **↑ ↓** vitesse · **+ −** taille · **< >** largeur du texte (moins / plus large ; touche à gauche de W sur un clavier AZERTY, ou les touches virgule / point) · **I** inverser les couleurs (blanc sur noir / noir sur blanc) · **Début** retour au début · **F** plein écran · **M** retour au texte.

Texte de test (fictif) : `test/discours-test-anglais.txt`, `test/discours-test-grec.txt`, `test/discours-test-grec-anglais.docx`.

## Version hors ligne (sans Internet)

- Page seule : https://hpar33.github.io/sous-titres-live/hors-ligne/Affichage-TV-hors-ligne.html
- Dossier .zip (page + textes de test + LISEZ-MOI) : https://hpar33.github.io/sous-titres-live/hors-ligne/Affichage-TV-hors-ligne.zip

Un seul fichier HTML, tout est inclus (texte de test compris). Téléchargez-le sur le PC et ouvrez-le par double-clic dans Chrome ou Edge. Les réglages sont enregistrés sur le PC ; si le navigateur bloque cet enregistrement, la page fonctionne quand même.

## Charger un fichier Word (.docx)

Sur la page TV, le bouton « Charger un fichier Word ou .txt… » (ou le glisser-déposer) accepte les fichiers Word **.docx** et les fichiers texte **.txt**. Tout est lu dans le navigateur, rien n'est envoyé sur un serveur.

- Si le document Word est un tableau à deux colonnes (grec / anglais), seule la colonne anglaise est gardée, et la page le signale.
- Les fichiers texte sont lus quel que soit leur encodage (UTF-8, UTF-16, Windows-1252, Windows-1253 pour le grec).
- Un ancien fichier **.doc** n'est pas lisible : dans Word, « Fichier → Enregistrer sous » → « Document Word (*.docx) ».

## Mode 2 colonnes (côte à côte)

Sur la page TV, choisissez **2 colonnes (côte à côte)** sur l’écran de départ. Chargez un fichier Word bilingue (tableau à 2 colonnes), ou collez / chargez un texte pour chaque colonne. « Charger le texte de test » met le grec à gauche et l’anglais à droite. Les paragraphes des deux langues restent toujours en face l’un de l’autre, et les mêmes touches fonctionnent (**→ / ←** : paire suivante / précédente).
