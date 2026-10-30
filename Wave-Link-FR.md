[Français](https://github.com/Fablitox/SoundBoardMaker/wiki/Wave-Link-FR) · [English](https://github.com/Fablitox/SoundBoardMaker/wiki/Wave-Link-EN) · [Accueil / Home](https://github.com/Fablitox/SoundBoardMaker/wiki)

# Wave Link — diffuser les sons dans votre microphone

**Wave Link est nécessaire pour diffuser les sons de Soundboard Maker comme entrée microphone dans la configuration prise en charge.** Sans ce routage, Soundboard Maker peut lire ses sons sur une sortie Windows, mais ne crée pas automatiquement de microphone virtuel que Discord ou un jeu peut sélectionner.

1. Installez et ouvrez **Elgato Wave Link**.
2. Dans Wave Link, configurez un canal pour les effets sonores (par exemple **SFX**) ou une sortie virtuelle adaptée à votre version.
3. Dans Soundboard Maker, choisissez comme **périphérique de sortie** le canal Wave Link correspondant, afin que les sons y soient envoyés.
4. Dans Wave Link, dirigez ce canal vers **MicrophoneFX** (option « Route to MicrophoneFX » lorsqu'elle est disponible) ou le mix microphone équivalent selon votre version.
5. Dans Discord ou le jeu, choisissez **Wave Link MicrophoneFX** comme périphérique d'entrée microphone, puis testez le résultat.

L'installation et les noms exacts des canaux peuvent varier selon la version de Wave Link. Voir le [guide officiel Elgato sur les soundboards et MicrophoneFX](https://help.elgato.com/hc/en-us/articles/13836129008269-Elgato-Wave-Link-How-to-use-a-Soundboard-with-MicrophoneFX).

> **À retenir :** Wave Link est requis pour **la diffusion dans l'entrée microphone** décrite ici, mais pas pour lire les sons localement sur un casque ou des haut-parleurs.

---
[Installation](https://github.com/Fablitox/SoundBoardMaker/wiki/Installation-FR) · [Wave Link](https://github.com/Fablitox/SoundBoardMaker/wiki/Wave-Link-FR) · [FAQ](https://github.com/Fablitox/SoundBoardMaker/wiki/FAQ-FR) · [Assistance](https://github.com/Fablitox/SoundBoardMaker/wiki/Assistance-FR)
