# BankCleaner

**Un outil Windows gratuit qui dresse la liste des programmes inutiles restés sur votre PC — logiciels de sécurité installés par les sites bancaires coréens, modules d'impression de documents et bloatwares Windows préinstallés — et permet de les désinstaller depuis un seul endroit.**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<picture><img src="assets/languages/fr-active.svg" width="66" height="20" alt="Français"></picture>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<a href="README.pt-BR.md"><img src="assets/languages/pt-BR.svg" width="66" height="20" alt="Português (Brasil)"></a>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

> Ce document est une traduction. En cas de différence, la [version coréenne](README.ko.md) fait foi.

![Platform](https://img.shields.io/badge/platform-Windows%207%20%2F%208%20%2F%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/bankcleaner?lang=fr)

![BankCleaner affichant dans une même liste les programmes de sécurité bancaire coréens, les modules d'impression et de transfert de fichiers et les applications Windows, en mode clair et en mode sombre](images/main-fr.webp)

## Présentation

Si vous avez déjà utilisé un site bancaire coréen, vous connaissez la routine : pour un seul virement, il faut d'abord un programme de protection du clavier, un pare-feu et un programme de certificat, un installateur après l'autre. Le virement prend trois minutes. Les programmes, eux, restent sur votre PC, et beaucoup continuent de tourner les jours où vous n'allez pas du tout à la banque.

BankCleaner parcourt vos programmes installés et **repère les logiciels de sécurité que les banques et les sites publics coréens vous ont fait installer**. Inutile de descendre la longue liste du Panneau de configuration en cherchant un nom inconnu après l'autre. Sélectionnez un programme, cliquez sur **Désinstaller**, et son propre programme de désinstallation s'ouvre aussitôt.

Malgré son nom, il ne s'arrête pas aux banques. Les **modules d'impression et de protection contre la falsification** installés quand vous avez imprimé une attestation, et les **programmes de transfert de fichiers** installés quand vous avez envoyé un gros fichier, apparaissent aussi. Tout comme les applications livrées avec Windows, souvent appelées bloatwares : Copilot, Météo, Actualités, jeux de cartes et autres. BankCleaner en reconnaît **plus de 40** et affiche dans la même liste celles qui se trouvent sur votre PC.

C'est un fichier unique, sans rien à installer : vous le sortez quand vous en avez besoin et vous le fermez quand vous avez fini.

## Fonctionnalités

- **Les programmes de sécurité bancaire au même endroit** — trouve les programmes de protection du clavier, pare-feu, programmes de certificat et gestionnaires de sécurité que les banques, les sociétés de cartes et les sites publics coréens vous ont fait installer.
- **Au-delà de la banque** — trouve aussi les programmes laissés par d'autres sites, par exemple pour imprimer des attestations, protéger des documents contre la falsification ou transférer de gros fichiers.
- **Supprimer les applications intégrées à Windows** — désinstalle les applications préinstallées comme Copilot, Cortana, Météo, Actualités, Cartes, Hub de commentaires, Xbox Game Bar et les jeux de cartes.
- **Un seul bouton pour désinstaller** — ouvre directement le programme de désinstallation du programme sélectionné, comme « Désinstaller un programme » dans le Panneau de configuration.
- **Double-clic pour désinstaller** — double-cliquer sur un programme de la liste revient à cliquer sur **Désinstaller**.
- **Demande avant de supprimer** — les applications Windows ne sont supprimées qu'après votre confirmation, et une courte note s'affiche pour celles qui méritent une précision.
- **Les plus récents d'abord** — le programme qu'un site bancaire vient d'installer est tout en haut.
- **Une liste qui se tient à jour** — quand un programme est supprimé ou vient d'être installé, la liste suit.
- **Affiche l'éditeur** — quand un nom ne vous dit rien, la société indiquée à côté vous aide à décider.
- **Aucune installation** — décompressez et lancez un seul fichier.
- **Mode sombre** — les couleurs suivent le mode d'application (clair ou sombre) défini dans Windows.
- **9 langues** — coréen, anglais, japonais, chinois, russe, italien, français, espagnol et arabe.

## Téléchargement / installation

| Type | Lien |
|---|---|
| Version portable (ZIP) | [Télécharger](https://down.kilho.net/bankcleaner?lang=fr) |

Décompressez le fichier et lancez `BankCleaner.exe`. Quand vous avez terminé, supprimez simplement le fichier. Pas besoin d'installer encore un programme pour se débarrasser des programmes.

## Utilisation

### Premiers pas

**1. Lancer BankCleaner**

Double-cliquez sur `BankCleaner.exe` et choisissez **Oui** quand Windows demande les droits d'administrateur. Les programmes de sécurité bancaire, les modules d'impression et de transfert et les applications Windows de ce PC apparaissent dans la liste. Si un site bancaire est ouvert, mieux vaut le fermer d'abord.

**2. Choisir un programme à supprimer**

![Sélection d'un programme de protection du clavier dans la liste de BankCleaner et clic sur le bouton Désinstaller en bas à droite](images/pick-fr.webp)

Cliquez sur le programme à supprimer (1 sur l'image), puis sur **Désinstaller** en bas à droite (2). Un double-clic sur le nom fonctionne aussi.

**3. Suivre le programme de désinstallation**

![Choix de Oui dans la fenêtre de désinstallation du programme de sécurité ouverte par BankCleaner](images/remove-fr.webp)

La fenêtre de désinstallation de ce programme s'ouvre (1). Cliquez sur **Oui** ou **Désinstaller** pour le supprimer (2). L'aspect et le texte de la fenêtre varient d'un programme à l'autre.

**4. Vérifier qu'il a disparu de la liste**

![BankCleaner après la désinstallation, le programme de protection du clavier ne figure plus dans la liste](images/done-fr.webp)

Une fois la désinstallation terminée, le programme disparaît tout seul de la liste (1). Passez ensuite au suivant.

### Éléments de l'écran

![Fenêtre de BankCleaner avec des numéros : Accueil, logo, Programme, Source, liste, ligne sélectionnée, Applications Windows, Désinstaller](images/screen-fr.webp)

| N° | Nom | Description |
|---|---|---|
| 1 | **Accueil** | Le nom de l'écran actuel. BankCleaner tient tout entier dans cet écran |
| 2 | Logo KILHO.net | Cliquez dessus pour ouvrir la page de BankCleaner |
| 3 | **Programme** | L'icône et le nom du programme. Faites glisser le bord droit pour changer la largeur |
| 4 | **Source** | La société qui a créé le programme. **Inconnu** si aucune n'est indiquée |
| 5 | Liste | Les programmes installés par des sites web et les applications Windows. Les derniers installés sont en haut |
| 6 | Ligne sélectionnée | La ligne bleue est le programme sélectionné. Double-cliquez dessus pour lancer la désinstallation |
| 7 | **Applications Windows** | Si la case est cochée, les applications livrées avec Windows figurent aussi dans la liste. Cochée au départ |
| 8 | **Désinstaller** | Supprime le programme sélectionné. Disponible dès que vous sélectionnez une ligne |

| Touche | Action |
|---|---|
| `↑` · `↓` | Sélectionner le programme au-dessus ou en dessous |
| `F5` | Recharger la liste |

### Ce que vous pouvez supprimer

BankCleaner trouve cinq types de programmes. Seuls ceux qui se trouvent actuellement sur votre PC apparaissent dans la liste.

| Type | Exemples | Quand ils s'installent |
|---|---|---|
| Sécurité bancaire et certificats | `TouchEn nxKey` · `AnySign4PC` · `Veraport` · `MagicLine4NX` · `INISAFE` · `Delfino` · `nProtect Online Security` · `AhnLab Safe Transaction` | Quand vous utilisez en Corée la banque en ligne, le site d'une société de cartes ou un site public comme le site des impôts Hometax |
| Impression de documents et protection contre la falsification | `MarkAny` · `Rexpert30 Print Service` · `ezPDFPrint` · `Printmade3` | Quand vous imprimez depuis un site coréen un certificat de résidence, un relevé de notes, une attestation d'emploi ou un reçu |
| Transfert de fichiers | `INNORIX Agent` | Quand vous envoyez ou téléchargez de gros fichiers sur un site |
| Applications intégrées à Windows | Copilot · Cortana · Météo · Actualités · Cartes · Hub de commentaires · Mobile connecté · Paint 3D · Visionneuse 3D · Pense-bêtes · OneNote | À l'installation de Windows ou à l'achat d'un nouveau PC |
| Jeux, musique et vidéo | Solitaire · Candy Crush Saga · Xbox Game Bar · Spotify · Netflix · Clipchamp | Préinstallées sur un nouveau PC, ou téléchargées depuis le Microsoft Store |

Pour les trois premiers types, la fenêtre de désinstallation du programme lui-même s'ouvre. Les deux derniers sont supprimés dès que vous cliquez sur **Oui** dans la fenêtre de confirmation. Figurer dans la liste ne veut pas dire qu'il faut tout supprimer. Gardez ce que vous utilisez, par exemple une application qui contient vos notes.

### Que faire quand…

**Un seul virement vous a laissé cinq programmes**
Terminez vos opérations bancaires, puis ouvrez BankCleaner. Les programmes que vous venez d'installer sont regroupés en haut : descendez la liste un par un. Trois minutes pour le virement, trois minutes pour le ménage.

**Vous avez ouvert le Panneau de configuration sans savoir ce qui vient de la banque**
`TouchEn`, `IPinside`, `Veraport`, `MagicLine`. À en juger par les noms, ce pourraient être des jeux ou des pilotes. BankCleaner reconnaît ce genre de noms et les rassemble pour vous : il reste bien moins à deviner.

**Le site vous demande d'installer ce que vous avez déjà installé**
Si la page d'installation revient sans cesse, supprimez ce programme dans BankCleaner et téléchargez-le à nouveau depuis le site bancaire. Si une ancienne et une nouvelle version s'étaient emmêlées, voilà qui règle la question.

**Vous voyez « Déjà installé. Veuillez le désinstaller, puis le réinstaller »**
Cherchez le nom indiqué par le message dans la liste de BankCleaner et double-cliquez dessus. Une fois le programme supprimé, relancez l'installateur.

**Vous voulez supprimer un programme de protection du clavier**
Quand des lettres apparaissent en double ou que le clavier se comporte bizarrement, les programmes de protection du clavier sont les premiers à examiner. Cherchez un nom contenant « key », comme `nxKey`, `Keytec` ou `Secure KeyStroke`, supprimez-le et voyez ce que cela donne.

**La saison des impôts est terminée**
Il n'y a aucune raison qu'un site utilisé une fois par an laisse tourner ses programmes toute l'année. Une fois vos papiers déposés, faites le ménage avec BankCleaner. Si vous en avez besoin l'année prochaine, vous les installerez à ce moment-là.

**Vous avez imprimé un document officiel chez vous pour éviter de vous déplacer**
Une seule page d'un site public coréen amène avec elle des programmes de sécurité et un programme de protection contre la falsification. Vérifiez l'impression, puis supprimez-les dans BankCleaner.

**Vous avez imprimé un relevé de notes ou une attestation et le module est resté**
`MarkAny`, `Rexpert30 Print Service` et `Printmade3` sont des noms qui s'installent quand on imprime des attestations. Votre candidature est partie ? Le module d'impression peut prendre sa retraite lui aussi.

**Vous avez envoyé un gros fichier et le programme de transfert est resté**
Rendre un devoir ou participer à un concours oblige souvent à installer un programme de transfert de fichiers comme `INNORIX Agent`. Une fois l'envoi confirmé, sélectionnez-le dans la liste et supprimez-le.

**Vous vous occupez du PC de vos parents**
« L'ordinateur est devenu lent. » Vous l'allumez et découvrez les programmes de sécurité de trois banques qui tournent côte à côte. Apportez `BankCleaner.exe` sur une clé USB et faites le ménage sans rien installer. On vous gardera peut-être même à dîner.

**Des icônes inconnues apparaissent à chaque démarrage du PC**
Si des boucliers et des cadenas inconnus s'accumulent dans la zone de notification, ce sont souvent des programmes de sécurité bancaire. Regardez s'ils figurent dans la liste de BankCleaner et supprimez ceux que vous n'utilisez pas.

**Vous avez fait une opération bancaire urgente sur un PC partagé**
Déconnectez-vous, supprimez les programmes de sécurité qui viennent d'être installés, et partez ensuite. La personne suivante sera contente aussi.

**Vous avez changé de banque**
Les programmes dont seule votre ancienne banque se servait sont au chômage. Supprimez-les depuis la liste et ne gardez que ce que demande la nouvelle.

**Les programmes bancaires se sont accumulés sur un PC de bureau**
Quand les clients ont des banques différentes et que vous vous connectez à plusieurs d'entre elles, les programmes similaires s'empilent. Faites du lendemain de la clôture mensuelle votre jour de ménage.

**Avant de donner ou de vendre un PC**
Même sans le réinitialiser complètement, supprimez d'abord les programmes de sécurité bancaire. Son prochain propriétaire a peut-être une autre banque.

**Vous voulez désinstaller les applications intégrées à Windows**

![Sélection de Xbox Game Bar dans BankCleaner et clic sur Oui dans la fenêtre de confirmation](images/winapp-fr.webp)

Sélectionnez une application dans la liste (1) et cliquez sur **Désinstaller** pour ouvrir la fenêtre de confirmation. Vérifiez le nom (2) et cliquez sur **Oui** (3) : elle est supprimée aussitôt. Pour les applications qui méritent une précision, une note en anglais s'affiche après un point d'exclamation.

**Votre nouveau portable est déjà rempli d'applications**
Il a un jour et contient déjà des jeux de cartes et des actualités. Ouvrez BankCleaner et supprimez une par une les applications que vous n'utiliserez pas. Et vous n'avez même pas encore ouvert de site bancaire.

**Il y a un Candy Crush que vous n'avez jamais installé**
Si un jeu que vous n'avez pas installé se trouve dans le menu Démarrer, il est arrivé avec le PC. Sélectionnez Candy Crush ou Solitaire dans la liste et supprimez-le. Si vous en êtes déjà au niveau 100, vous avez le droit de le laisser tranquille.

**Vous voulez supprimer Copilot**
L'application Copilot de Windows 10 et Windows 11 figure aussi dans la liste. Sélectionnez-la, cliquez sur **Désinstaller**, puis sur **Oui** dans la fenêtre de confirmation.

**Vous n'avez jamais ouvert Paint 3D ni Visionneuse 3D**
Si vous ne dessinez pas en 3D, Paint 3D, Visionneuse 3D et Portail de réalité mixte ne font que prendre de la place. Supprimez-les un par un et le menu Démarrer raccourcit lui aussi.

**Vous n'utilisez Spotify et Netflix que dans le navigateur**
Si vous ne vous servez pas des applications, supprimez Spotify et Netflix et continuez à regarder et à écouter dans le navigateur comme avant.

**Vous voulez seulement supprimer Cortana ou Xbox Game Bar**
Pas besoin de chercher une commande et de la coller. Double-cliquez sur le nom dans la liste et cliquez sur **Oui**.

**Vous voulez récupérer une application Windows supprimée**
Cherchez son nom dans le Microsoft Store et réinstallez-la. Il arrive qu'on supprime l'application météo et qu'on y revienne à la saison des pluies.

**Vous partagez un PC en famille et voulez supprimer seulement vos applications**
Les applications Windows ne sont supprimées que pour l'utilisateur connecté. Celles des membres de la famille qui utilisent d'autres comptes restent telles quelles.

**Vous voulez voir la liste sans les applications Windows**

![La liste avec la case Applications Windows cochée, et la liste avec la case décochée où ne restent que les programmes installés par des sites web](images/toggle-fr.webp)

Quand la case **Applications Windows** est cochée en bas à gauche, les deux sortes figurent ensemble dans la liste (1). Décochez-la (2) et il ne reste que les programmes de sécurité bancaire et les modules d'impression et de transfert.

**Les noms des programmes sont coupés**

![Déplacement de la limite entre Programme et Source dans BankCleaner pour afficher les noms en entier](images/widen-fr.webp)

Faites glisser la limite entre **Programme** et **Source** (1) vers la droite (2) pour voir les noms longs en entier. Vous pouvez aussi tirer un coin de la fenêtre pour l'agrandir.

**Deux programmes ont des noms similaires**
Il arrive qu'une ancienne et une nouvelle version soient présentes toutes les deux, comme `Delfino` et `Delfino G3`. Supprimez les deux, puis réinstallez le programme une seule fois depuis le site bancaire pour repartir sur de bonnes bases.

**Vous vous demandez ce qui vient d'être installé**
Laissez BankCleaner ouvert pendant que vous suivez l'installation sur un site bancaire. Les programmes de sécurité apparaissent dans la liste au fur et à mesure : vous voyez ainsi quel site a mis quoi sur votre PC.

**Vous voulez parcourir beaucoup de programmes sans la souris**
Passez d'une ligne à l'autre avec `↑` et `↓` et regardez les noms et les sociétés.

**Il n'y a rien à supprimer**

![BankCleaner affichant Aucun programme à désinstaller](images/empty-fr.webp)

Si vous voyez **Aucun programme à désinstaller**, ce PC est déjà propre. Du moins jusqu'à votre prochain passage à la banque.

**Vous avez utilisé un site coréen quelque temps, depuis l'étranger ou lors d'un séjour en Corée**
Les programmes restés après une seule visite sur le site d'une banque ou d'une administration coréenne se nettoient de la même façon. L'écran de BankCleaner suit la langue de Windows.

### Questions fréquentes

#### Puis-je désinstaller les programmes de sécurité des banques coréennes ?

Oui. Si un site bancaire vous indique la prochaine fois qu'il en faut un, réinstallez-le à ce moment-là. Mieux vaut fermer le site bancaire avant de les supprimer.

#### Comment désinstaller les programmes de sécurité de la banque en ligne ?

Lancez BankCleaner, sélectionnez le programme dans la liste et cliquez sur **Désinstaller**. La fenêtre de désinstallation de ce programme s'ouvre ; suivez ses instructions.

#### Puis-je supprimer Veraport ou TouchEn nxKey ?

Oui. Veraport est un gestionnaire qui aide les sites bancaires coréens à installer des programmes de sécurité, et TouchEn nxKey est un programme de protection du clavier. Supprimez-les quand vous avez terminé vos opérations bancaires, et réinstallez-les quand un site les demande.

#### Que sont nProtect Online Security et AhnLab Safe Transaction ?

Ce sont des programmes de sécurité installés pour protéger votre PC pendant que vous utilisez un site bancaire coréen. Les deux peuvent être supprimés depuis la liste de BankCleaner.

#### Puis-je désinstaller MarkAny ?

Oui. MarkAny s'installe quand vous imprimez des attestations, pour empêcher la falsification des documents. Une fois l'impression terminée, supprimez-le dans BankCleaner, et réinstallez-le la prochaine fois qu'un site le demande.

#### Qu'est-ce qu'INNORIX Agent ?

C'est un programme de transfert de fichiers qui sert à envoyer et à télécharger de gros fichiers sur des sites web. Une fois le transfert terminé, vous pouvez le sélectionner dans la liste de BankCleaner et le supprimer.

#### Mon certificat numérique sera-t-il supprimé aussi ?

BankCleaner lance uniquement le programme de désinstallation du programme que vous avez sélectionné. Il ne recherche ni ne supprime les fichiers de certificat. C'est une bonne habitude de garder une copie des certificats importants, par exemple sur une clé USB.

#### Puis-je m'en servir pour supprimer les applications préinstallées de Windows 11 ?

Oui. Laissez la case **Applications Windows** cochée en bas à gauche, et les applications livrées avec Windows apparaissent dans la liste. Cela fonctionne de la même façon sous Windows 10.

#### Puis-je désinstaller Copilot de Windows ?

Oui. Si vous ne l'utilisez pas, sélectionnez Copilot dans la liste et supprimez-le. Si vous en avez de nouveau besoin, installez-le depuis le Microsoft Store.

#### Peut-il supprimer les bloatwares de Windows ?

Oui. On appelle bloatwares les programmes préinstallés que vous n'utilisez pas. BankCleaner reconnaît plus de 40 applications de ce genre et n'affiche que celles de votre PC. C'est vous qui décidez lesquelles supprimer.

#### Puis-je désinstaller Xbox Game Bar ?

Oui, si vous n'enregistrez pas vos parties et n'utilisez pas `Win+G`. Si vous en avez de nouveau besoin, installez-la depuis le Microsoft Store.

#### Est-ce gratuit ?

Oui. Vous pouvez l'utiliser gratuitement à la maison, au travail, à l'école et dans les administrations.

## Configuration

Il n'y a rien à régler. La langue d'affichage et les couleurs claires ou sombres suivent vos paramètres Windows.

## Configuration requise

- Windows 7 · 8 · 8.1 · 10 · 11 (64 bits)
- Droits d'administrateur — Windows demande une confirmation au lancement.
- Aucun composant supplémentaire à installer.

## Mises à jour

BankCleaner ne se met **pas** à jour tout seul. Au lancement, il affiche un avis s'il existe une nouvelle version ; cliquer sur **[Oui]** ouvre la page de téléchargement et ferme le programme. Les nouvelles versions sont publiées manuellement après des tests internes et annoncées sur le [blog Kilhonet](https://kilho.net/archives/update/3912). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

## Licence

BankCleaner est un **gratuiciel** (freeware). Utilisez-le gratuitement partout — au bureau, à la maison, dans les administrations ou à l'école — et redistribuez-le librement.

La liste des applications Windows s'appuie sur [FluentCleaner](https://github.com/builtbybel/FluentCleaner) (MIT).

Les noms de programmes et de sociétés sont des marques de leurs propriétaires respectifs.

## Liens

- Site web : <https://kilho.net/archives/update/3912>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
