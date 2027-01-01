<a href="https://silentheal.fr"><img src="images/banniere.png" width="100%" alt="Silenth, le robot au casque, et l'adresse silentheal.fr"></a>

<img src="images/logo.png" width="96" alt="Logo d'Onde">

# Onde

Une barre des tâches flottante pour Windows 11, avec un bord qui ondule au son de votre musique et une petite mascotte qui vit dessus.

![Onde avec ses quatre mascottes : Silenth, Rosélia, Ezio et Sona](images/barre.png)

**[Télécharger Onde 1.20.0](https://github.com/Silentheal-projet/Onde/raw/main/Onde-1.20.0.exe)** : gratuit, Windows 11 64 bits, 12 Mo, puis 35 Mo de mascottes au premier lancement. [Ce qui change dans cette version](NOUVEAUTES.md).

## Ce qu'elle fait

- **Un menu de widgets** : musique, volume, agenda, météo de la ville que vous choisissez, état du PC et dossier caché par un mot de passe. Vous gardez ceux qui vous servent et vous les rangez à la souris.
- **Vos applis** : rangez-les en les glissant à la souris. Aperçu des fenêtres au survol, fichiers récents au clic droit, progression des téléchargements et messages non lus sur l'icône.
- **La musique** : passez la souris sur le titre pour ouvrir un mini lecteur, avec la pochette, les boutons, la progression et le volume de l'appli. Aléatoire et répéter y sont aussi, si l'appli le permet. Le bord de la barre suit le son.
- **La recherche** : applis, fichiers, réglages de Windows et web, juste à côté de la mascotte. Elle calcule aussi (`15% de 80`) et lance un minuteur (`minuteur 10`). Un champ ou une simple loupe, au choix.
- **Vos notes** : de petites feuilles colorées sur le bureau, avec des cases à cocher. Un bouton les affiche ou les cache, et vous les retrouvez à chaque ouverture.
- **Une mascotte qui réagit** : une petite bulle quand un casque ou une clé USB se branche, qu'un téléchargement finit ou qu'une manette arrive. Chaque réaction a son interrupteur, et rien ne sort par-dessus un jeu.
- **Votre agenda** : cliquez sur l'heure, choisissez la semaine ou le mois, puis un jour, et écrivez « 14h30 Dentiste ». La mascotte vous prévient dans une bulle, avec le son de votre choix. Vous pouvez aussi y relier Google Agenda ou Outlook, en lecture seule.
- **Le son** : volume général, volume de chaque appli et choix de la sortie, casque ou enceintes.
- **Les petites icônes** : Discord, Steam et les autres, avec leurs vrais menus.
- **Vos écrans** : sur l'écran principal ou sur tous. Elle peut se cacher toute seule.
- **Votre style** : six ambiances, vos propres couleurs, ou celles de votre fond d'écran.

![Le menu des widgets : musique, météo, état du PC, agenda et dossier à mot de passe](images/widgets.png)

![La recherche ouverte au-dessus de la barre, avec des réglages, des fichiers et le web](images/recherche.png)

![Un rappel dans la bulle de la mascotte, et l'agenda ouvert](images/agenda.png)

![Des notes de couleur, dont une avec des cases à cocher](images/notes.png)

| Apparence | Contenu |
| --- | --- |
| ![Page Apparence des réglages](images/reglages-couleurs.png) | ![Page Contenu des réglages, avec une tuile par bouton de la barre](images/reglages-contenu.png) |

## Installer

1. Créez un dossier, par exemple `Documents\Onde`, et mettez-y le fichier téléchargé. Vous pouvez le renommer `Onde.exe`.
2. Double-cliquez dessus. Windows affichera sans doute une alerte, car Onde n'a pas de certificat payant : « Informations complémentaires », puis « Exécuter quand même ».
3. Au premier lancement, Onde télécharge ses mascottes dans un dossier `mascottes`, juste à côté.

Pour retrouver la barre de Windows : clic droit dans un espace vide d'Onde, puis « Revenir à la barre Windows ».

## Ajouter votre mascotte

![Page Mascotte des réglages](images/reglages-mascotte.png)

Une simple image `.png` suffit : réglages, page Mascotte, « Ajouter une mascotte… ».

Pour une mascotte animée, sans savoir dessiner ni coder, ChatGPT ou Claude la crée avec vous :

![Vous validez l'idée, la planche et le modèle 3D, puis les gestes sont fabriqués](images/mascotte-etapes.png)

1. Téléchargez **[Mascotte-Onde.zip](https://github.com/Silentheal-projet/Onde/raw/main/Mascotte-Onde.zip)** pour ChatGPT, ou **[Mascotte-Onde.skill](https://github.com/Silentheal-projet/Onde/raw/main/Mascotte-Onde.skill)** pour Claude.
2. Joignez-le à une nouvelle conversation et écrivez, par exemple :

   > Ouvre ce fichier, suis son SKILL.md, et crée-moi une mascotte pour Onde, un renard avec une écharpe.

3. Validez chaque étape, puis ajoutez dans Onde le `.zip` de votre personnage.

**[Le guide complet, avec l'installation en images](MASCOTTES.md#la-faire-créer-par-chatgpt-ou-claude)**.

N'ajoutez que des images que vous avez le droit d'utiliser. Vous êtes responsable de celles que vous ajoutez.

## Questions fréquentes

**Est-ce qu'Onde modifie Windows ?**
Non. Elle cache la barre de Windows et la rend quand vous la quittez. Si Onde plante, un second petit programme rend la barre et relance Onde.

**Est-ce qu'elle envoie mes données ?**
Non. Sur Internet, elle lit seulement ses mises à jour et ses mascottes, ici, sur GitHub, les agendas que vous choisissez de relier, et la météo si vous ajoutez ce widget. Le lien des agendas est chiffré sur votre PC. Pour la météo, seuls le nom que vous cherchez et la position de la ville, à un kilomètre près, vont à [Open-Meteo](https://open-meteo.com/) : Onde ne cherche jamais où vous êtes. Comme pour tout téléchargement, GitHub voit votre adresse Internet. Si vous choisissez la ligne du web dans la recherche, votre navigateur s'ouvre et le site choisi reçoit ce que vous avez tapé. Vos réglages, vos notes et vos rendez-vous restent sur votre PC.

**Le dossier à mot de passe est-il chiffré ?**
Non. Il est caché, et seul le widget l'ouvre : il arrête les curieux, pas quelqu'un qui fouille vraiment le PC. Pour des fichiers très sensibles, prenez un outil de chiffrement. Si vous oubliez le mot de passe, les fichiers restent sur votre disque.

**Est-ce qu'elle écoute mon micro ?**
Non. Pour faire bouger les yeux de la mascotte, elle écoute la sortie son du PC, seulement si vous activez l'option. Rien n'est enregistré.

**Comment se mettent les mises à jour ?**
Onde regarde une fois par jour s'il y en a une et demande avant de l'installer. Chaque version est signée : sans la bonne signature, elle est refusée. Vous pouvez couper cette vérification.

**Et sous Windows 10 ?**
Elle est faite d'abord pour Windows 11. Elle a été essayée sur un PC sous Windows 10, où le menu Démarrer s'ouvre lui aussi centré au-dessus de la barre. Si quelque chose y cloche, dites-le plus bas.

**Comment la supprimer ?**
Coupez « Lancer avec Windows » si vous l'aviez activé, quittez Onde, puis effacez son dossier et `%APPDATA%\Onde`. Si vous utilisez le dossier à mot de passe, sortez d'abord vos fichiers : il est rangé là au départ.

## Un problème ?

Ouvrez une [demande](https://github.com/Silentheal-projet/Onde/issues) et expliquez ce qui se passe. Le fichier `journal.txt`, à côté d'`Onde.exe`, aide beaucoup. Il contient les noms de vos programmes : relisez-le avant de le partager.

Mode d'emploi complet : [LISEZMOI.txt](LISEZMOI.txt). Licences de la police et des bibliothèques : [LICENCES.txt](LICENCES.txt).
