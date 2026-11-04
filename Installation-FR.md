[Français](https://github.com/Fablitox/SoundBoardMaker/wiki/Installation-FR) · [English](https://github.com/Fablitox/SoundBoardMaker/wiki/Installation-EN) · [Accueil / Home](https://github.com/Fablitox/SoundBoardMaker/wiki)

# Installer Soundboard Maker

Soundboard Maker s'installe sur **Windows 11 64 bits**. Prévoyez une sortie audio fonctionnelle pour la lecture et les captures concernées. Le logiciel fonctionne sans Stream Deck ; son intégration nécessite le logiciel Elgato Stream Deck et le plugin Soundboard Maker.

## 1. Télécharger Soundboard Maker

### Méthode recommandée — site officiel

Ouvrez la [page de téléchargement du site officiel](https://soundboardmaker.com/#download), puis cliquez sur **Télécharger l’application**. Ce bouton lance le téléchargement de l'installateur Windows, sans avoir à parcourir les fichiers d'une release GitHub.

### Méthode alternative — GitHub

Ouvrez la [dernière release publiée sur GitHub](https://github.com/Fablitox/SoundBoardMaker/releases/latest). Vous pouvez y consulter les notes de version et télécharger l'installateur Windows `.exe` dans la section **Assets**.

Les [releases précédentes](https://github.com/Fablitox/SoundBoardMaker/releases) restent accessibles si vous avez besoin de consulter une ancienne version. Aucune distribution ZIP/portable n'est prévue.

## 2. Installer le logiciel

1. Retrouvez l'installateur Windows téléchargé, dont le nom suit la forme `SoundboardMaker-Setup-<version>.exe`.
2. Vérifiez le nom du fichier, sa version et, lorsqu'elle est fournie dans la release correspondante, son empreinte **SHA-256**.
3. Lancez l'installateur et suivez les instructions à l'écran.
4. Ouvrez Soundboard Maker et configurez votre bibliothèque audio.

## 3. Installer le plugin Stream Deck (optionnel)

**Le plugin est facultatif : Soundboard Maker et son Soundboard intégré fonctionnent sans Stream Deck.** Pour utiliser les touches d'un Stream Deck, le logiciel **Elgato Stream Deck** est nécessaire.

Le plugin n'est pas encore disponible sur **Elgato Marketplace**. Son installation est actuellement manuelle :

1. Installez le logiciel officiel **Elgato Stream Deck**.
2. Depuis la [page de téléchargement du site officiel](https://soundboardmaker.com/#download), cliquez sur **Télécharger le plugin**. Vous pouvez aussi récupérer `com.soundboardmaker.streamdeck.streamDeckPlugin` dans les **Assets** de la [dernière release GitHub](https://github.com/Fablitox/SoundBoardMaker/releases/latest). Utilisez le plugin fourni avec la même release que l'application.
3. Ouvrez le fichier `.streamDeckPlugin` avec le logiciel Stream Deck et confirmez l'installation du plugin.
4. Vérifiez que Soundboard Maker est lancé et que les actions du plugin sont disponibles dans Stream Deck.

Le plugin possède sa propre version, qui peut différer de celle de l'application.

## 4. Configurer le microphone

**Elgato Wave Link est nécessaire pour diffuser vos sons vers le microphone virtuel dans la configuration prise en charge**, par exemple dans Discord ou un jeu. Soundboard Maker ne crée pas son propre microphone virtuel.

Wave Link n'est pas nécessaire pour une écoute classique au casque ou sur des enceintes.

Suivez le [guide Wave Link et MicrophoneFX](https://github.com/Fablitox/SoundBoardMaker/wiki/Wave-Link-FR) pour configurer le routage audio.

## 5. Mettre à jour Soundboard Maker

Soundboard Maker recherche les nouvelles releases au lancement et permet également un contrôle manuel dans l'application. Une nouvelle version disponible est signalée ; **le téléchargement et l'installation restent des actions de l'utilisateur**.

1. Terminez les éditions et captures en cours.
2. Consultez les notes de la [dernière release publiée](https://github.com/Fablitox/SoundBoardMaker/releases/latest) pour les éventuelles consignes spécifiques.
3. Téléchargez l'installateur depuis le [site officiel](https://soundboardmaker.com/#download) ou les **Assets** de cette release.
4. Vérifiez le fichier, puis lancez l'installateur et suivez ses instructions.
5. Après installation, vérifiez vos paramètres, bibliothèques et associations. Si vous utilisez Stream Deck, consultez aussi les indications de la release pour le plugin correspondant.

## 6. Assistance

- [Questions fréquentes](https://github.com/Fablitox/SoundBoardMaker/wiki/FAQ-FR) : réponses aux questions courantes.
- [Guide d'assistance](https://github.com/Fablitox/SoundBoardMaker/wiki/Assistance-FR) : informations à préparer et récupération des logs de diagnostic.
- [GitHub Issues](https://github.com/Fablitox/SoundBoardMaker/issues) : signaler un bug reproductible.
- [GitHub Discussions](https://github.com/Fablitox/SoundBoardMaker/discussions) : poser une question, donner votre avis ou proposer une idée.

Ne publiez jamais vos sons privés, des logs contenant des données personnelles ou un jeton GitHub.

---
[Accueil](https://github.com/Fablitox/SoundBoardMaker/wiki/Accueil) · [Wave Link](https://github.com/Fablitox/SoundBoardMaker/wiki/Wave-Link-FR) · [FAQ](https://github.com/Fablitox/SoundBoardMaker/wiki/FAQ-FR) · [Assistance](https://github.com/Fablitox/SoundBoardMaker/wiki/Assistance-FR)
