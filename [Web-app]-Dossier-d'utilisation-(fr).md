





A TRIER




## Features

### Reminders

* Displayed to the internal screen only
* Trigger by a date and time
* Stay to the screen during X minutes
* All users can create Reminders
* Created by Android application only

### Memos

* Displayed to the internal screen only
* Stay to the screen during X minutes
* All users can create Memos
* Created by Android application only

## Concepts

### Users

* Two status: Basic and Administrator
* Created by Android application or Web application by anyone
* Granted by Administrator by Web application
* Gives access to Android application










# Dossier d'utilisation de l'application Web

## I. But de l'application

Interagir avec SARAH et les écrans internes et externes par le biais d'une API.

## II. Principes de l'application

Elle comporte deux parties principales :

1. La partie *écran* : affiche les informations destinées aux écrans internes et externes.
2. La partie *application* : fonctionnalités d'interactions avec SARAH et les écrans internes et externes.

## III. Informations générales

L'application Web est [Responsive](https://fr.wikipedia.org/wiki/Site_web_adaptatif), les affichages des différentes parties de l'application peuvent donc différer selon le support d'utilisation.

Par ailleurs, la partie *écran* de l'application n'est pas destinée à un affichage mobile (optimisée pour les grands écrans seulement).

### Droits et accès

La partie *écran* n'est pas soumise à des restrictions d'accès.

La partie *application* est soumise à des restrictions d'accès. Un utilisateur y accède par le formulaire de connexion ou le fromulaire d'enrenregistrement.

### Menu de l'application

![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/menu_large.png)

Le menu est constitué des parties suivantes :

* Informations de l'utilisateur connecté
* Section utilisateurs
* Section Raspberry Pi
* Section reconnaissance vocale SARAH
* Section mémos
* Section commandes vocales disponibles pour les interactions avec SARAH
* Section options de comportements de SARAH et des écrans internes et externes
* Section crédit du projet DOT
* Bouton de déconnexion de l'application Web

## IV. Fonctionnalités

### A. Liées aux utilisateurs

Accès : bouton **Utilisateur** du menu

Liste des utilisateurs enregistrés dans l'API.

#### Affichage

Données affichées :

* Nom
* Prénom
* Si l'utilisateur est approuvé
* Si l'utilisateur est administrateur de l'application
* Date de création de l'utilisateur

#### Création

Par un utilisateur connecté :

Accès : ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/add_btn_small.png) sur la vue des utilisateurs

Par le formulaire d'enregistrement de l'application :

Accès : `users/sign_up`

Une fois la création effectuée, le nouvel utilisateur doit se faire approuver par un adminstrateur de l'application. Si ce nouvel utilisateur tente de se connecter sans être approuvé, il sera redirigé vers la partie *écran* de l'application.

Champs du formulaire de la création

| Nom            | Remarque    |
| -------------- | ----------- |
| Prénom         | obligatoire |
| Nom            | obligatoire |
| Email          | obligatoire |
| Mot de passe   | obligatoire |
| Approuvé       | |
| Administrateur | |

#### Mise à jour

Accès : touché court sur un utilisateur

#### Suppression

Accèss : touché long sur un utilisateur ou bouton "supprimer" sur la vue de modification d'un utilisateur

### B. Liées aux Raspberry Pi

Accès : bouton **Raspberry** du menu

#### Affichage

Données affichées :

* Nom
* Adresse IP
* Adresse MAC
* Port de son API
* Si le Raspberry est "Maitre", c'est à dire qu'il dirige l'allumage des LEDs des portes via les Arduinos

#### Création

Accès : ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/add_btn_small.png) sur la vue des Raspberry Pi

#### Mise à jour

Accès : touché court sur un Raspberry

#### Suppression

Accèss : touché long sur un Raspberry ou bouton "supprimer" sur la vue de modification d'un Raspberry

### C. Liées au serveur de reconnaissance vocale SARAH

Le serveur d'hébergement de la reconnaissance vocale SARAH est unique dans l'application. Il n'a pas vocation à être présent plusieurs fois dans l'architecture actuelle du projet. Il ne peut donc être crée ou supprimé depuis l'application Web.

Accès : bouton **?** du menu

#### Affichage

Données affichées :

* Adresse IP
* Adresse MAC
* Port de son API

#### Mise à jour

Accès : touché court sur le serveur

### D. Liées aux mémos

Accès : Bouton **Mémos** du menu

#### Affichage

Données affichées :

* Titre si présent
* Nom et prénom de l'utilisateur qui l'a crée
* Date approximtive de l'affichage

#### Création

Accès : ![](https://github.com/FPierre/dot_api/blob/master/public/documentation/images/add_btn_small.png) sur la vue des mémos

#### Suppression

### D. Liées aux options