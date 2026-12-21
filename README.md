# King’s Field III · PS1 twin-stick controls, Playtime & French translation

**[English](#english) · [Français](#français)**   |   [**Download ZIP · Télécharger le ZIP**](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/download/v1.0.0-RC1/KF3-FR.US-PS1-v1.0.0-RC1.zip)   |   [GitHub Release · Page de la RC1](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/tag/v1.0.0-RC1)

**King’s Field II (USA) · SLUS-00255**  ·  Public beta / Bêta publique  ·  v1.0.0-RC1  ·  Squallrs

**Play in English with twin-stick controls.** Choose **English + options** to keep the original English text. You can use both sticks at the original turn speed, with or without a playtime counter.

**Jouez en français, avec ou sans les améliorations.** Choisissez **Traduction seule** pour les commandes d’origine ou **Français + options** pour personnaliser les contrôles et le compteur de temps.

## English

**Already playing RC1?** Keep your image. This update adds a bilingual patcher and an English guide. The same settings produce the same game.

In North America, the third King’s Field game was released as **King’s Field II**. This patch targets the original US PlayStation disc. It adds controls directly to the PS1 game and keeps the D-pad and shoulder buttons available. The French translation is optional.

### Keep the game in English

1. Download [**`KF3-FR.US-PS1-v1.0.0-RC1.zip`**](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/download/v1.0.0-RC1/KF3-FR.US-PS1-v1.0.0-RC1.zip) from [the RC1 release page](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/tag/v1.0.0-RC1). Extract the entire ZIP on Windows, including `Base` and `Modules`. The PPF alone is incomplete. GitHub’s *Source code* archives do not include the patch kit.
2. **Back up your memory card.** Allow three free blocks for a new save and at least 600 MB of disk space for the output.
3. Run **`Appliquer-Windows.cmd`**. Select **English** at the top right if needed. Click **Browse…** and select your own clean, uncompressed **King’s Field II (USA) BIN**.
4. Under **Game version**, select **English + options**. Changing the interface language keeps the selected game version. The default game is in French. Look for **Game in English** and a profile starting with **US-**, then choose at least one enhancement.
5. Click **Create patched image**, select a separate output folder and wait for `Done. BIN and CUE verified.` The patcher creates a verified BIN/CUE pair and leaves your original file untouched.
6. On an emulator, open the generated CUE with its BIN in the same folder. Set port 1 to DualShock and enable analog mode. On PS1 with PSIO, use a separate test folder. Start from a cold boot.

| Setting | What it does |
| --- | --- |
| **Twin-stick controls** | Move forward, back and sideways with the left stick. Turn and look up or down with the right stick. Push up to look up. Use the D-pad in menus. |
| **Turn speed** | Horizontal turning on the D-pad and right stick. Pick ×1 for stock speed, ×1.125 for 12.5% faster or ×1.25 for 25% faster. Walking speed and vertical look speed stay unchanged. |
| **Playtime counter** | Adds an HH:MM:SS timer for each save slot on the load and save screens. It stops while paused. Reloading restores the time saved on the card. |

**Just want the sticks?** Check *Twin-stick controls*, uncheck *Playtime counter* and select *×1*. The profile should read `US-R0A1T0`. For both sticks, the timer and 12.5% faster turning, use `US-R1A1T1`.

The US profile keeps the US title screen and demos. Both French modes offer the Japanese title screen and two demo sequences. Choose *French translation only* for French with stock controls, or *French + options* for French with optional enhancements.

If the window does not open, run `Appliquer-Console.cmd`. Select **2** for the English interface, then **3** for *English + options*. Answer with **Y** or **N**. See `Readme-EN.txt` for the full guide.

### Help test the patch

RC1 has been tested in selected scenarios on PCSX-ReARMed. Earlier builds also ran on PS1 with PSIO and on Verdite3. Reports on RC1 itself are welcome, especially from original hardware. This release has yet to be verified across the entire game.

[Report an issue in English](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/issues/new?title=%5BRC1%5D%20&body=%2A%2ASystem%20and%20version%2A%2A%0A%0A%0A%2A%2AProfile%20or%20output%20BIN%20filename%2A%2A%0A%0A%0A%2A%2ALocation%20or%20menu%2A%2A%0A%0A%0A%2A%2ASteps%20to%20reproduce%2A%2A%0A%0A%0A%2A%2AWhat%20happened%2A%2A%0A%0A%0A%2A%2AWhat%20you%20expected%2A%2A%0A%0A%0A%2A%2AScreenshot%20%28optional%29%2A%2A%0A) · [Check existing reports](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/issues)

Include your setup, the output BIN **filename** and the steps to reproduce the issue. If the launcher failed, include your Windows version and the exact message. Keep disc images, BIOS files and memory card files private. Writing a save with the timer disabled may discard the seconds recorded by the timer.

## Français

**Vous jouez déjà à la RC1 ?** Gardez votre image. Cette mise à jour ajoute un lanceur bilingue et un guide en anglais. À réglages identiques, le jeu reste le même.

Le troisième épisode japonais est sorti aux États-Unis sous le titre **King’s Field II**. Ce patch conserve le mode NTSC américain et crée une nouvelle image BIN/CUE à partir de votre disque US.

### Choisir son édition

- **Traduction seule** — 563 pages de dialogues et leur historique, menus, messages système, descriptions, équipements, magies, pancartes, bestiaire et textes des cinématiques. Les voix et les commandes d’origine sont conservées.
- **Français + options** — la même traduction avec double stick, compteur par sauvegarde et rotation réglable. Chaque option peut être activée séparément.
- **Anglais + options** — textes, écran titre et démos américains avec au moins une amélioration au choix.

Les deux éditions françaises proposent l’écran titre et les deux démos japonaises en option. Le lanceur ne demande aucun disque japonais. *Morning Star*, *Blood Star* et *Flash* restent volontairement en anglais.

| Réglage | Fonction |
| --- | --- |
| **Sticks analogiques** | Stick gauche pour avancer, reculer et se déplacer latéralement. Stick droit pour tourner et regarder en haut ou en bas, sans inversion. La croix et les gâchettes restent disponibles. |
| **Vitesse de rotation** | Rotation horizontale à la croix et au stick droit. ×1 pour la vitesse d’origine, **×1,125 par défaut** en version améliorée ou ×1,25. La marche et la visée verticale restent inchangées. |
| **Temps de jeu** | Compteur HH:MM:SS par emplacement dans les écrans de chargement et de sauvegarde. Il s’arrête en pause et reprend la durée enregistrée lors du chargement. |

### Installation sous Windows

1. Sous **Assets** sur la [page de la RC1](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/tag/v1.0.0-RC1), téléchargez [**`KF3-FR.US-PS1-v1.0.0-RC1.zip`**](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/releases/download/v1.0.0-RC1/KF3-FR.US-PS1-v1.0.0-RC1.zip). Les archives *Source code* contiennent les fichiers du dépôt.
2. **Faites une copie de votre carte mémoire.** Prévoyez trois blocs libres pour un nouvel emplacement et au moins 600 Mo libres pour la nouvelle image.
3. Extrayez tout le ZIP, y compris les dossiers `Base` et `Modules`. Le PPF isolé est incomplet. Lancez `Appliquer-Windows.cmd`. En haut à droite, choisissez **Français** si nécessaire. Cliquez sur **Parcourir…** pour choisir le **BIN américain d’origine, décompressé et non modifié**. En mode console, lancez `Appliquer-Console.cmd` et choisissez **1** pour le français.
4. Sous **Version du jeu**, choisissez votre édition. Les drapeaux indiquent la langue du jeu. Changer la langue du lanceur conserve vos choix. Réglez les options, cliquez sur **Créer l’image patchée** et sélectionnez un dossier de sortie distinct. Attendez la confirmation `Terminé. BIN et CUE vérifiés.` Le fichier d’origine reste intact.
5. Sur émulateur, ouvrez le CUE généré avec son BIN à côté. Sélectionnez une DualShock au port 1 et activez le mode analogique pour les sticks. Sur PS1 avec PSIO, utilisez un dossier de test séparé. Démarrez à froid.

Le fichier `KF3-RC1-JP-R1A1T1.bin` correspond au jeu **en français** avec présentation japonaise, rotation ×1,125, sticks et compteur actifs. Le fichier `Lisez-moi.txt` détaille les autres combinaisons.

### Participer au test

La RC1 a fait l’objet d’essais ciblés sur PCSX-ReARMed. Des versions antérieures ont aussi tourné sur PS1 avec PSIO et sur Verdite3. Pour cette bêta, les retours sur le lanceur Windows et les essais sur console sont particulièrement utiles. Sur Verdite3, commencez de préférence par **Traduction seule**.

[Signaler un problème en français](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/issues/new?title=%5BRC1%5D%20&body=%2A%2ASupport%20et%20version%2A%2A%0A%0A%0A%2A%2AProfil%20ou%20nom%20du%20BIN%20g%C3%A9n%C3%A9r%C3%A9%2A%2A%0A%0A%0A%2A%2ALieu%20ou%20menu%2A%2A%0A%0A%0A%2A%2A%C3%89tapes%20pour%20reproduire%2A%2A%0A%0A%0A%2A%2AR%C3%A9sultat%20observ%C3%A9%2A%2A%0A%0A%0A%2A%2AR%C3%A9sultat%20attendu%2A%2A%0A%0A%0A%2A%2ACapture%20facultative%2A%2A%0A) · [Voir les retours](https://github.com/Squallrs/Kings-Field-3-Enhanced-Edition-FR-US/issues)

Même dix minutes de jeu peuvent aider. Essayez un dialogue et son historique, un panneau ou une sauvegarde suivie d’un redémarrage. Mentionnez votre configuration et le **nom du BIN généré**. En cas d’échec du lanceur, précisez la version de Windows et le message exact. Une photo du problème est utile. Ne joignez ni image disque, ni BIOS, ni carte mémoire.

Le titre d’une ancienne sauvegarde dans le BIOS passe à *KING’S FIELD 3* lors de sa réécriture en français. Écrire ensuite avec une édition sans compteur peut faire perdre la précision en secondes.

## File checks · Vérification des fichiers

| File / Fichier | Bytes / Octets | SHA-256 |
| --- | ---: | --- |
| RC1 ZIP · EN/FR | 82 143 326 | `a25eb99d8f743f09a221c0352c1277c338e7772e0ef358a8aec68bf1585aaaee` |
| Original US BIN | 571 766 496 | `3ca3c3e03e16abd2a224eb430d6e848d3dc685d8adb4988353bb120b73635518` |

Always start from your clean US BIN. No disc image or BIOS is included.  
Repartez toujours de votre BIN US d’origine. Aucune image disque ni aucun BIOS ne sont fournis.

## Credits · Crédits

Original game by FromSoftware. **Squallrs** led this free, unofficial project, reviewed the terminology and playtested the game. ChatGPT assisted with translation and development.

Jeu original de FromSoftware. Projet amateur gratuit et non officiel piloté par **Squallrs**, qui a revu le lexique et testé le projet en jeu. Traduction et développement avec l’aide de ChatGPT.
