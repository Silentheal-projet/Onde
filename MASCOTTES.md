# Créer une mascotte pour Onde

Une simple image suffit. Pour une mascotte animée, le plus simple est de [la faire créer par ChatGPT ou Claude](#la-faire-créer-par-chatgpt-ou-claude). Vous pouvez aussi [la dessiner vous-même](#la-dessiner-vous-même).

Le fichier va dans le dossier `mascottes`, à côté d'`Onde.exe`. Le bouton « Ajouter une mascotte… », dans les réglages, l'y copie après l'avoir vérifié.

## Une simple image

Un fichier `.png`, avec un fond transparent de préférence. Son nom devient celui de la mascotte. Onde retire les bords vides, la pose sur la barre, et elle rebondit quand on clique dessus.

## La faire créer par ChatGPT ou Claude

Pas besoin de savoir dessiner ni coder. Un « skill » est un fichier qui apprend un travail à une IA. Celui d'Onde lui apprend à dessiner votre personnage, à le construire en 3D, puis à l'animer.

![Vous validez l'idée, la planche et le modèle 3D, puis les gestes sont fabriqués](images/mascotte-etapes.png)

| Vous utilisez | Téléchargez |
| --- | --- |
| ChatGPT | **[Mascotte-Onde.zip](https://github.com/Silentheal-projet/Onde/raw/main/Mascotte-Onde.zip)** |
| Claude | **[Mascotte-Onde.skill](https://github.com/Silentheal-projet/Onde/raw/main/Mascotte-Onde.skill)** |

Les deux contiennent la même chose. Ne les décompressez pas.

### Le plus simple : sans rien installer

1. Ouvrez une nouvelle conversation et joignez le fichier.
2. Écrivez, avec votre idée à la place du renard :

   > Ouvre ce fichier, suis son SKILL.md, et crée-moi une mascotte pour Onde, un renard avec une écharpe.

3. Ajoutez une image de votre personnage si vous en avez une, de face et sur un fond uni.

Il faut une conversation où l'IA peut ouvrir des fichiers et lancer du code.

### L'installer dans ChatGPT

Une fois installé, vous n'avez plus à joindre le fichier.

![Dans ChatGPT : Plugins, onglet Skills, Add, puis Upload from your computer](images/mascotte-chatgpt.png)

1. Dans le menu de gauche, ouvrez **Plugins**.
2. Allez dans l'onglet **Skills** et cliquez sur **Add**.
3. Choisissez **Upload from your computer**, puis `Mascotte-Onde.zip`.
4. Attendez la fin de la vérification, puis ouvrez une nouvelle conversation.

**Vous ne voyez pas Skills ?** Tous les comptes ne l'ont pas. Joignez le fichier à la conversation, comme au-dessus.

<details>
<summary>Avec l'application ChatGPT pour Windows ou Codex</summary>

1. Décompressez `Mascotte-Onde.zip`.
2. Copiez le dossier `mascotte-onde` dans `C:\Users\VotreNom\.agents\skills`. Créez ce dossier s'il n'existe pas.
3. Relancez l'application.

Sur votre PC, il faut aussi Python 3.10 ou plus récent, avec Pillow et numpy (`python -m pip install Pillow numpy`), et Edge ou Chrome. Edge est déjà dans Windows.

</details>

### L'installer dans Claude

![Dans Claude : autoriser le code, ouvrir Plugins, Add, puis Upload plugin](images/mascotte-claude.png)

1. Dans les réglages, page **Capabilities**, activez **Code execution and file creation**. Selon les comptes, ce réglage s'appelle **Create and edit files**.
2. Dans le menu de gauche, ouvrez **Plugins**.
3. Cliquez sur **Add**, puis **Upload plugin**, et choisissez `Mascotte-Onde.skill`.
4. Ouvrez une nouvelle conversation.

**Vous voyez Customize au lieu de Plugins ?** Ouvrez Customize, puis Skills, cliquez sur **+**, **Create skill**, puis **Upload a skill**.

**Claude refuse le fichier ?** Essayez avec `Mascotte-Onde.zip`.

### Créer votre mascotte

Skill installé, écrivez simplement :

> Crée-moi une mascotte pour Onde, un renard avec une écharpe.

La réponse doit commencer par « Mascotte Onde 5.3 ». Sinon, l'IA n'utilise pas le skill, ou en lit une ancienne copie : supprimez-la, réinstallez et ouvrez une nouvelle conversation.

Elle s'arrête ensuite à chaque étape et attend votre accord :

1. **L'idée** : un premier dessin de face. Cette étape saute si vous avez envoyé une image.
2. **La planche** : le personnage de face, de profil, de dos, d'en haut et d'en bas.
3. **Le modèle 3D** : une page à ouvrir dans votre navigateur, pour le tourner et le voir bouger.
4. **Les gestes** : elle les fabrique, les contrôle et vous donne le `.zip`.

Prenez votre temps avant de dire oui. Un détail corrigé sur la planche se corrige partout ; après les gestes, il faut tout refaire.

![La page du modèle 3D : les vues, la comparaison avec la planche et la liste des gestes](images/mascotte-3d.png)

Sur la page du modèle 3D : **1** change de vue, **2** compare avec la planche, **3** joue un geste. Vous pouvez aussi faire glisser la mascotte pour la tourner.

![Le robot boit un café, le renard joue de la guitare, la chouette dit bonjour](images/mascotte-gestes.gif)

Une mascotte complète a 77 gestes, soit des milliers d'images. C'est long, et cela compte dans les limites de votre compte ChatGPT ou Claude. Si l'IA s'arrête en route, écrivez « continue ».

### L'ajouter dans Onde

![Réglages, page Mascotte, ouvrir la liste, puis « Ajouter une mascotte… »](images/mascotte-ajouter.png)

1. Dans les réglages d'Onde, ouvrez la page **Mascotte**. Un clic droit sur la mascotte y mène directement.
2. Ouvrez la liste.
3. Cliquez sur **Ajouter une mascotte…** et choisissez le `.zip` de votre personnage, pas `Mascotte-Onde.zip`.

Avec un paquet complet, le bouton **Voir tous ses gestes**, sur la même page, les montre un par un.

### Deux sortes de paquets

| | Complet | Simple |
| --- | --- | --- |
| Nom du fichier | `Nom-77.zip` | `Nom-17.zip` |
| Gestes | 77, à 30 images par seconde | 17, plus courts |
| Sorties sur l'écran | Parachute ou vol plané au lancement, grande promenade | Non |
| Version d'Onde | 1.12.0 ou plus récente | Toutes |

L'IA prépare le paquet complet. Pour l'autre, demandez « Fais-moi aussi le paquet de 17 gestes ».

### Corriger ou reprendre une mascotte

Gardez aussi le dossier du projet que l'IA vous donne : sans lui, elle doit reconstruire le personnage. Joignez-le, puis demandez par exemple :

- « Garde ce modèle et refais seulement le geste café. »
- « Allège ce paquet. »
- « Regarde ce paquet, dis-moi quelles animations sont ratées et refais-les. »

### Si quelque chose bloque

- **Onde refuse le fichier** : copiez son message exact dans la conversation. Vérifiez aussi que vous avez Onde 1.12.0 pour un paquet de 77 gestes.
- **« Pas de navigateur »** : la 3D a besoin d'Edge ou de Chrome là où l'IA travaille. Sans lui, elle propose une mascotte plus simple, vue de face, avec 17 gestes.
- **La mascotte change de tête** : dites-le, et demandez de corriger le modèle d'après la planche.
- **Il manque encore des petites choses** : c'est normal. Le résultat change d'un essai à l'autre, et quelques corrections sont souvent utiles.

Utilisez seulement des images que vous avez le droit d'utiliser. Et comme un skill contient des programmes, ne prenez celui-ci que sur cette page.

## La dessiner vous-même

Cette partie décrit le paquet simple, de 17 gestes.

Un fichier `.zip` qui contient des planches `.png`. Seule `auto.png` est obligatoire : elle remplace celles qui manquent.

Chaque planche a **6 colonnes et 4 lignes** de cases carrées, soit 24 images lues de gauche à droite, puis de haut en bas. Le mieux est 256 points par case, donc 1536 × 1024. Une case peut faire de 48 à 512 points.

| Fichier | Quand | Durée |
| --- | --- | --- |
| `auto.png` | Au repos | 6,2 s, en boucle |
| `musique.png` | Une musique joue | 2,1 s, en boucle |
| `clin.png` | Clic sur elle | 1,8 s |
| `bienvenue.png` | Au lancement | 1,7 s |
| `regard.png`, `sourire.png`, `clignement.png` | Petits gestes au repos | 3 s, 5 s et 1,7 s |
| `dodo.png`, `reveil.png` | Personne n'a touché le PC depuis 5 minutes, puis retour | 4 s et 0,8 s |
| `oh.png` | Une appli vous réclame | 1,4 s |
| `joie.png` | Le minuteur sonne | 1,5 s |
| `favori.png` | Une appli est épinglée | 2,4 s |
| `chargement.png`, `succes.png`, `echec.png` | Une appli s'ouvre, est ouverte, ou n'a pas pu s'ouvrir | 2,1 s, 1,6 s et 2,7 s |
| `recherche.png` | Recherche d'une mise à jour | 2,5 s, en boucle |
| `vide.png` | Aucune petite icône à montrer | 3,8 s |

### Pour que les mouvements soient fluides

- **Une boucle ne doit pas se voir** : la dernière case s'enchaîne avec la première.
- **Trois planches ont un début, puis une boucle** : `dodo.png` reprend à la 6e case, `echec.png` à la 10e et `vide.png` à la 7e. Les cases d'avant ne passent qu'une fois.
- **Le sourire est coupé après 3 secondes** : à partir de la 15e case, elle doit être revenue au repos.
- **Même taille et même place partout** : les pieds restent à la même hauteur d'une planche à l'autre.
- **Quelques points vides sur les bords** de chaque case, même pendant un saut, pour que rien ne soit coupé.

### Pour qu'elle reste lisible en petit

Sur la barre, elle mesure souvent moins de 100 points de haut.

- Une grosse tête, de grands yeux, un contour net et peu de détails.
- Pas de liseré blanc, pas d'ombre au sol, pas de décor.
- Des paupières arrondies : un œil coupé tout droit se remarque.
- Des gestes francs : la patte qui salue se détache du corps et ne passe pas devant une partie de la même couleur.

## Réglages facultatifs

Ajoutez un fichier `mascotte.txt` dans le `.zip`, avec une ligne par réglage :

```
nom=Ma mascotte
pieds=120
marge=7
gelee=non
```

- `nom` : le nom affiché, 24 lettres au plus.
- `pieds` : hauteur des pieds dans la case, de 40 à 128. Sans cette ligne, Onde la mesure.
- `marge` : espace sous les pieds, de 0 à 20.
- `gelee=oui` : elle s'écrase au clic et sur les basses.
- `saut=non` : elle ne sautille pas en musique.

### Faire suivre la musique à ses yeux

Ajoutez une image carrée `musique-base.png`, sans les pupilles, et cette ligne :

```
yeux=290.5,469,387,387,10.5,7.5,7.5,50.5,21
```

Dans l'ordre, en points de cette image : milieu de l'œil gauche, milieu de l'œil droit, hauteur de l'œil gauche, hauteur de l'œil droit, écart entre deux barres, largeur d'une barre, longueur au repos, longueur en plus au plus fort, et longueur en plus au centre de l'œil.

## Sans le skill : un texte à copier

Si vous ne pouvez pas joindre de fichier, ce texte demande une mascotte simple, vue de face, avec 17 gestes.

<details>
<summary>Voir la marche à suivre et le texte</summary>

1. Copiez le texte ci-dessous dans ChatGPT et remplacez les parties entre crochets.
2. Joignez une image de référence si vous en avez une.
3. Validez la pose de repos, puis regardez les animations avant d'accepter le `.zip`.
4. Dans Onde : réglages, page Mascotte, « Ajouter une mascotte… ».

Le résultat change d'un essai à l'autre, et quelques corrections sont souvent utiles. Si Onde refuse le fichier, copiez son message à ChatGPT.

````text
Tu vas créer une mascotte animée pour « Onde », une barre des tâches flottante pour Windows. Livre un seul fichier .zip prêt à l'emploi. Respecte exactement les noms, tailles et durées ci-dessous : le programme les lit tels quels.

MA MASCOTTE
[Décrivez-la : animal ou personnage, couleurs, accessoires, caractère, style de dessin. Image de référence jointe : oui / non.]
Nom : [NOM]
C'est une création originale. Ne reprends aucun personnage, logo ou marque existants.

MÉTHODE
- N'utilise pas la génération d'images pour les planches : le personnage changerait d'une case à l'autre.
- Dessine le personnage UNE fois en vectoriel, par morceaux séparés (corps, tête, yeux, paupières, bouche, bras, accessoires). Anime ces morceaux avec un script Python et exporte chaque image. Seuls les morceaux animés changent.
- Si je joins une image, redessine-la fidèlement en vectoriel avant de l'animer.
- Montre-moi d'abord la pose de repos sur fond clair et sur fond sombre, et attends mon accord avant de faire les 17 planches.

STYLE
- Affichée très petite, entre 60 et 170 pixels de haut : formes simples, grosse tête, grands yeux, contours nets, peu de détails.
- Lisible sur fond sombre comme sur fond clair.
- Fond totalement transparent : pas de décor, pas de halo ni de liseré blanc, pas d'ombre au sol, pas de texte.
- Paupières : elles descendent en courbe arrondie qui suit la forme de l'œil, avec un trait sombre sur leur bord. Jamais de coupe droite.
- Gestes francs, visibles à 60 pixels de haut. Un bras ou une patte qui bouge se détache du corps et ne passe pas devant une partie de la même couleur.

FORMAT DES PLANCHES
- PNG avec transparence, 1536 x 1024 pixels exactement.
- 6 colonnes et 4 lignes de cases de 256 x 256, soit 24 images. Ordre : de gauche à droite, puis de haut en bas. Aucun espace ni trait entre les cases.
- Dans chaque case, laisse au moins 6 pixels vides sur les quatre bords, même pendant un saut ou avec un effet (cœur, étoile, bulle).
- Même échelle et même position dans toutes les planches. Au repos, les pieds sont toujours à la même hauteur, vers y = 236 dans la case.
- Les cases 0 et 23 d'une boucle s'enchaînent sans à-coup.
- L'image 0 de chaque planche est proche de la pose de repos, sauf reveil.png (elle dort encore) et recherche.png (la loupe est déjà là).

LES 17 PLANCHES
Durée = temps total des 24 images. Les cases sont numérotées de 0 à 23.
auto.png : repos. 6200 ms, boucle. Respiration légère, un ou deux clignements. Beaucoup d'images presque identiques, c'est voulu.
musique.png : danse avec le rythme. 2080 ms, boucle.
clin.png : clin d'œil. 1800 ms, une fois, revient à la pose de repos.
bienvenue.png : salue, la main ou la patte levée bien haut et détachée du corps. 1650 ms, une fois, revient au repos.
regard.png : regarde nettement à gauche, puis nettement à droite, avec une pause de chaque côté. 3000 ms, une fois, revient au repos.
sourire.png : grand sourire. 5000 ms, mais coupée après 3000 ms : le sourire doit être fini et le visage au repos dès la case 14. Cases 14 à 23 : repos.
clignement.png : cligne des yeux. 1650 ms, une fois.
dodo.png : s'endort (cases 0 à 4), puis dort en respirant. 4000 ms, la boucle reprend à la case 5 : les cases 5 à 23 doivent boucler entre elles.
reveil.png : commence endormie, se réveille. 760 ms, une fois, finit au repos.
oh.png : surprise. 1400 ms, une fois.
joie.png : saute de joie. 1500 ms, boucle.
favori.png : heureuse, avec des cœurs. 2400 ms, une fois, revient au repos.
chargement.png : attend, s'occupe. 2100 ms, boucle.
succes.png : fière, réussite. 1600 ms, une fois, revient au repos.
echec.png : déçue (cases 0 à 8), puis reste triste. 2700 ms, la boucle reprend à la case 9 : les cases 9 à 23 bouclent entre elles.
recherche.png : cherche avec une loupe, visible dans les 24 cases. 2450 ms, boucle.
vide.png : hausse les épaules, ne trouve rien. 3800 ms, la boucle reprend à la case 6 : les cases 6 à 23 bouclent entre elles.

L'IMAGE POUR LES YEUX MUSICAUX
musique-base.png : 760 x 760 pixels, fond transparent, une seule image. C'est la case de repos agrandie, même cadrage, yeux grands ouverts, mais SANS pupilles ni reflets : l'intérieur de chaque œil est une surface unie et sombre. Onde y dessine des petites barres verticales colorées qui suivent la musique.

LE FICHIER mascotte.txt
Texte UTF-8, une ligne par réglage, sans espace autour du signe égal, nombres avec un point :
nom=[NOM]
pieds=118
marge=7
yeux=XG,XD,YG,YD,PAS,LARGEUR,H0,H1,H2

- nom : 24 lettres au plus.
- pieds : hauteur des pieds dans la case, divisée par 2 (y = 236 donne 118).
- yeux : 9 nombres mesurés en pixels sur musique-base.png :
  XG, XD : milieu horizontal de l'œil à gauche de l'image, puis de l'œil à droite.
  YG, YD : milieu vertical de chacun.
  PAS : distance entre deux barres. LARGEUR : largeur d'une barre. Il y a 9 barres par œil.
  H0 : longueur au repos. H1 : longueur ajoutée au plus fort. H2 : longueur ajoutée en plus au centre de l'œil.
  Tout doit tenir dans l'œil : 8 x PAS + LARGEUR plus petit que sa largeur, et H0 + H1 + H2 plus petit que sa hauteur.
  Exemple d'une mascotte qui marche : yeux=290.5,469,387,387,10.5,7.5,7.5,50.5,21
- Seulement si elle est faite de gelée, ajoute la ligne gelee=oui : elle s'écrase au clic et sur les basses.

LE .ZIP
Nom simple, sans accent ni espace : [NOM].zip. Fichiers à la racine, sans sous-dossier : les 17 planches, musique-base.png et mascotte.txt. Noms en minuscules et sans accent. Compression zip ordinaire, sans mot de passe. Moins de 80 Mo au total.

CONTRÔLE AVANT DE LIVRER
Lance ce script sur le .zip et corrige jusqu'à obtenir « TOUT EST BON » :

import sys, zipfile, io
from PIL import Image
z = zipfile.ZipFile(sys.argv[1]); noms = z.namelist(); ok = True
def dire(m):
    global ok; ok = False; print("ERREUR", m)
POSES = "auto musique clin bienvenue regard sourire clignement dodo reveil oh joie favori chargement succes echec recherche vide".split()
for p in POSES:
    if p + ".png" not in noms: dire(p + ".png manque"); continue
    im = Image.open(io.BytesIO(z.read(p + ".png"))).convert("RGBA")
    if im.size != (1536, 1024): dire(f"{p} : {im.size}"); continue
    a = im.getchannel("A")
    for i in range(24):
        x, y = i % 6 * 256, i // 6 * 256; b = a.crop((x, y, x + 256, y + 256)).point(lambda v: 255 if v > 60 else 0).getbbox()
        if not b: dire(f"{p} case {i} vide")
        elif b[0] < 2 or b[1] < 2 or b[2] > 254 or b[3] > 254: dire(f"{p} case {i} touche le bord {b}")
b = Image.open(io.BytesIO(z.read("musique-base.png")))
if b.size != (760, 760): dire(f"musique-base : {b.size}")
f = dict(l.split("=", 1) for l in z.read("mascotte.txt").decode("utf-8").splitlines() if "=" in l)
if len(f.get("yeux", "").split(",")) != 9: dire("yeux doit avoir 9 nombres")
if any("/" in n for n in noms): dire("fichiers dans un sous-dossier")
print("TOUT EST BON" if ok else "A CORRIGER")

Montre-moi aussi, avant la livraison :
1. Un GIF de chaque planche à sa vraie vitesse, pour que je voie les mouvements.
2. musique-base.png avec les 18 barres dessinées par-dessus à leur longueur maximale, pour vérifier qu'elles restent dans les yeux.

Livre ensuite le .zip.
````

</details>

## Limites

80 Mo par `.zip`, 30 Mo par planche. N'utilisez que des dessins à vous, ou que vous avez le droit d'utiliser : un personnage connu reste protégé, même redessiné.
