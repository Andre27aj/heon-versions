# Journal des versions

Toutes les versions de Héon, de la plus récente à la plus ancienne. Le détail de chaque version est aussi sur la page [Releases](https://github.com/Andre27aj/heon-versions/releases).

## 1.1.1 — 2026-12-23

- Correction d’un plantage : fermer l’aperçu avant impression (⌘P) pendant qu’il préparait les pages pouvait faire quitter Héon.

## 1.1.0 — 2026-12-23

- **Extensions perso** : écris tes propres extensions (sites + CSS + JS), à la main ou avec l’IA (« Créer avec l’IA », « Corriger avec l’IA »). Chacune tourne à part, seulement sur ses sites, sans accès aux mots de passe, cartes, adresses ni fichiers, et jamais en navigation privée. Une extension nouvelle, modifiée ou importée arrive en pause : tu vois son code et tu l’actives toi-même. Export et import en .zip.
- **Claude Desktop** (facultatif, coupé par défaut) : Claude peut voir tes onglets, ouvrir une page, lire une page avec ton accord (site par site) et écrire des extensions perso, toujours en pause. Jamais les onglets privés, mots de passe, cartes, adresses ni cookies.
- **Catalogue** : les extras (DeArrow, Return YouTube Dislike, YouTube sans miniatures ni Shorts, .mov sur Google Drive, aperçu des liens, LanguageTool…) sont rangés dans un catalogue, avec leurs sites et les services qu’ils contactent. Sur une installation neuve, rien du catalogue ne tourne tant que tu ne l’ajoutes pas ; une mise à jour garde ce que tu utilisais.
- **LanguageTool désactivé par défaut** : il envoyait le texte tapé à languagetool.org. Si tu l’utilisais, Héon te prévient une fois et te laisse le réactiver.
- Interface entièrement traduite en anglais.

## 1.0.61 — 2026-12-21

Copier le lien (⇧⌘C ou clic droit sur un onglet) donne maintenant une adresse propre, sans les paramètres de pistage (utm, fbclid, si=…). Clic droit sur un onglet : « Fermer les onglets de ce site » ferme d'un coup tous les onglets du jour du même site (Rouvrir possible pendant 5 s).

## 1.0.60 — 2026-12-21

Barre de recherche (⌘T) : si l'adresse tapée est déjà ouverte dans la barre latérale, Héon va sur cet onglet au lieu d'en ouvrir un nouveau. Ça marche aussi avec un simple domaine (ex. youtube.com) et avec l'adresse d'origine d'un onglet épinglé.

## 1.0.59 — 2026-12-20

Caméra : le choix fait dans Réglages › Général › Caméra s'applique enfin aux sites (il était ignoré en 1.0.58). L'écran de blocage du Temps d'écran affiche de nouveau ses textes au lieu de « null ».

## 1.0.58 — 2026-12-20

Caméra : nouveau réglage (Réglages › Général › Caméra) pour choisir la caméra donnée aux sites, au lieu de la première de la liste (par exemple la caméra virtuelle d'OBS). Le choix fait dans le site reste prioritaire.

## 1.0.57 — 2026-12-19

Jeux : les jeux qui se jouent à la souris (viser, tourner la caméra) réagissent de nouveau aux clics, par exemple Small Magic. Héon accorde maintenant le verrouillage du pointeur (Échap le rend).

## 1.0.56 — 2026-12-19

Retrait du réglage « Vidéos sans HDR » ajouté en 1.0.55 : les fondus au noir pendant les vidéos venaient de l'option macOS « Atténuer les lumières clignotantes » (Réglages Système › Accessibilité › Mouvement), pas du HDR. Le HDR revient comme avant.

## 1.0.55 — 2026-12-19

Vidéos : plus de fondus au noir ni de sauts de luminosité sur les écrans XDR (nouveau réglage « Vidéos sans HDR », actif par défaut : les sites envoient la version normale de la vidéo). La pastille de vitesse ne clignote plus au-dessus des vidéos, et le bouton « Image dans l'image » caché n'intercepte plus les clics.

## 1.0.54 — 2026-12-19

Clic droit mieux rangé : selon ce qui est sous la souris (lien, texte sélectionné, champ, fond de page), réglages du site regroupés dans « Ce site ». ⌘+clic plus fiable : les cartes et boutons qui changent de page ouvrent un nouvel onglet, deux ⌘+clics rapides donnent bien deux onglets, les liens d'applis web (#/…) aussi.

## 1.0.53 — 2026-12-11

Barre latérale : les traits et contours qui apparaissent quand on glisse un onglet ne restent plus affichés après le glisser.

## 1.0.52 — 2026-12-11

Boutons latéraux de la souris : page précédente / suivante. Renommer un onglet ne s'ouvre plus par erreur au double-clic (clic droit › Renommer). Lecteur PDF : pivoter tourne tout le document, ⌘C / ⌘A marchent, et les PDF lus ne s'entassent plus sur le disque (la sélection de texte à la souris peut encore rater parfois, en cours de correction). ⌘+clic : plusieurs liens d'affilée ouvrent bien chacun leur onglet, dans l'ordre. Mémoire : un onglet caché de plus de 1 Go s'endort après 15 min, une page de plus de 2 Go propose de se recharger, et un gestionnaire de tâches (⇧⎋) montre ce que prend chaque page.

## 1.0.51 — 2026-12-01

Performances : la mise à jour des listes du bloqueur de pubs ne recompile plus rien quand elles n'ont pas changé (avant : près d'une minute de processeur à fond et ~770 Mo tous les 3 jours) et attend le secteur sur batterie ; plus de capture de la page affichée toutes les 6 secondes.

## 1.0.50 — 2026-11-30

Barre latérale masquée : elle sort du bord gauche en douceur (glissement et fondu) au lieu d'apparaître d'un coup, garde son fond en rentrant, et ne sort plus quand la souris ne fait que passer.

## 1.0.49 — 2026-11-29

Vidéos : moins de clignotements et de noirs (lecteurs vidéo, YouTube) — les boutons de Héon posés sur les vidéos (vitesse, image dans l'image) n'utilisent plus d'effet de flou, connu pour faire clignoter les vidéos dans WebKit.

## 1.0.48 — 2026-11-28

Plein écran : les sous-titres dessinés par les lecteurs vidéo restent affichés — le lecteur entier passe en plein écran, pas la vidéo seule.

## 1.0.47 — 2026-11-27

Extensions : Héon signale celles qui dépendent de fonctions propres à Chrome (panneau latéral, débogueur…), à l'installation, dans la liste, et explique pourquoi leur icône n'ouvre rien (ex. l'extension Claude).

## 1.0.46 — 2026-11-27

Moins de gadgets : la couleur de la fenêtre ne suit plus la musique. L'agent IA et le mode batterie passent dans Réglages › Labs, désactivés par défaut.

## 1.0.45 — 2026-11-27

Mode batterie : sur batterie faible, Héon met en veille les onglets en arrière-plan, met en pause les vidéos muettes cachées, passe YouTube en 480p et affiche le temps d'autonomie gagné (mesuré). La fenêtre prend la couleur de la pochette de ce qui joue. Agent IA (⌥⌘A) : confie une tâche, l'IA pilote un onglet visible et te demande avant de payer, envoyer ou supprimer. Héon se pilote depuis NotchIsland et MacDeck (lecture, pistes, espaces, son, IA).

## 1.0.44 — 2026-11-26

Le lecteur de la barre latérale n'apparaît plus pour les sites silencieux (Gemini…) : seulement quand du son sort vraiment.

## 1.0.43 — 2026-11-26

Son par site : volume jusqu'à 400 %, voix plus claire, basses (centre de contrôle du site). Onglets de pub bloqués : les lecteurs vidéo et régies n'ouvrent plus d'onglets de pub à chaque clic. Temps d'écran : temps passé par site, semaine, limites quotidiennes (Réglages › Temps d'écran). Adresses e-mail privées @duck.com proposées sur les formulaires d'inscription (Réglages › Mots de passe). Échap ferme les Réglages, mots de passe et autres fenêtres.

## 1.0.42 — 2026-11-26

L'image dans l'image remarche partout : PiP automatique en changeant d'onglet, bouton PiP sur les vidéos, mini-lecteur et bouton PiP des sites (macOS l'avait désactivée pour les navigateurs comme Héon).

## 1.0.41 — 2026-11-26

⌘N après avoir fermé la dernière fenêtre n'ouvre plus deux fenêtres.

## 1.0.40 — 2026-11-25

Nouvel onglet : plus de cadre bleu sur les raccourcis ; un raccourci va sur le favori ou l'onglet déjà ouvert au lieu d'en rouvrir un ; vraie icône des sites

## 1.0.39 — 2026-11-25

Personnalisation : contour de la page sélectionnée (style, couleur, épaisseur), icône du Dock, grain, arrondi/marge/ombre des pages, sidebar à droite et mode compact, taille et police de l'interface, thème de nuit, galerie et partage de thèmes, page nouvel onglet (heure, raccourcis, message, fond), police de tous les sites

## 1.0.38 — 2026-11-25

Traduction de page par l'IA sur place (⌥⌘T, bouton Original), intros et génériques YouTube sautés (SponsorBlock), Boost rapide : couleurs et police en direct

## 1.0.37 — 2026-11-25

Contrôle de sécurité des mots de passe (⌥⌘P) : Héon repère ceux qui ont fuité sur Internet (sans jamais envoyer le mot de passe), ceux réutilisés sur plusieurs sites et ceux trop simples ; alerte à l'enregistrement et une fois par semaine

## 1.0.36 — 2026-11-25

Aperçu des liens (⇧ au survol) ; titres d'onglets courts écrits par l'IA ; « Cherche pour moi » (⌘T puis ⌥↩) : Héon lit plusieurs sites et répond avec les sources ; l'IA se souvient de toi (Réglages › IA › Mémoire) ; mots de passe dans les Réglages, ajout et modification à la main ; plus d'adresse proposée sur un champ e-mail seul

## 1.0.35 — 2026-11-24

⌘W dans une fenêtre sans onglet ferme la fenêtre ; ⌘W agit toujours sur la fenêtre au premier plan

## 1.0.34 — 2026-11-24

Un clic n'ouvre plus deux onglets ; ⌘+clic ouvre bien en arrière-plan sur YouTube et les applis web ; ⌃Tab ne propose plus les onglets fermés ; plus de roue de chargement au survol d'un onglet

## 1.0.33 — 2026-11-24

Corrige les vidéos qui chargeaient sans fin dans un onglet préparé à l'avance (⌘T, survol, ⌃Tab) après un rechargement. Les notifications des sites restent actives après un changement de réglage. Sortie du plein écran plus sûre.

## 1.0.32 — 2026-11-20

Une vidéo qui joue continue quand tu changes d'onglet : en image dans l'image (par défaut, même sur les sites qui la bloquaient) ou dans un mini-lecteur en bas de la barre latérale (Addons et sécurité › « Quand tu quittes un onglet qui joue une vidéo »).

## 1.0.31 — 2026-11-20

Sélectionne un mot ou un passage : « ✦ Expliquer · Traduire » ouvre une bulle sur la page, la réponse s'écrit au fil de l'eau. Bouton « Image dans l'image » au survol de toutes les vidéos, même sur les sites qui l'ont désactivée.

## 1.0.30 — 2026-11-20

⌘T répond tout de suite aux calculs, pourcentages, conversions (unités, devises) et heures dans une autre ville — Entrée copie. Notes par espace dans la barre latérale (clic droit › Ajouter aux notes, ou glisser). Remplir un formulaire avec l'IA à partir d'un texte (⌥⌘I) — jamais les mots de passe ni les cartes, rien n'est envoyé.

## 1.0.29 — 2026-11-20

Notifications des sites (Gmail, Messenger…) dans macOS, autorisées site par site. Profils séparés (Héon › Profil) : onglets, historique, mots de passe, extensions et connexions à part. Après un plantage, Héon propose de rouvrir tes onglets. ⌘P ouvre un aperçu avant impression (orientation, échelle, PDF). Sécurité : un site ne peut plus utiliser le canal interne de Héon.

## 1.0.28 — 2026-11-20

« Demander à l'IA » s'ouvre dans un onglet Héon IA : la réponse s'écrit au fil de l'eau, on continue la conversation, on peut arrêter, copier, réessayer. « Demander à la page » ouvre la conversation à côté de la page. Peek et Little Héon ont le style de Héon (couleur de l'espace, page arrondie, navigation).

## 1.0.27 — 2026-11-20

« Demander à l'IA » répond enfin avec les modèles locaux qui réfléchissent (qwen3…) ; le panneau de l'IA se ferme (✕ ou Échap) et ne revient plus tout seul. Plein écran vidéo : un seul Échap suffit pour en sortir ; ⌘Tab ramène sur la vidéo.

## 1.0.26 — 2026-11-20

Lecteur PDF : le pincement au trackpad zoome et dézoome, double tap à deux doigts pour zoomer / revenir, et ⌘+ / ⌘− / ⌘0 agissent sur le PDF (et non plus sur la page cachée dessous).

## 1.0.25 — 2026-11-19

Lecteur PDF : rotation des pages (⌥ : toutes), compteur de pages, ajuster à la largeur. ⌘S et le bouton Télécharger enregistrent le vrai fichier PDF (avec tes annotations), vérifié avant d'être écrit — fini les PDF corrompus. Préparation des passkeys (activées quand Héon sera signé par Apple).

## 1.0.24 — 2026-11-19

Plusieurs onglets sélectionnés (⌘ clic / ⇧ clic) : barre d'actions en bas de la sidebar, « Mettre de côté » (le groupe se rouvre d'un clic dans « Mis de côté », synchronisé entre tes Mac), et glisser la sélection d'un coup. Échap désélectionne.

## 1.0.23 — 2026-11-19

« Effacer les données du site » efface aussi les vieux cookies repris de l'ancienne version de Héon (ils revenaient et bloquaient certains sites).

## 1.0.22 — 2026-11-19

« Effacer les données du site » supprime aussi chaque cookie du site un par un : un ancien jeton resté en double pouvait bloquer un site (erreurs 403).

## 1.0.21 — 2026-11-19

⌫ dans une page sans champ de texte (jeux comme Tusmo, Wordle…) ne fait plus revenir à la page précédente, comme dans Safari.

## 1.0.20 — 2026-11-19

⌃Tab plus fluide : fondu enchaîné entre les onglets, dernier aperçu affiché pendant le réveil d'un onglet. Plein écran vidéo (YouTube…) : la fenêtre de Héon est masquée pendant le plein écran, ⌘Tab ramène sur la vidéo.

## 1.0.19 — 2026-11-19

Au lancement, plus aucune page ne se charge toute seule. ⌃Tab ne montre que les onglets ouverts depuis le lancement.

## 1.0.18 — 2026-11-19

Masquer un élément d’une page pour de bon (⇧⌘H) · Rechercher un mot dans tous les onglets (⌥⌘F) · Lecteur PDF avec surlignage et notes · Rapports de plantage (copier / signaler) · ⌃Tab plus rapide.

## 1.0.17 — 2026-11-19

⌘T plus clair : moins de suggestions, les sites visités récemment d’abord, « Demander à l’IA » juste sous le premier choix (⌘↩). Menus rangés comme dans Safari et Chrome.

## 1.0.16 — 2026-11-19

IA : l’IA sur ton Mac (Ollama ou LM Studio) est maintenant le choix par défaut — gratuite, sans compte, rien ne sort du Mac.

## 1.0.15 — 2026-11-19

IA : connexion avec ton compte OpenRouter (Claude, Gemini, GPT sans clé à coller) et IA gratuite sur ton Mac avec Ollama ou LM Studio — Réglages › IA.

## 1.0.14 — 2026-11-19

IA : tu peux maintenant utiliser ton abonnement ChatGPT (via Codex, l’outil officiel d’OpenAI) au lieu d’une clé API — Réglages › IA › Codex.

## 1.0.13 — 2026-11-18

Réglages refaits dans le style de Héon ; glisser un onglet sur un autre dans la sidebar ouvre un split view ; la séparation du split view se redimensionne à la souris (curseur ⟺, aussi au bord de la sidebar)

## 1.0.12 — 2026-11-18

Addons YouTube intégrés : SponsorBlock (saute les sponsors), Return YouTube Dislike, DeArrow (titres et miniatures sans putaclic) ; correcteur d'orthographe et de grammaire LanguageTool dans les champs de texte

## 1.0.11 — 2026-11-18

Adresses et cartes bancaires remplies automatiquement (Touch ID pour les cartes) ; liste de lecture avec copie hors ligne (⇧⌘D) ; ouvrir un fichier local (⇧⌘O) ; ouvrir la page dans Safari, Chrome… ; QR code de la page ; notes par site ; toujours couper le son d'un site ; ⌘T « @ » pour chercher dans les onglets ouverts

## 1.0.10 — 2026-11-18

⇧⌘T rouvre aussi après un redémarrage, les onglets épinglés et les archivés ; ⌘G / ⇧⌘G, ⌘E, ⌘. pour arrêter, ⌥⌘U code source, ⇧⌘] / ⇧⌘[ pour changer d'onglet, ⌃M pour couper le son, dupliquer l'onglet, correcteur d'orthographe et lecture à voix haute

## 1.0.9 — 2026-11-18

Aperçu des .mov sur Google Drive (lecture directe, même en « traitement en cours ») ; ⇧⌘S pour enregistrer la page en PDF, image, archive web, HTML ou texte

## 1.0.8 — 2026-11-18

Import Chrome/Arc : mots de passe et connexions.

## 1.0.7 — 2026-11-18

Fermer une page coupe le son tout de suite.

## 1.0.6 — 2026-11-18

Suggestions de recherche dans ⌘T (réglage, jamais en privé), page vide teintée de la couleur de l'espace.

## 1.0.5 — 2026-11-18

Barre de recherche plus basse, sans vide.

## 1.0.4 — 2026-11-17

Nouveau réglage : désactiver le split view.

## 1.0.2 — 2026-11-15

Clics et ⌘+clic réparés (YouTube s'ouvre directement), ⌘W sans boucle, rien d'ouvert au lancement, rangée du haut comme avant, ⌘O dans les fenêtres par-dessus, page vide sobre, plus d'aperçu au survol, onglets prêts à l'avance (ouverture instantanée), pré-connexion aux sites fréquents, mode Chrome par site, extensions qui voient les onglets, synchro iCloud plus fiable, écran de sécurité, export vers Mots de passe d'Apple.

## 1.0.1 — 2026-11-15

- Corrige un bug : fermer un onglet pouvait en rouvrir en boucle, et l'ouverture des onglets était lente
- Retour de la disposition d'avant : l'adresse dans la barre latérale (avec le bouton copier le lien), les boutons et les pastilles de la fenêtre bien alignés en haut, la fenêtre translucide teintée par l'espace
- La barre latérale masquée réapparaît quand la souris touche le bord gauche
- Animations plus douces : barre latérale, changement d'espace, dossiers, changement d'onglet, messages, barre de commande
- Sélection de plusieurs onglets (⌘ clic, ⇧ clic) : fermer, épingler, déplacer, ranger dans un dossier
- Glisser un onglet sur la page ouvre le split view
- La page choisie dans ⌘T se prépare pendant la frappe
- « Annuler » après « Effacer » les onglets du jour, bouton Archive en bas de la barre latérale

## 1.0.0 — 2026-11-15

Héon est réécrit en Swift avec WebKit (le moteur de Safari) : l’app pèse 6 Mo au lieu de 250, démarre instantanément et consomme bien moins de mémoire. Tes espaces, onglets, mots de passe et ton historique sont repris tels quels, et tu restes connecté à tes sites.

Nouveau :
- Centre de contrôle du site (à gauche de l’adresse) : bloqueur, mode sombre, zoom, Boost, permissions, capture
- Bloqueur dans le moteur, avec bandeaux de cookies et liste française
- Dossiers vivants : pull requests GitHub, flux RSS, chaîne YouTube
- Agenda en direct : ta prochaine réunion dans la barre latérale, avec « Rejoindre »
- Synchro iCloud chiffrée entre tes Macs
- Titres d’onglets propres, groupes d’onglets, onglets renommés
- Bibliothèque (⌘Y) : archive, historique, captures, téléchargements
- Lueur de chargement, page « onglet planté », thème qui suit macOS, sons discrets, astuces de raccourcis
- IA facultative (ta clé Anthropic) : ranger et renommer les onglets, résumer une page
- AppleScript, liens heon:// et commande heon
- Interface en français ou en anglais

**Installer** : télécharge Heon-arm64.dmg, ouvre-le et glisse Héon dans Applications (macOS 14 ou plus récent, puce Apple). Les versions déjà installées se mettent à jour toutes seules.

## 0.4.2 — 2026-11-15

Fond d'écran et barre ⌘T centrés sur la zone des pages

## 0.4.1 — 2026-11-15

Espace vide centré sur la fenêtre

## 0.4.0 — 2026-11-15

Anglais, mode sombre des sites, capture d'écran, lecteur, raccourcis, zoom par site, effacer les données

## 0.3.0 — 2026-11-15

Apparence : dégradés, fonds d'écran image, GIF et vidéo

## 0.2.9 — 2026-11-14

Nom du site toujours lisible dans l'adresse

## 0.2.8 — 2026-11-14

Bouton pour copier le lien de la page

## 0.2.7 — 2026-11-14

Sélecteur Ctrl+Tab avec aperçus, vidéos en pause dans les onglets en arrière-plan

## 0.2.6 — 2026-11-14

⌘+clic ouvre les liens en arrière-plan sur tous les sites

## 0.2.5 — 2026-11-14

Préchargement au survol invisible.

## 0.2.4 — 2026-11-14

## 0.2.3 — 2026-11-14

Electron 45, mode lecture, mots de passe forts, Mots de passe d'Apple

## 0.2.2 — 2026-11-14

- Balayage à deux doigts sur le trackpad : page précédente / suivante, avec la flèche comme dans Safari
- Appui long sur un lien : aperçu de la page (Peek), comme le toucher prolongé de l’iPhone
- Pincer pour zoomer
- Partager (AirDrop, Messages, Mail, Notes…) : clic droit sur une page ou un lien
- Handoff : la page ouverte dans Héon apparaît sur ton iPhone / iPad (et inversement)
- Dock : menu « Nouvelle fenêtre / Navigation privée », rebond de la pile Téléchargements, notification à la fin d’un téléchargement
- Coup d’œil (Quick Look) sur les téléchargements : barre d’espace
- Matière « verre » pour les fenêtres, la barre de commande et les notifications ; couleur d’accentuation de macOS

## 0.2.1 — 2026-11-14

**Installer** : télécharge `Heon-0.2.1-arm64.dmg` ci-dessous, ouvre-le et glisse Héon dans Applications. Premier lancement : voir le [mode d’emploi](https://github.com/Andre27aj/heon-versions#installer).

Espaces, onglets épinglés et dossiers, barre de commande, Peek, split view, Little Héon, fenêtres de navigation privée, sélection de plusieurs onglets, bloqueur de pubs, vitesse des vidéos, mots de passe chiffrés, extensions Chrome, import Arc / Chrome / Safari. Mises à jour automatiques et signées.
