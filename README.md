<p align="center"><img src="images/installation.jpg" width="720" alt="L'écran d'accueil de l'installation de STRYXOS"></p>

<h1 align="center">STRYXOS</h1>
<p align="center"><b>Windows 11, en verre et en étoiles.</b><br>Un Windows pensé pour jouer : beau, léger, et réglé dès le premier démarrage.</p>

> **La première version arrive.** Elle passe ses derniers essais. Le fichier à télécharger apparaîtra dans [Releases](https://github.com/Yuzoky/stryxos-mises-a-jour/releases). Avant ça, il n'y a rien à installer ici.

## Ce que c'est

- Une barre, un menu, des réglages et un explorateur de fichiers à nous, tous dans le même style.
- Une installation simple : ton clavier est reconnu avec deux touches, et tu peux te passer de compte Microsoft.
- Des fonds d'écran qui bougent, des thèmes à mélanger, et les réglages utiles aux jeux.
- Les mises à jour en un bouton, **sans réinstaller Windows** et sans toucher à tes fichiers.

| Internet au premier démarrage | Ton style |
|---|---|
| ![Choix du Wi-Fi](images/internet.jpg) | ![Choix du style](images/style.jpg) |

## Avant de commencer

> [!CAUTION]
> **Le disque choisi pendant l'installation est entièrement effacé.** Copie d'abord tes photos, tes jeux et tes documents sur un autre support, vérifie que la copie s'ouvre, puis débranche-la.

Il te faut :

- un PC qui accepte Windows 11 ;
- une clé USB de **16 Go ou plus** (elle sera effacée aussi) ;
- ta propre licence de Windows. Si Windows 11 est déjà activé sur ce PC, choisis la même édition (Famille ou Professionnel) : en général, il se réactive tout seul avec Internet ;
- si ton disque est chiffré (BitLocker), sa clé de récupération, à noter depuis [ton compte Microsoft](https://account.microsoft.com/devices/recoverykey).

## 1. Fabriquer la clé USB

**Télécharge ces deux choses :**

- **STRYXOS** (fichier ZIP) : [Releases](https://github.com/Yuzoky/stryxos-mises-a-jour/releases)
- **Rufus** (gratuit) : [rufus.ie](https://rufus.ie/fr/)

**Prépare la clé :**

1. Branche la clé USB et ouvre Rufus. S'il demande à chercher ses mises à jour, réponds **Oui** : sans ça, il ne montre pas « Télécharger ».
2. **Périphérique** : choisis ta clé. Lis bien son nom, elle va être effacée.
3. À côté de **Sélection**, clique sur la petite flèche et choisis **Télécharger**, puis clique dessus. Prends Windows 11, la dernière version, **Famille/Pro**, **Français**, x64. Rufus le prend directement chez Microsoft : tu n'as rien à chercher.
4. Clique sur **Démarrer**. Si Rufus propose de personnaliser Windows, **décoche tout** et clique sur OK : STRYXOS s'en occupe.
5. Attends « Prêt ».

**Ajoute STRYXOS :**

6. Clic droit sur le fichier ZIP de STRYXOS, puis **Extraire tout**.
7. Copie **tout ce qu'il contient** sur la clé, à côté des fichiers de Windows. C'est fini.

Tu dois voir `autounattend.xml` et le dossier `stryxos` dès que tu ouvres la clé, pas dans un autre dossier.

<details><summary>Le téléchargement de Rufus ne marche pas ?</summary>

Prends le fichier ISO sur [le site de Microsoft](https://www.microsoft.com/fr-fr/software-download/windows11), puis choisis-le avec **Sélection** dans Rufus. Le reste ne change pas.
</details>

## 2. Installer

1. Laisse la clé branchée et redémarre le PC.
2. Dès qu'il s'allume, appuie plusieurs fois sur la touche du menu de démarrage : souvent **F11**, **F12**, **F8** ou **Échap** selon la marque. Choisis la clé USB.
3. Suis les écrans : ton clavier, ton compte, puis **le disque à effacer**. Lis bien son nom. Rien n'est effacé avant ta confirmation.
4. Laisse le PC faire. Il redémarre plusieurs fois.
5. Branche un câble Internet ou choisis ton Wi-Fi. C'est prêt.

## Mettre à jour

**Réglages**, tout en bas : **Mise à jour STRYXOS**. Un clic, et c'est fait. Tes réglages, tes jeux et tes fichiers ne bougent pas, et tu peux revenir à la version d'avant.

Chaque mise à jour est signée. STRYXOS refuse un fichier qui ne vient pas de nous.

## Bon à savoir

- Windows appartient à Microsoft. STRYXOS n'est pas un produit Microsoft, ne contient pas Windows et ne donne pas de licence.
- L'antivirus et les mises à jour de Windows restent allumés.
- C'est un projet jeune : essaie-le d'abord sur un PC qui ne craint rien.
- Un souci ? Écris-le dans [Issues](https://github.com/Yuzoky/stryxos-mises-a-jour/issues), avec une photo de l'écran.
