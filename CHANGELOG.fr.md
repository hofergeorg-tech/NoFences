# Journal des modifications

Toutes les modifications importantes de ce fork.
English: [CHANGELOG.md](CHANGELOG.md) · Deutsch: [CHANGELOG.de.md](CHANGELOG.de.md) ·
Italiano: [CHANGELOG.it.md](CHANGELOG.it.md) · Español: [CHANGELOG.es.md](CHANGELOG.es.md)

## [2.16.1] - 2026-12-14

### Sécurité
- Compilé avec le runtime .NET 10.0.16 (mises à jour de sécurité de décembre 2026). La 2.16.0 contenait encore la 10.0.15. Pour NoFences, comptent surtout CVE-2026-133293 (opérations de socket asynchrones sous Windows, utilisées par chaque widget en ligne) et CVE-2026-136570 / CVE-2026-128145 (System.Text.Json). Le code de NoFences n'a pas changé.

## [2.16.0] - 2026-11-28

### Nouveautés
- Widget Cours : les ETF et fonds peuvent être saisis par code ISIN (ex. IE00B4L5Y983). NoFences cherche une place de
  cotation sur Yahoo Finance et l'affiche à côté de l'ISIN ; les ISIN inconnus de Yahoo sont indiqués « introuvable ».

## [2.15.0] - 2026-10-31

### Nouveautés
- Une barrière ou un widget cliqué passe devant les fenêtres ouvertes – plus besoin de fermer les fenêtres pour l'atteindre. Il retourne sur le bureau dès que vous cliquez sur une autre fenêtre ou le bureau. Désactivable dans Paramètres → Bureau.

## [2.14.2] - 2026-10-27

### Sécurité
- Compilé avec le runtime .NET 10.0.14, qui corrige la faille du décodeur Brotli CVE-2026-111497 (« Brotli2Shell »). NoFences ne décompresse pas de données Brotli, aucune voie d'attaque n'était connue ; le runtime intégré est simplement de nouveau à jour.

## [2.14.1] - 2026-10-24

### Modifications
- Les lignes Freeze de logs\log.txt indiquent aussi le type de blocage : tout le PC/processus était figé, NoFences était occupé, ou il attendait quelque chose (p. ex. un autre programme). Cela aide à trouver les courts blocages qui n'étaient liés à aucune tâche marquée.

## [2.14.0] - 2026-10-19

### Nouveautés
- **Horloge et calendrier** en fait plus : cadran numérique, analogique ou binaire (clic droit → Cadran), numéros de semaine, défilement des mois avec la molette ou les flèches (avec Ctrl une année entière, un clic sur le nom du mois revient), et un fence plus grand affiche plusieurs mois, jusqu'à une année entière.

## [2.13.2] - 2026-10-16

### Corrections
- « Rechercher les mises à jour maintenant » répond par une boîte de dialogue au lieu d'une notification (Windows les masque en mode jeu ou « ne pas déranger », et le bouton semblait ne rien faire) ; une nouvelle version s'installe directement depuis celle-ci.

## [2.13.1] - 2026-10-16

### Nouveautés
- L'historique du presse-papiers affiche l'heure de copie de chaque entrée, avec les secondes (les jours précédents aussi avec la date) ; les entrées épinglées gardent leur heure.

### Corrections
- Un clic dans une barrière qui en chevauche une autre ne la fait plus passer derrière l'autre ; elle passe devant les autres barrières (toujours sous les fenêtres normales) et les autres gardent leur ordre.

## [2.13.0] - 2026-10-09

### Modifications
- **Moins de widgets, plus rapides** : moniteur système, lecteurs, corbeille, jeux, temps de jeu, promos Steam, Twitch et page web ont été supprimés. Ils ralentissaient NoFences (listes de processus, compteurs matériels, disques en veille) ou dépendaient de services non officiels ; le widget page web faisait en plus tourner un navigateur caché. Leurs barrières sont retirées au premier démarrage (une notification les liste ; la dernière sauvegarde les contient encore). L'exe est aussi plus petit.
- **L'historique du presse-papiers masque les mots de passe** : ce qui y ressemble (une ligne, sans espaces, 8 à 64 caractères mélangés) s'affiche en points, sans info-bulle et sans épinglage (donc jamais enregistré en clair) ; un clic le copie quand même. À désactiver dans le menu du widget.
- Le rangement depuis le bureau déplace les gros fichiers en arrière-plan au lieu de figer les barrières.
- Les mises à jour ne sont installées que si le téléchargement correspond à la somme de contrôle indiquée par GitHub pour la version.
- Les erreurs des widgets vont dans `logs\log.txt` ; les icônes périmées sont retirées de la mémoire.
- Les actus des jeux ne regardent plus que Steam (Epic, GOG et Xbox n'ont jamais servi).

## [2.12.0] - 2026-10-08

### Modifications
- **Importation plus sûre** : si un fichier de barrières importé renvoie vers d'autres ordinateurs (`\\server\…`), NoFences les liste et, par défaut, importe sans eux – les afficher ferait se connecter Windows à ces ordinateurs avec votre compte. Seuls les fichiers de style (`.json`) sont repris d'une importation.
- Les éléments sur des chemins réseau ne sont plus touchés avant leur ouverture : icône du type au lieu de la miniature, pas d'aperçu au survol. Les lecteurs réseau injoignables ne ralentissent plus les barrières.

## [2.11.0] - 2026-10-08

### Corrections
- **Petits blocages** : le double-clic sur le bureau ne fait plus saccader toute la souris quand NoFences est occupé (son crochet souris a maintenant son propre thread ; avant, Windows pouvait aussi le désactiver en silence). La lecture du presse-papiers, la copie/le déplacement des fichiers déposés sur une barrière et l'ouverture des éléments ne font plus attendre les barrières – les grosses copies ne figent plus NoFences ni la fenêtre de l'Explorateur d'où elles viennent.

### Nouveautés
- NoFences remarque quand il se fige et écrit dans logs\log.txt ce qui était en cours (ligne Freeze: …), les plantages aussi.

### Modifications
- **Mesure des FPS supprimée** : elle nécessitait un assistant avec droits d'administrateur. NoFences n'en a désormais jamais besoin. Si elle était activée, NoFences propose une fois de supprimer la tâche planifiée restante.

## [2.10.0] - 2026-10-05

### Nouveautés
- **Notes** : progression de la liste dans le titre, éléments faits à la fin ou masqués, listes qui se décochent chaque jour/semaine/mois, sous-éléments avec flèches, compteurs cliquables `[3/8]`, calculs (`650 + 80 =` → 730), `#tags` colorés (un clic cherche), tableaux, taille du texte avec Ctrl+molette, **modèles** (aussi personnels), les 20 dernières **versions** à restaurer, **export** en Markdown ou PDF et impression.

## [2.9.0] - 2026-10-05

### Nouveautés
- **Mise en forme des notes** : souligné, barré, surlignage en couleur et fanions de priorité (!!! / !! / !) en plus du gras et de l'italique – avec une barre de mise en forme au-dessus de l'éditeur et Ctrl+B / I / U / H.

### Modifications
- Le style **Planche** utilise désormais de vraies photos (lard, fromage, pain, saucisse, cornichons, radis sur bois) au lieu de formes dessinées.

### Corrections
- Une barrière qui se déplie (replier quand la souris s'éloigne) s'ouvre désormais toujours au-dessus des barrières voisines.

## [2.8.0] - 2026-10-04

### Nouveautés
- Nouveau style **Planche (lard et fromage)** : une planche en bois avec du lard, du fromage, du pain et des radis. Les barres latérales peuvent avoir un **style de fond** (Groupe → Ancrer au bord de l'écran → Fond de la barre), p. ex. une table en bois avec une nappe à carreaux et de quoi manger entre les barrières.

## [2.7.0] - 2026-10-04

### Nouveautés
- **Barre latérale** : ancrez un groupe de barrières au bord gauche, droit, haut ou bas d'un écran (clic droit → Groupe → Ancrer au bord de l'écran). Elle glisse quand la souris touche le bord ou réserve sa place comme la barre des tâches ; jamais au-dessus des jeux en plein écran.

## [2.6.0] - 2026-10-04

### Nouveautés
- **Traductions personnelles** : Paramètres → Général → « Traductions personnelles… » ouvre le dossier `lang` avec un modèle anglais. Un fichier comme `nl.json` ajoute une langue, un `fr.json` avec quelques textes ne modifie que ceux-ci. Tous les textes sont désormais dans un fichier JSON par langue.
- **Drapeaux pour chaque langue** : le menu des langues affiche de vrais drapeaux (flag-icons), les langues personnelles ont donc aussi leur drapeau (par le code de langue, une région comme `pt-BR` ou `"_flag": "at"` dans le fichier de langue).
- **Annuler (Ctrl+Z)** pour la suppression, le déplacement, le redimensionnement et le renommage des barrières ainsi que le retrait, le déplacement et le renommage des éléments ; aussi « Annuler : … » dans le menu de la zone de notification et de la barrière.
- **Groupes de barrières** : clic droit → Groupe. Les barrières d'un groupe se déplacent ensemble et se replient ensemble sur leur barre de titre.
- **Barrières** : ouvrir les dossiers dans la barrière (flèche dans le coin, contenu en retrait en dessous), **notes sur les éléments** (info-bulle), **utilisation et rangement** (éléments jamais ouverts en suggestion), **image de fond** ou motif par barrière et **ouvrir les fichiers avec** un programme choisi.
- Les **notes** reconnaissent les rendez-vous (« lundi 14:00 Dentiste », « demain 9:30 … », « 12.10. 15:00 … ») et proposent un rappel 15 minutes avant ; minuteurs et réveils qui sonnent peuvent être **reportés** de 5 ou 10 minutes. Nouveaux outils : **générateur de mots de passe** (copie sans historique du presse-papiers) et **infos réseau** (adresses, Wi-Fi, routeur ; un clic copie).

### Modifications
- **Toutes les données à côté de NoFences.exe**, rangées en dossiers (`config`, `backups`, `themes`, `media`, `cache`, `logs`, `lang`). Les données des versions précédentes sont copiées une fois ; dans un dossier de programme non accessible en écriture (Program Files, WinGet), elles restent dans `%LocalAppData%\NoFences`, rangées de la même façon.

## [2.5.0] - 2026-10-04

### Nouveautés
- **Jeux** : temps de jeu de chaque jeu détecté, compté automatiquement et affiché sous sa jaquette ; tri par les plus joués.
- Widgets **actus des jeux** (annonces et notes de mise à jour de vos jeux Steam) et **Twitch en direct** (qui est en direct, avec notification).
- **Promos Steam** réglables : promos, meilleures ventes, nouveautés ou seulement votre liste de souhaits ; remise minimale, prix maximal, nombre.
- Widgets **minuteur et réveil** (minuteurs rapides, réveils les jours choisis, sonne même masqué), **habitudes** (cocher les 7 derniers jours, séries) et **progression du temps** (jour, semaine, mois, année).
- **Rappel de pause** après 30 à 120 minutes d'utilisation active (Paramètres → Automatisation).
- Le **calendrier de l'horloge** marque les jours avec des rendez-vous.
- **Barrières** : marques de couleur pour les éléments (Maj+clic droit → Marquer, ou Ctrl+1…6), tri **les plus utilisés d'abord**, **aperçu au survol** (contenu des dossiers, grand aperçu d'images/PDF).
- **Autres barrières** : **modèles** (configuration gaming, bureau, minimal), une **étagère** qui se vide toute seule, **favoris du navigateur** (Chrome, Edge, Brave, Vivaldi, Opera) et **dossiers ouverts récemment**.
- **Raccourci propre à chaque barrière** (Ctrl+Maj+F1…F12) pour l'afficher au premier plan, même depuis un autre profil.
- Les barrières peuvent **s'estomper** quand la souris est loin (Paramètres → Bureau) ; chaque barrière peut être exclue.
- Outils : **afficher/masquer les icônes du bureau** et **déplacer toutes les barrières vers un autre écran**.
- **Profils** : démarrer des programmes avec un profil (et les fermer en le quittant, si souhaité) ; **fond d'écran selon l'heure** (Paramètres → Automatisation).
- **Notes** : protection par mot de passe (chiffrée, se verrouille seule après 2 minutes), coller des **images** avec Ctrl+V, enregistrer des **notes vocales**.
- L'**historique du presse-papiers** garde aussi les images ; **épinglez** des entrées (clic droit) pour qu'elles restent en haut, même après un redémarrage.
- **Moniteur système** avec courbe de deux minutes et **alerte quand la carte graphique chauffe trop** ; **test de débit** dans le widget réseau.
- Le **widget batterie** affiche aussi les **manettes et appareils Bluetooth** ; nouveau widget **Démarrage auto** (activer/désactiver les programmes au démarrage de Windows).
- Outils : **code QR** (texte ou lien du presse-papiers), **loupe** ; "Ranger les dossiers" trouve les **fichiers en double**.
- **Météo** : alerte pluie pour les deux prochaines heures (« Pluie dans env. 20 min »), lever et coucher du soleil, phase de la lune.
- **Créateur de styles** : créez votre propre style en quelques clics (couleurs, polices, bordure, coins) avec aperçu en direct ; nouveau style **Contraste élevé** avec grand texte.
- Nouveau widget **Page web** : une petite page (tableau de bord, page d'état …) directement dans la barrière, actualisée régulièrement.
- **Promos Steam** : une liste de souhaits non publique fonctionne via son **lien de partage**.
- Les **promos Steam** affichent toutes les promotions en cours (pas seulement celles mises en avant ; d'autres se chargent en défilant) et chaque jeu en promo de votre liste de souhaits.

## [2.4.2] - 2026-10-03

### Modifications
- **Nettoyer des dossiers** (avant : Nettoyer les téléchargements) : ajoutez d'autres dossiers que Téléchargements ; tous
  sont parcourus ensemble, une colonne indique où se trouve chaque élément. La liste des dossiers est gardée.

### Corrections
- Les listes défilantes (promos Steam, actualités, rendez-vous, tâches) restaient décalées et bloquées après avoir agrandi la barrière.

## [2.4.1] - 2026-10-03

### Nouveautés
- La **recherche** trouve aussi les applications du menu Démarrer et les pages des paramètres Windows, et calcule
  (`12*7`, `200*15%` ; Entrée copie).
- Widgets **temps d'écran** (programmes utilisés aujourd'hui / 7 jours, reste sur ce PC), **son** (volume, muet, micro,
  changer de périphérique) et **état des services** (RSI, Discord, Epic Games, GitHub… d'après leurs pages d'état).
- **Mode concentration** : le minuteur passe à un profil choisi pendant les tours de concentration.
- **Raccourcis de profil** Ctrl+Alt+F1…F9 (F10 : toutes les barrières) et un **fond d'écran par profil**.
- **Assistant de bureau** : range les icônes du bureau dans de nouvelles barrières par type (proposé au premier démarrage).
- **Règle à l'écran** en pixels, centimètres ou pouces (Outils ▸ Règle à l'écran – dans la zone de notification et le menu de chaque barrière).
- **Pipette de couleur** avec loupe (copie #RRGGBB) et **Nettoyer les téléchargements** (anciens fichiers, les plus gros d'abord, vers la corbeille).
- **Note rapide** de partout avec Ctrl+Alt+N ; **mise en forme des notes** (titres, listes, citations, lignes, gras, italique).
- **Rappels répétés** (chaque jour, en semaine, chaque semaine, chaque mois) et un widget **liste de tâches** avec échéances.
- Widgets **horloge mondiale**, **mode d'alimentation** (aussi par profil) et **promos Steam** (liste de souhaits d'abord).

### Modifications
- **Menus groupés** : Nouveau widget ▸ Temps et planning / Infos et actualités / Système / Jeux et médias ; Style ▸ De base /
  Jeux et technique / Travail et quotidien / Loisirs / Post-it / Styles personnels.
- **Actualités** plus lisibles : titres en gras sur deux lignes au plus, la source dans la couleur d'accent, séparateurs.

### Corrections
- Les widgets actualités et cours affichaient « Pas de connexion au service » quand un flux échouait.
- Une page web saisie comme flux trouve maintenant le flux annoncé par la page, ou indique clairement que ce n'est pas un flux.
- Une mise à jour échouée n'efface plus les titres, cours ou rendez-vous déjà affichés ; nouvel essai après 30 secondes.
- Les problèmes des widgets en ligne sont écrits dans log.txt dans le dossier des données.

## [2.4.0] - 2026-10-03

### Nouveautés
- **Widgets** : horloge et calendrier, moniteur système (CPU, RAM, charge et température du GPU, FPS), lecteurs,
  corbeille, temps de jeu et compte à rebours. Menu de la zone de notification ou d'une barrière → Nouveau widget.
- **Temps de jeu** pour n'importe quel jeu : choisissez son exe, NoFences enregistre combien de temps il tourne
  (aujourd'hui, semaine, mois, total, en cours).
- **Compte à rebours** jusqu'à une date, avec un titre.
- Widgets **météo** (Open-Meteo, sans compte), **en cours de lecture** avec commandes, **réseau** avec graphique et
  ping, **historique du presse-papiers** (en mémoire seulement, respecte les gestionnaires de mots de passe) et **batterie**.
- Widget **jeux** : les jeux installés depuis Steam (avec jaquettes), Epic, GOG et l'application Xbox ; un clic les lance.
- **Rendez-vous** depuis des liens d'agenda (.ics : Google, Outlook, iCloud), y compris récurrents.
- Widgets **cadre photo**, **minuteur de concentration (Pomodoro)**, **actualités** (RSS/Atom avec flux prêts) et
  **cours** (actions, indices, cryptos).
- **Recherche dans toutes les barrières** (Ctrl+Alt+F) : raccourcis, contenu des dossiers, onglets et notes.
- **Profils** comme « Travail » et « Jeux » : changement depuis la zone de notification, attribution par clic droit →
  Afficher dans le profil.
- **Automatisation** : changer de profil pendant qu'un programme tourne ou à heures fixes ; masquer les barrières en
  plein écran ; style par défaut clair/sombre selon Windows ou l'heure.
- **Plusieurs PC** : barrières dans un dossier partagé comme OneDrive.
- Style **Couleur d'accentuation Windows** – 25 styles au total.
- **Français et espagnol** ; menu **Langue** avec drapeaux dans la zone de notification et dans chaque barrière.
- Bouton **Faire un don** (À propos et Paramètres → Mises à jour).
- **Mesure des FPS** (facultative, désactivée par défaut) : un petit assistant avec droits d'administrateur compte les
  images du programme au premier plan ; Windows demande une fois, les paramètres expliquent pourquoi.
- Barrière **« Fichiers récents »** et **barre de lancement rapide** (icônes seules, noms en info-bulle).
- **Onglets** dans les barrières de raccourcis.
- **Seulement sur ce bureau virtuel** par barrière.
- **Export/import** des barrières et des styles personnels, par ex. vers un autre PC.
- **Fenêtre de paramètres** (zone de notification → Paramètres) pour tout ce qui concerne l'application ; le menu est
  beaucoup plus court.
- **Paramètres de barrière** repensés, avec sections et aperçu en direct.
- **Fenêtre À propos** avec version, crédits et liens.
- **8 nouveaux styles** : Documents, Multimédia, Musique, Sport, Photos, Voyages, Cuisine, Nature ; chaque style a une
  couleur d'accent pour les widgets.

### Corrections
- OK dans les paramètres d'une barrière de raccourcis supprimait tous ses raccourcis.
- Ouvrir les paramètres d'un widget provoquait un plantage.
- Dans le post-it, les éléments débordaient en bas sur l'ombre du papier.
- Le raccourci « Afficher les barrières au premier plan » était collé au texte du menu.
- L'entrée sélectionnée dans la barre latérale des paramètres devenait illisible.

## Versions précédentes

Les versions 2.0.0 à 2.3.0 sont décrites dans le [journal en anglais](CHANGELOG.md). NoFences est basé sur
[Twometer/NoFences](https://github.com/Twometer/NoFences) de Twometer et ses contributeurs.

[2.4.1]: https://github.com/hofergeorg-tech/NoFences/releases/tag/v2.4.1
[2.4.0]: https://github.com/hofergeorg-tech/NoFences/releases/tag/v2.4.0
