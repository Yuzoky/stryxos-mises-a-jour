<p align="center"><img src="images/bienvenue.jpg" width="720" alt="L'écran de bienvenue de STRYXOS"></p>

<h1 align="center">STRYXOS</h1>
<p align="center"><b>Windows 11, en verre et en étoiles.</b><br>Un Windows pensé pour jouer : beau, léger, et réglé dès le premier démarrage.</p>

> [!WARNING]
> **C'est une bêta.** Elle a surtout été essayée dans un PC virtuel, et **installée sur un seul vrai PC** pour l'instant. Installe-la sur un PC qui ne craint rien, pas sur ton PC principal. Un souci ? [Dis-le ici](https://github.com/Yuzoky/stryxos-mises-a-jour/issues).

## Ce que c'est

- Une barre, un menu, des réglages et un explorateur de fichiers à nous, tous dans le même style.
- Une installation à nous, de la clé jusqu'au bureau : clavier reconnu avec deux touches, compte Microsoft facultatif, ton style, tes applis.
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

- **STRYXOS** (fichier ZIP, 1 Go) : [Télécharger la V1 bêta](https://github.com/Yuzoky/stryxos-mises-a-jour/releases/download/v1-beta/STRYXOS-V1-beta.zip)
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

## 2. Démarrer sur la clé USB

Le plus souvent, **tu n'as rien à régler dans le BIOS**. Il faut juste dire au PC de démarrer sur la clé, une seule fois.

**Le plus simple, depuis Windows :**

1. Laisse la clé branchée.
2. Menu Démarrer, bouton Marche/Arrêt, puis garde la touche **Maj** enfoncée et clique sur **Redémarrer**.
3. Un écran bleu s'ouvre : clique sur **Utiliser un périphérique**.
4. Choisis ta clé. Elle peut s'appeler « USB », « UEFI », ou porter le nom de sa marque.

**Si tu ne vois pas « Utiliser un périphérique » :**

1. Éteins le PC, clé branchée.
2. Rallume-le et tapote tout de suite la touche de ta marque, plusieurs fois par seconde.
3. Un petit menu s'ouvre. Choisis ta clé avec les flèches, puis Entrée. Si elle apparaît deux fois, prends la ligne qui commence par **UEFI**.

| Ta carte mère ou ton portable | Menu pour choisir la clé | Entrer dans le BIOS |
|---|---|---|
| MSI | F11 | Suppr |
| ASUS, PC fixe | F8 | Suppr ou F2 |
| ASUS, portable | Échap | F2 |
| Gigabyte | F12 | Suppr |
| ASRock | F11 | F2 ou Suppr |
| HP | Échap, puis F9 | Échap, puis F10 |
| Dell | F12 | F2 |
| Lenovo | F12 | F1 ou F2 |
| Acer | F12 | F2 |

La touche peut changer d'un modèle à l'autre : regarde ce qui est écrit en bas de l'écran à l'allumage. Sur un portable, essaie aussi avec **Fn**. Chez Acer, F12 est parfois éteint : entre dans le BIOS et mets « F12 Boot Menu » sur **Enabled**.

<details><summary><b>La clé n'apparaît pas, ou l'installation refuse ce PC : quoi vérifier dans le BIOS</b></summary>

Essaie d'abord une autre prise USB, directement sur le PC, sans rallonge. Ensuite, entre dans le BIOS et regarde seulement ces trois réglages. Leur nom change selon la marque.

| Réglage | Ce qu'il faut | Où il se trouve souvent |
|---|---|---|
| Mode de démarrage | **UEFI**. « CSM » ou « Legacy » sur **Disabled** | Boot |
| TPM 2.0 | **Enabled**. Il s'appelle « fTPM » chez AMD, « PTT » chez Intel | Security, Advanced ou Trusted Computing |
| Secure Boot | **Enabled** | Boot ou Security |

- Enregistre et quitte avec **F10**, puis recommence l'étape 2.
- **Ton disque est chiffré (BitLocker) ?** Note sa clé de récupération avant de changer un réglage : Windows peut la demander ensuite.
- **Ton Windows actuel ne démarre plus après avoir coupé CSM ?** Il était installé à l'ancienne. Remets CSM comme avant et il repart.
- **Un message parle de « Secure Boot Violation » ?** Certaines cartes mères refusent la clé de Rufus. Mets Secure Boot sur Disabled le temps de l'installation, puis **remets-le sur Enabled juste après** : des jeux comme VALORANT peuvent en avoir besoin.
- **Ne touche à rien d'autre.** Surtout pas aux tensions, au mode SATA ou RAID, ni à « Clear TPM ».

Perdu ? Quitte sans enregistrer : choisis « Discard changes » ou « Exit without saving ». Rien n'aura changé.
</details>

## 3. Installer

1. Débranche tes autres disques si tu peux, PC éteint : un disque débranché ne peut pas être effacé par erreur.
2. Démarre sur la clé USB, comme expliqué juste au-dessus.
3. L'installation de STRYXOS s'ouvre. Elle te guide, une page à la fois :
   - **ton clavier** : appuie sur deux touches, elle le reconnaît ;
   - **ton compte** : sans compte Microsoft (juste ton nom), ou avec ;
   - **la licence de Windows**, à lire et à accepter ;
   - **le disque** : les disques en USB ne sont jamais proposés ;
   - **l'édition** : choisis celle de ta licence, Famille ou Professionnel.

| Ton compte | Le disque |
|---|---|
| ![Choix du compte](images/compte.jpg) | ![Choix du disque](images/disque.jpg) |

> [!CAUTION]
> Quand tu cliques sur **Effacer et installer**, tout ce qu'il y a sur le disque choisi est perdu pour toujours. Relis son nom avant de cocher la case.

4. Laisse le PC faire : il copie Windows, puis redémarre plusieurs fois. **Laisse la clé branchée** pendant la copie. Entre deux, l'écran peut rester noir un moment. Si l'écran « Windows est déjà copié » revient plusieurs fois, retire la clé et clique sur **Continuer**.
5. STRYXOS t'accueille : ton style, tes applis, et c'est prêt.

Avec un compte Microsoft, les pages de connexion sont celles de Microsoft : on ne peut pas les remplacer.

| La copie | Ton bureau |
|---|---|
| ![La copie de Windows](images/copie.jpg) | ![Le bureau de STRYXOS](images/bureau.jpg) |

## Mettre à jour

**Réglages**, tout en bas : **Mise à jour STRYXOS**. Un clic, et c'est fait. Tes réglages, tes jeux et tes fichiers ne bougent pas, et tu peux revenir à la version d'avant.

**La dernière version est la V4 bêta.** La clé pose la V1 bêta : une fois sur ton bureau, fais cette mise à jour, et tu as la V4 bêta. Fais-la quand tu ne joues pas. Ses nouveautés viennent d'être finies : elles ont été peu essayées sur de vrais PC.

Nouveau dans la V4 bêta : **Passer au mieux** choisit la meilleure bande de ta box et règle ta carte Wi-Fi (**Réglages**, **Internet**), un test dit d'où viennent les pics de ping, une page cherche pourquoi un jeu refuse ton PC, une autre dit si ton BIOS est à jour, et **Alléger Windows** enlève ce qui est en trop. Si ta connexion se passe mal après « Passer au mieux », le bouton **Remettre** rend tes anciens réglages.

Chaque mise à jour est signée. STRYXOS refuse un fichier qui ne vient pas de nous.

## Bon à savoir

- Windows appartient à Microsoft. STRYXOS n'est pas un produit Microsoft, ne contient pas Windows et ne donne pas de licence.
- L'antivirus et les mises à jour de Windows restent allumés.
- Pas encore dans la bêta : l'overclock, les ventilateurs et ton PC en 3D. Ils arriveront par mise à jour.
- Windows peut afficher « Éditeur inconnu » : STRYXOS n'a pas encore de signature payante.
- Sur un Windows neuf, la protection « Contrôle intelligent des applications » peut empêcher STRYXOS de s'ouvrir si elle s'allume. **Réglages**, **Compte et sécurité**, **Protection** te dit où elle en est (à partir de la V2 bêta). STRYXOS n'y touche jamais : c'est toi qui choisis.
- Dans un PC virtuel VirtualBox avec plusieurs processeurs, l'écran peut se figer : ça vient de VirtualBox. Avec un seul processeur, on ne l'a jamais vu.
- Un souci ? Écris-le dans [Issues](https://github.com/Yuzoky/stryxos-mises-a-jour/issues), avec une photo de l'écran.
