# Titan Player 0.3.0

Lecteur multimédia indépendant pour vos playlists M3U et Xtream Codes. Version de test, sans chaînes ni abonnement fournis. Téléchargez uniquement le fichier de votre plateforme. [Voir les téléchargements](https://github.com/oxmaka/Titan-Player/releases/tag/v0.3.0).

**Vous avez déjà Titan IPTV ?** Les deux applications sont distinctes. Pour mettre à jour Titan IPTV, utilisez son propre système de mise à jour. Les paquets de cette page installent ou mettent à jour uniquement Titan Player.

## Android 7.1 et versions compatibles

[APK ARM pour la plupart des téléphones et box](https://github.com/oxmaka/Titan-Player/releases/download/v0.3.0/Titan-Player-ARM-0.3.0.apk) · [APK complet, incluant x86 et x64](https://github.com/oxmaka/Titan-Player/releases/download/v0.3.0/Titan-Player-Complet-0.3.0.apk)

Installez un seul APK. Si vous avez Titan Player 0.1.0, ouvrez le nouvel APK et acceptez **Mettre à jour**. Ne désinstallez rien. La signature de test est conservée. Le lien de mise à jour intégré à partir de cette version ouvre la page GitHub des téléchargements.

Depuis l’accueil, ouvrez **Votre espace**. Il est également accessible dans **Sources → Réglages → Votre espace**. Sur les fiches, utilisez **Votre espace** pour ajouter un titre, suivre une série et régler son générique. Rouvrez l’application pour renouveler la sélection personnalisée.

Pendant la lecture locale, ouvrez **Options** pour les sous-titres externes (lien ou fichier via le sélecteur Android) ou l’enregistrement du direct. Captures de 5, 15, 30, 60 ou 120 minutes, dans l’espace de l’application. Utilisez **Votre espace → Enregistrements** pour arrêter une capture, la lire ou la supprimer. Le Cast ne transmet pas les sous-titres externes ajoutés au lecteur.

## Windows

[ZIP Windows x64](https://github.com/oxmaka/Titan-Player/releases/download/v0.3.0/Titan-Player-Windows-x64-0.3.0.zip)

Extrayez le ZIP complet dans un nouveau dossier et lancez **Titan Player.exe** en conservant les fichiers voisins. Ce prototype Windows x64 est sans signature d’éditeur. Il reprend le compteur local de 7 jours du profil Windows, sans réinitialiser les essais précédents. L’achat est une simulation sans paiement réel.

Ouvrez **Votre espace** en haut de la fenêtre. Les commandes de suivi et de générique sont sur la fiche série. Dans la fenêtre du lecteur, utilisez **Options** pour ajouter un fichier de sous-titres local, ouvrir un lien ou enregistrer un direct autorisé (1 à 180 minutes). Retrouvez les captures dans **Votre espace → Enregistrements**.

## LG webOS 6

[Paquet LG](https://github.com/oxmaka/Titan-Player/releases/download/v0.3.0/fr.oxmaka.titanplayer_0.3.0_all.ipk) · [Catalogue Homebrew Channel](https://raw.githubusercontent.com/oxmaka/Titan-Player/main/apps.json)

Dans Homebrew Channel, ajoutez ce catalogue dans les dépôts personnalisés puis recherchez **Titan Player**. Installez ou choisissez **Update**. Conservez votre installation et les dépôts des autres applications. La première installation du paquet 0.1.0 n’avait pas de catalogue de mise à jour.

~~~text
https://raw.githubusercontent.com/oxmaka/Titan-Player/main/apps.json
~~~

Depuis le menu latéral, ouvrez **Votre espace**. Ajoutez un titre directement sur sa fiche. En lecture locale, **CC +** permet de rechercher ou d’ouvrir des sous-titres par lien HTTPS. **REC** lance une courte capture du direct après confirmation.

La capture expérimentale sur LG s’arrête à 115 secondes ou environ 32 Mio, selon la première limite atteinte. Elle requiert un flux MPEG-TS direct, sans redirection. Elle est enregistrée dans le stockage local de l’application, sous réserve d’espace disponible. Utilisez **Votre espace → Enregistrements** pour la retrouver ou la supprimer. La lecture du fichier capturé reste à vérifier sur votre modèle.

## Ce que vous pouvez essayer

- **Pour vous** s’appuie sur les favoris, les lectures et la liste personnelle. La sélection privilégie les genres ou catégories que vous consultez. En l’absence d’historique, elle présente les ajouts récents. Les calculs se font sur l’appareil.
- **À regarder plus tard** permet de conserver films et séries indépendamment des favoris.
- **Calendrier des séries** affiche les dates de diffusion connues. Dans une fiche série, choisissez **Suivre sur TVmaze**, vérifiez le titre avant envoi et sélectionnez la bonne série. Le titre saisi puis le numéro de série TVmaze servent à interroger ce service. Aucun identifiant de playlist n’est nécessaire. Suivi limité à 12 séries.
- **Nouveaux épisodes** regroupe les diffusions survenues depuis le dernier relevé. Une alerte s’affiche dans le lecteur à la prochaine actualisation. Actualisez le calendrier à la demande. Vous ne recevrez pas de notification système avec l’application fermée. Une diffusion annoncée ne garantit pas la disponibilité chez votre fournisseur. Données de [TVmaze](https://www.tvmaze.com/api), sous [licence CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/), dates adaptées à l’heure locale.
- **Générique automatique** mémorise le début et la fin en secondes sur la fiche d’une série. Exemple pour un générique de 10 à 55 secondes, saisissez 10 puis 55. Ce passage sera sauté pendant la lecture locale des épisodes compatibles. Si les génériques changent de place, modifiez le repère ou désactivez-le. Le lecteur ne réalise pas d’analyse visuelle de la vidéo.
- **Masquer les doublons** conserve la première version d’un même titre de même type et année dans le catalogue affiché. Des flux différents ou des homonymes peuvent être regroupés. **Restaurer les doublons** les réaffiche. Aucune suppression chez le fournisseur.
- **Sous-titres externes** accepte des fichiers SRT et WebVTT UTF-8. Utilisez un lien HTTPS direct ou une recherche par titre dans votre propre catalogue JSON. Le fichier du catalogue est téléchargé et la recherche s’effectue localement. Utilisez uniquement des sources de confiance et des sous-titres que vous êtes autorisé à employer. Aucun annuaire payant ni identifiant tiers n’est intégré.
- **Enregistrements** concerne les directs MPEG-TS accessibles en clair pour lesquels vous avez explicitement le droit d’enregistrer. Une deuxième connexion peut être utilisée. Confirmez avant la capture, gardez l’application ouverte et assurez-vous d’avoir suffisamment d’espace libre. Les flux HLS, les flux protégés et l’enregistrement programmé ne sont pas pris en charge. La lecture dépend des codecs de l’appareil.
- **Langue** permet de choisir français, anglais ou espagnol pour la navigation et les principales commandes. Certains écrans, dialogues et diagnostics restent en français. Le lecteur ne traduit pas les contenus des fournisseurs.

### Format du catalogue de sous-titres

Dans **Votre espace → Catalogue de sous-titres**, indiquez l’adresse HTTPS d’un fichier suivant ce modèle. Les liens ci-dessous sont fictifs. Chaque entrée associe un titre, une langue et un lien direct vers un fichier.

~~~json
[
  { "title": "Voyage S01E01", "lang": "fr", "url": "https://example.test/voyage-fr.vtt" },
  { "title": "Voyage S01E01", "lang": "es", "url": "https://example.test/voyage-es.srt" }
]
~~~

### Retour de test

Indiquez le modèle, la version du système, celle de l’application et les étapes pour reproduire le problème. Ne publiez aucun mot de passe, code d’accès, URL de playlist, sauvegarde ou capture contenant ces informations.