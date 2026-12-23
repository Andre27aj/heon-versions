<div align="center">

<sub>[English](README.md) · **Français**</sub>

<img src="assets/hero.jpg" alt="Héon, le navigateur rapide et calme pour Mac" width="100%">

**Un navigateur calme et natif pour Mac : onglets verticaux, espaces, et des extensions que tu écris avec Claude.**<br>
Gratuit. Sans pub. Sans compte. Sans pistage.

<br>

<a href="https://github.com/Andre27aj/heon-versions/releases/latest/download/Heon-arm64.dmg"><img src="https://img.shields.io/badge/T%C3%A9l%C3%A9charger_pour_Mac-8B5CF6?style=for-the-badge&logo=apple&logoColor=white" alt="Télécharger pour Mac" height="46"></a>

<br>

<a href="https://github.com/Andre27aj/heon-versions/releases/latest"><img src="https://img.shields.io/github/v/release/Andre27aj/heon-versions?label=version&color=c47cff" alt="Dernière version"></a>
<img src="https://img.shields.io/badge/macOS_14+-puce_Apple-a99cff" alt="macOS 14+, puce Apple">
<img src="https://img.shields.io/badge/prix-gratuit-f58fb6" alt="Gratuit">
<img src="https://img.shields.io/badge/natif-Swift_%2B_WebKit-ff8fb1" alt="Natif : Swift + WebKit">

<sub>Mac avec puce Apple (M1 et suivants) · macOS 14 ou plus récent · mises à jour automatiques et signées</sub>

</div>

---

## Tu viens d’Arc ?

Héon importe tes **espaces, onglets épinglés, dossiers et favoris** d’Arc. Tant que ce n’est pas fait, ⌘T te propose **Importer depuis Arc** ; c’est aussi dans le menu Fichier (Importer › Depuis Arc…).

> **Importe avant de désinstaller Arc.** Héon lit le fichier de la barre latérale d’Arc (`~/Library/Application Support/Arc/StorableSidebar.json`). Si tu supprimes Arc et ses données avant, il n’y a plus rien à importer. Après l’import, Héon garde une copie de ce fichier dans son propre dossier.

Les favoris, l’historique et les mots de passe de **Chrome, Brave, Edge, Vivaldi et Arc**, et les favoris et l’historique de **Safari**, s’importent aussi (Fichier › Importer › Depuis un autre navigateur).

## Ce qui le rend différent

1. **Écris tes propres extensions avec Claude.** Dis ce que tu veux (« cache les commentaires sur ce site », « mets le fond en vert sur exemple.com ») et l’IA écrit le CSS et le JavaScript. Avec l’IA réglée dans Héon (Addons et sécurité › Extensions perso › Créer avec l’IA), ou en connectant **Claude Desktop**, qui peut créer et corriger des extensions pour toi. Une extension nouvelle ou modifiée arrive toujours **en pause** : tu vois ses sites et son code, et tu l’actives toi-même. Chacune tourne à part, seulement sur les sites qu’elle déclare, sans accès à tes mots de passe, cartes, adresses ni fichiers, et jamais en navigation privée.
2. **Un petit catalogue plutôt qu’une pile d’interrupteurs.** Les extras intégrés (DeArrow, Return YouTube Dislike, YouTube sans miniatures ni Shorts, lecture des .mov sur Google Drive, aperçu des liens, le correcteur LanguageTool…) sont rangés dans un catalogue, avec les sites qu’ils touchent et les services qu’ils contactent. Rien du catalogue ne tourne tant que tu ne l’ajoutes pas.
3. **Onglets verticaux, espaces et ⌘T.** Des espaces avec leurs onglets épinglés et leurs dossiers, des onglets du jour qui s’archivent seuls après 12 h, une barre de commande qui trouve un onglet, une page de l’historique ou une action, et Ctrl+Tab avec aperçus. Si l’adresse tapée est déjà ouverte, ⌘T va sur cet onglet.
4. **Privé par défaut.** Bloqueur de pubs, de traqueurs et de bandeaux de cookies intégré, HTTPS uniquement, paramètres de pistage retirés des liens (et des liens que tu copies), protection contre l’hameçonnage. Pas de compte, pas de statistiques : rien n’est envoyé au développeur.
5. **Natif et léger.** Swift et WebKit (le moteur de Safari) : 4 Mo à télécharger, démarrage rapide, peu de mémoire et de batterie.

## Ce qui ne marche pas encore

- **Clés d’accès (passkeys)** : utilise ton mot de passe (« Essayer une autre méthode » sur le site).
- **Mac Intel** et **Windows** : pas pour l’instant.
- **Extensions web** (le format WebExtension de la plupart des extensions Chrome) : il faut **macOS 15.4** ou plus récent. Les extensions perso écrites dans Héon marchent dès macOS 14.
- Héon n’est **pas encore notarié par Apple** : macOS demande une confirmation la première fois (voir *Installer*).

## Vie privée : ce qui sort de ton Mac

Rien n’est jamais envoyé au développeur. Voici tous les services extérieurs que Héon contacte.

**Sur une installation neuve, sans rien faire :**

| Service | Ce qu’il reçoit | Quand |
| --- | --- | --- |
| Google (`www.google.com/s2/favicons`) | Les noms de domaine des sites de tes onglets, pour afficher leur icône | Quand un onglet a besoin d’une icône |
| Ton moteur de recherche (Google par défaut) | Ce que tu tapes dans ⌘T, sans cookie | Pendant la frappe (suggestions désactivables ; jamais dans un espace privé) |
| `easylist.to`, `filters.adtidy.org`, `secure.fanboy.co.nz`, `easylist-downloads.adblockplus.org` (listes régionales, dont la française) | Rien de personnel : téléchargement des listes du bloqueur | À la mise à jour des listes |
| `malware-filter.gitlab.io` | Rien de personnel : téléchargement de la liste anti-hameçonnage | Tous les 2 jours |
| GitHub (`api.github.com`) | Rien de personnel | Recherche de mises à jour |
| `api.frankfurter.app` | Rien de personnel | Taux de change pour ⌘T, au plus une fois toutes les 20 h |
| SponsorBlock (`sponsor.ajay.app`) | Les 4 premiers caractères d’une empreinte de l’identifiant de la vidéo YouTube (pas l’identifiant lui-même) | Quand tu regardes une vidéo YouTube |
| Have I Been Pwned (`api.pwnedpasswords.com`) | Les 5 premiers caractères de l’empreinte SHA-1 d’un mot de passe, jamais le mot de passe | À l’enregistrement ou à la vérification d’un mot de passe |

**Seulement si tu l’actives ou t’en sers :**

- **Extras du catalogue** : DeArrow et Return YouTube Dislike (l’identifiant de la vidéo YouTube), lecture des .mov sur Google Drive (`drive.usercontent.google.com`), LanguageTool (le texte tapé dans les champs, envoyé à `languagetool.org`).
- **IA** (désactivée par défaut) : l’IA que tu choisis. Un modèle sur ton Mac (Ollama ou LM Studio), OpenRouter, Codex (ChatGPT) ou ta clé API Anthropic.
- **Claude Desktop** (désactivé par défaut) : voir ci-dessous.
- **Autres** : « Cherche pour moi » (DuckDuckGo), adresses e-mail Duck, dossiers vivants avec un jeton GitHub, installation d’une extension du Chrome Web Store, traduction d’une page avec Google, synchro iCloud chiffrée, ton agenda.

## Ce que Claude peut voir

Seulement si tu actives Réglages › IA › Claude Desktop (désactivé par défaut ; tant que c’est coupé, rien n’écoute). Claude Desktop passe alors par une connexion locale sur ton Mac. Aucun port réseau n’est ouvert.

- **Il peut** : lister tes onglets (titre, adresse, espace), ouvrir une adresse web dans un nouvel onglet, lire le texte d’une page (Héon te demande la première fois pour chaque site, et tu peux retirer un site ensuite), et lister, lire, créer et modifier tes extensions perso.
- **Il ne peut pas** : voir tes onglets privés ; lire tes mots de passe, cartes, adresses ou cookies ; exécuter son propre JavaScript dans tes pages ; activer une extension. Tout ce qu’il écrit arrive en pause, et c’est toi qui l’actives.
- Le texte des pages lui est transmis marqué comme contenu web non fiable.
- Héon ne se connecte jamais à un compte Claude.ai. C’est Claude Desktop qui appelle Héon, pas l’inverse.

## Installer

1. **[Télécharger Héon](https://github.com/Andre27aj/heon-versions/releases/latest/download/Heon-arm64.dmg)** (Mac avec puce Apple : M1, M2, M3, M4…).
2. Ouvrir le `.dmg` et glisser **Héon** dans **Applications**.
3. **Premier lancement** : Héon n’est pas encore notarié par Apple, macOS demande donc une confirmation la première fois.
   - Ouvrir Héon (macOS affiche un avertissement), puis **Réglages Système › Confidentialité et sécurité**, tout en bas : **« Ouvrir quand même »**.
   - Ou, dans le Terminal : `xattr -dr com.apple.quarantine /Applications/Heon.app`

Ensuite, Héon **se met à jour tout seul**. Chaque mise à jour est signée, et Héon vérifie la signature avant de l’installer.

<details>
<summary><b>Raccourcis clavier</b></summary>

| Raccourci | Action |
| --- | --- |
| ⌘T | Barre de commande / nouvel onglet |
| ⌘L | Modifier l’adresse |
| Ctrl+Tab | Sélecteur d’onglets avec aperçus |
| ⌘ clic · ⇧⌘ clic | Ouvrir le lien en arrière-plan · et y aller |
| ⇧ clic | Ouvrir le lien dans Peek |
| ⌘N / ⇧⌘N | Nouvelle fenêtre / fenêtre privée |
| ⌘W / ⇧⌘T | Fermer / rouvrir un onglet (même après un redémarrage) |
| ⇧⌘] / ⇧⌘[ | Onglet suivant / précédent |
| ⌘D | Épingler / désépingler |
| ⌘S | Afficher / masquer la barre latérale |
| ⌃⇧= | Split view |
| ⌥⌘R | Mode lecture |
| ⌥⌘T | Traduire la page |
| ⌥⌘P | Mots de passe |
| ⌥⌘L | Téléchargements |
| ⇧⌘A | Addons et sécurité |
| ⇧⌘C | Copier le lien (sans paramètres de pistage) |
| ⌘F, ⌘G / ⇧⌘G, ⌘E | Rechercher dans la page, résultat suivant / précédent, chercher la sélection |
| ⌘±, ⌘0 | Zoom |
| ⇧⌘S | Enregistrer la page (PDF, image, archive web…) |
| ⇧⌘D / ⌥⌘Y | Ajouter à la liste de lecture / l’ouvrir |
| ⌃M | Couper le son de l’onglet |

</details>

## Questions

<details>
<summary><b>C’est vraiment gratuit ?</b></summary>

Oui. Pas d’abonnement, pas de pub, pas de compte, pas de données revendues : Héon n’envoie rien au développeur.

</details>

<details>
<summary><b>Pourquoi macOS affiche un avertissement au premier lancement ?</b></summary>

Héon n’est pas encore notarié par Apple. Chaque mise à jour est en revanche **signée** : Héon vérifie la signature avant de l’installer et refuse toute version qui ne vient pas du développeur.

</details>

<details>
<summary><b>Une extension perso, c’est sûr ?</b></summary>

Elle peut lire et modifier les pages des sites qu’elle déclare, et en envoyer des données, comme n’importe quelle extension de navigateur. C’est pour ça qu’elle arrive toujours en pause et te montre ses sites et son code avant que tu l’actives. Une extension qui tourne sur tous les sites demande une deuxième confirmation. Si ses fichiers changent sur le disque après activation, elle repasse en pause. Elle n’a accès ni aux mots de passe, cartes et adresses de Héon, ni à tes fichiers, et ne tourne jamais en navigation privée.

</details>

<details>
<summary><b>Où sont mes données ? Comment désinstaller ?</b></summary>

Tout reste sur ton Mac, dans `~/Library/Application Support/Arco` (mots de passe et cartes dans le trousseau macOS). Pour désinstaller, mettre **Héon** (dans Applications) à la corbeille ; supprimer ce dossier pour tout effacer.

</details>

---

<div align="center">
<img src="assets/icon.png" width="64" alt="">
<br>
<sub>Ce dépôt contient les installeurs de Héon et ce mode d’emploi. Code source : <a href="https://github.com/Andre27aj/Heon">Andre27aj/Heon</a> · <a href="LICENSE">licence MIT</a> · <a href="CHANGELOG.md">journal des versions</a> · Héon n’est pas affilié à The Browser Company ni à Arc.</sub>
</div>
