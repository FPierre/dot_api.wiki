# Dossier d'utilisation de l'application Web

> Ce document est complémentaire de ceux présentant le projet DOT.

## I. Objectif de l'application Web

* Interagir avec la reconnaissance vocale SARAH
* Interagir avec les écrans internes et externes
* Gérer les utilisateurs enregistrés dans l'API
* Gérer les Raspberry Pi enregistrés dans l'API

## II. Partie écran

### A. Ecran interne

* Affiche les informations destinées aux écrans internes dans l'entreprise
* N'est pas destiné à un affichage mobile (optimisé pour les grands écrans seulement)
* N'est pas soumis à des restrictions d'accès

### 1. Fonctionnalités liées à la carte

Zone haut-gauche de l'écran, qui affiche une carte centrée sur la position des locaux de l'entreprise itnovem.

### 2. Fonctionnalités liées aux mémos

Zone haut-droite de l'écran, vide par défaut.

* Les mémos de priorité basse (2 et 3) sont affichés dans cette zone
* Les mémos de priorité haute (1) sont affichés au dessus de tous les autres éléments de la page, sur la droite de l'écran

### 3. Fonctionnalités liées à l'indicateur de salle

Zone bas-gauche de l'écran.

Cette zone est mise à jour quand la salle de travail de l'entreprise est occupée ou libre. Depuis l'application Web, cette action se fait depuis le [menu des paramètres](https://github.com/FPierre/dot_api/wiki/%5BWeb-app%5D-Dossier-d%27utilisation-%28fr%29/_edit#f-fonctionnalit%C3%A9s-li%C3%A9es-aux-param%C3%A8tres).

### 4. Fonctionnalités liées à l'affichage de la météo

Zone bas-droite de l'écran, qui affiche des informations météorologiques du jour courant sur  la ville de Paris.

Cette zone indique les informations suivantes :

* Indication globale du temps (exemple : nuageux, ensoleillé, etc). L'icône associée change en fonction de cette indication
* La température actuelle en degrés Celsius
* La température minimum en degrés Celsius
* La température maximum en degrés Celsius

Ces informations sont mises à jour toutes les 20 minutes, sans rafraîchissement d'écran.

### B. Ecran externe

* Affiche les informations destinées aux écrans externes dans l'entreprise
* N'est pas destiné à un affichage mobile (optimisé pour les grands écrans seulement)
* N'est pas soumis à des restrictions d'accès

Selon le mode d'affichage choisi dans le [menu des paramètres](https://github.com/FPierre/dot_api/wiki/%5BWeb-app%5D-Dossier-d%27utilisation-%28fr%29/_edit#f-fonctionnalit%C3%A9s-li%C3%A9es-aux-param%C3%A8tres), il peut être en mode :

* Normal : affiche des slides de présentation de l'équipe start'it
* Client : affiche des slides de présentation de l'entreprise itnovem.

## III. Partie application

* Propose des fonctionnalités d'interactions avec SARAH et les écrans internes et externes.
* Est [Responsive](https://fr.wikipedia.org/wiki/Site_web_adaptatif), les affichages des différentes parties de l'application peuvent donc différer selon le support d'utilisation.
* Est soumise à des restrictions d'accès. Un utilisateur y accède par le formulaire de connexion ou le formulaire d'enregistrement.

### A. Menu de l'application

![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/menu_large.png)

Le menu est constitué des sections suivantes :

* Informations de l'utilisateur connecté
* Section utilisateurs
* Section Raspberry Pi
* Section reconnaissance vocale SARAH
* Section mémos
* Section commandes vocales disponibles pour les interactions avec SARAH
* Section paramètres de comportements de SARAH et des écrans internes et externes
* Section crédit du projet DOT
* Bouton de déconnexion de l'application Web

> L'application Web échange des informations avec l'API, tout comme l'application Android. Les modifications des données sur l'une des application a donc des répercussions sur l'autre.

### B. Fonctionnalités liées aux utilisateurs

Accès : bouton **Utilisateur** du menu

* Deux statuts d'utilisateurs :
    1. approuvé
    2. administrateur
* Un nouvel utilisateur doit être approuvé par un administrateur pour accéder à l'application
* Un utilisateur administrateur est approuvé

Champs des formulaires de création et de modification :

| Nom            | Remarque                                   |
| -------------- | ------------------------------------------ |
| Prénom         | obligatoire                                |
| Nom            | obligatoire                                |
| Email          | obligatoire                                |
| Mot de passe   | obligatoire                                |
| Approuvé       | accessible par un administrateur seulement |
| Administrateur | accessible par un administrateur seulement |

#### Affichage

Liste des utilisateurs enregistrés dans l'API.

Droits : utilisateur approuvé et administrateur

Données affichées :

* Nom
* Prénom
* Si l'utilisateur est approuvé
* Si l'utilisateur est administrateur de l'application
* Date de création de l'utilisateur

#### Création

Droits : utilisateur administrateur

* Par un utilisateur administrateur : ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/add_btn_small.png) sur la vue des utilisateurs
* Par le formulaire d'enregistrement de l'application :  `users/sign_up`

Une fois la création effectuée, le nouvel utilisateur doit se faire approuver par un adminstrateur de l'application. Si ce nouvel utilisateur tente de se connecter sans être approuvé, il sera redirigé vers la partie *écran* interne de l'application.

#### Mise à jour

Accès : touché court sur un utilisateur (administrateur seulement) ou touché court sur la zone utilisateur du menu
Droits : utilisateur approuvé et administrateur

![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/current_user_edit_large.png)

* Un utilisateur approuvé ne peut que modifier ses propres informations
* Un utilisateur administrateur peut modifier les informations de tous les autres utilisateurs

#### Suppression

Accès : touché long sur un utilisateur ou bouton "supprimer" sur la vue de modification d'un utilisateur
Droits : utilisateur administrateur

### C. Fonctionnalités liées aux Raspberry Pi

Accès : bouton **Raspberry** du menu

Champs des formulaires de création et de modification :

| Nom                       | Remarque    |
| ------------------------- | ----------- |
| Nom                       | obligatoire |
| Nom de domaine de son API | obligatoire |
| Adresse IP de son API     |             |
| Port de son API           |             |
| Adresse MAC               | obligatoire |
| Raspberry Maitre          |             |

#### Affichage

Droits : utilisateur approuvé et administrateur

Données affichées :

* Nom
* Adresse IP de son API
* Adresse MAC
* Nom de domaine de son API
* Port de son API
* Si le Raspberry est "Maitre", c'est à dire qu'il dirige l'allumage des LEDs des portes via les Arduinos

#### Création

Accès : ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/add_btn_small.png) sur la vue des Raspberry Pi
Droits : utilisateur administrateur

#### Mise à jour

Accès : touché court sur un Raspberry
Droits : utilisateur approuvé et administrateur

#### Suppression

Accès : touché long sur un Raspberry ou bouton "supprimer" sur la vue de modification d'un Raspberry
Droits : utilisateur administrateur

### D. Fonctionnalités liées au serveur de reconnaissance vocale SARAH

Le serveur d'hébergement de la reconnaissance vocale SARAH est unique dans l'application. Il n'a pas vocation à être présent plusieurs fois dans l'architecture actuelle du projet. Il ne peut donc être crée ou supprimé depuis l'application Web.

Accès : bouton **SARAH** du menu

Champs du formulaire de modification :

| Nom                       | Remarque    |
| ------------------------- | ----------- |
| Nom de domaine de son API | obligatoire |
| Adresse IP de son API     |             |
| Adresse MAC               | obligatoire |
| Port de son API           | obligatoire |

#### Affichage

Droits : utilisateur approuvé et administrateur

Données affichées :

* Adresse IP de son API
* Adresse MAC
* Nom de domaine de son API
* Port de son API

#### Mise à jour

Accès : touché court sur le serveur
Droits : utilisateur approuvé et administrateur

### E. Fonctionnalités liées aux mémos

* Proviennent du daemon Twitter ou des utilisateurs connectés à l'application Web ou l'application Android
* Affichés sur l'écran interne uniquement
* Restent affichés pendant ? minutes
* Si une date d'affichage est renseignée à la création, s'affiche à cette date. S'affiche immédiatement sinon

Accès : Bouton **Mémos** du menu

#### Affichage

Droits : utilisateur approuvé et administrateur

Données affichées :

* Titre si présent
* Nom et prénom de l'utilisateur qui l'a crée
* Date d'affichage

#### Création

Accès : ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/add_btn_small.png) sur la vue des mémos
Droits : utilisateur approuvé et administrateur

#### Suppression

Accès : bouton "Effacer tout" sur la vue d'affichage des mémos
Droits : utilisateur approuvé et administrateur

Efface tous les mémos, quelque soit leurs priorités, de l'écran interne

### F. Fonctionnalités liées aux paramètres

Droits : utilisateur approuvé et administrateur

| Action          | Description                                        | Capture d'écran                |
| --------------- |----------------------------------------------------| -----------------------------  |
| Activer SARAH | active ou désactive la reconnaissance vocale SARAH | ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/settings_sarah_large.png) |
| Activer Twitter | active ou désactive l'affichage des mémos de Twitter sur la partie écran de l'application | ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/settings_twitter_large.png)
| Activer mémos | active ou désactive l'affichage des mémos sur la partie écran dans l'application | ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/settings_memos_large.png)
| Salle de travail occupée | active ou désactive le mode | ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/settings_salle_large.png)
| Activer mode client | active ou désactive le mode client pour les écrans externes | ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/settings_screen_mode_large.png)
