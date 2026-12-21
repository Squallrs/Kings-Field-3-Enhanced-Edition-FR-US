# King’s Field III · Traduction française sur PlayStation

**Bêta publique · v1.0.0-RC1**  |  Projet indépendant de Squallrs

[**Télécharger la RC1 sur GitHub**]([https://github.com/Squallrs/Kings-Field-III-FR/releases/tag/v1.0.0-RC1](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/tag/v1.0.0-RC1)) · [Signaler un problème](https://github.com/Squallrs/Kings-Field-III-FR/issues/new?title=%5BRC1%5D%20&body=%2A%2ASupport%20et%20version%2A%2A%0A%0A%0A%2A%2AProfil%20ou%20nom%20du%20BIN%20g%C3%A9n%C3%A9r%C3%A9%2A%2A%0A%0A%0A%2A%2ALieu%20ou%20menu%2A%2A%0A%0A%0A%2A%2A%C3%89tapes%20pour%20reproduire%2A%2A%0A%0A%0A%2A%2AR%C3%A9sultat%20observ%C3%A9%2A%2A%0A%0A%0A%2A%2AR%C3%A9sultat%20attendu%2A%2A%0A%0A%0A%2A%2ACapture%20facultative%2A%2A%0A) · [Voir les retours](https://github.com/Squallrs/Kings-Field-III-FR/issues)

Le troisième épisode japonais est sorti aux États-Unis sous le titre **King’s Field II**. Ce patch se lance sous Windows et s’applique à votre propre image du disque américain **SLUS-00255**. Il crée une copie en français au format BIN/CUE et conserve le mode NTSC du jeu américain.

Dans **Assets**, choisissez **`KF3-FR-PS1-v1.0.0-RC1.zip`**. Les archives *Source code* contiennent les fichiers du dépôt. Le jeu et le BIOS ne sont pas fournis.

## Ce que vous pouvez essayer

- **Traduction seule** — 563 pages de dialogues et leur historique, menus, messages système, descriptions, équipements, magies, pancartes, bestiaire et textes des cinématiques. Les voix d’origine et les commandes classiques sont conservées.
- **Version améliorée** — choisissez séparément le temps de jeu par sauvegarde, les deux sticks analogiques et la vitesse de rotation horizontale. Les touches d’origine restent utilisables.
- **Présentation japonaise** — retrouvez l’écran titre et les deux démos de King’s Field III, ou gardez la présentation américaine. Aucun disque japonais supplémentaire n’est demandé par le lanceur.
- **US + options** — conservez les textes anglais et activez une ou plusieurs améliorations.

| Réglage de la version améliorée | Fonction |
| --- | --- |
| Stick gauche | Avancer, reculer et se déplacer latéralement |
| Stick droit | Tourner et regarder vers le haut ou le bas, sans inversion |
| Rotation | ×1, **×1,125 par défaut** ou ×1,25, à la croix et au stick droit |
| Temps de jeu | Compteur HH:MM:SS dans les écrans de chargement et de sauvegarde, avec arrêt en pause |

## Installation sous Windows

1. **Faites une copie de votre carte mémoire** avant les essais. Prévoyez trois blocs libres pour un nouvel emplacement et au moins 600 Mo libres pour la nouvelle image.
2. Extrayez tout le ZIP dans un même dossier. Laissez les dossiers `Base` et `Modules` à côté du lanceur. Le PPF isolé est incomplet.
3. Lancez `Appliquer-Windows.cmd` et choisissez le **BIN américain d’origine, décompressé et non modifié**. Si la fenêtre ne s’ouvre pas, utilisez `Appliquer-Console.cmd`.
4. Sélectionnez vos options, cliquez sur **Créer l’image patchée** et choisissez un dossier de sortie distinct. Attendez la confirmation `Termine. BIN et CUE verifies.`
5. Sur émulateur, ouvrez le CUE généré avec son BIN à côté. Pour les sticks, sélectionnez une DualShock au port 1 et activez le mode analogique. Sur PS1 avec PSIO, gardez un dossier de test séparé. Pour un premier essai, démarrez le jeu à froid.

Le nom du fichier indique les choix. Par exemple, `KF3-RC1-JP-R1A1T1.bin` correspond au jeu **en français** avec présentation japonaise, rotation ×1,125, sticks et compteur actifs. Le fichier `Lisez-moi.txt` du kit détaille les autres combinaisons.

## Participer au test

La RC1 a fait l’objet d’essais sur PCSX-ReARMed. Des versions antérieures ont aussi tourné sur PS1 avec PSIO et sur Verdite3. Les retours sur cette RC1 sont particulièrement utiles sur ces deux supports et sur le lanceur Windows. Pour un premier essai sur Verdite3, privilégiez **Traduction seule**.

Même dix minutes de jeu peuvent aider. Essayez un dialogue puis son historique, un panneau, le menu d’équipement ou une sauvegarde suivie d’un redémarrage. Un retour sur une zone avancée est aussi très utile.

- Vérifiez d’abord les [signalements existants](https://github.com/Squallrs/Kings-Field-III-FR/issues). Ouvrez ensuite un ticket par problème.
- Précisez le support et sa version, le **nom du BIN généré**, le lieu, les étapes et le résultat observé. En cas d’échec avant la création du BIN, indiquez la version de Windows et le message exact.
- Une capture ou une photo de l’écran aide beaucoup. Masquez vos informations personnelles. Ne joignez ni image disque, ni BIOS, ni carte mémoire. Pour les révélations sur l’histoire, indiquez « spoiler » dans le titre sans y révéler la scène.

Les noms *Morning Star*, *Blood Star* et *Flash* restent volontairement en anglais. Le titre d’une ancienne sauvegarde dans le BIOS passe à *KING’S FIELD 3* lors de sa réécriture en français. Écrire ensuite avec une édition sans compteur peut faire perdre la précision en secondes.

## Vérifier les fichiers

| Fichier | Taille en octets | SHA-256 |
| --- | ---: | --- |
| ZIP de la RC1 | 82 135 160 | `0705b1d4e19b635bb2caa196589dfbac1a84bba183d68f8c25c142e9bddabc28` |
| BIN US original | 571 766 496 | `3ca3c3e03e16abd2a224eb430d6e848d3dc685d8adb4988353bb120b73635518` |

Le lanceur vérifie le BIN d’origine et l’image créée. Pour une nouvelle version du patch, repartez toujours du disque US d’origine.

## Crédits

Jeu original de FromSoftware. Projet amateur gratuit et non officiel piloté par **Squallrs**. La traduction et le développement des outils ont bénéficié de l’aide de ChatGPT. Squallrs a revu le lexique et testé le projet en jeu. La validation de l’ensemble de l’aventure se poursuit avec les joueurs.
