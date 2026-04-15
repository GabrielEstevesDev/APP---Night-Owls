# Night Owls — Plateforme de monitoring sonore pour boîtes de nuit

> Projet de 1ère année d'école d'ingénieur — APP Système Numérique (2023-2024)  
> Groupe G2-B · ESTEVES Gabriel · DELIGNIERES Axel · MANSOUR Ines · DELANGLE Valentin · BERI François · MOUSTAHSINE Douaa

---

## Contexte du projet

Les établissements de divertissement nocturne sont soumis à une réglementation stricte limitant le niveau sonore à **102 dB** afin de protéger l'audition des clients et du personnel. La société fictive **Night Owls** a été mandatée pour concevoir un dispositif complet répondant à ces exigences : un capteur embarqué sur microcontrôleur qui mesure le son en temps réel, couplé à une **application web** permettant aux exploitants et à leurs clients de visualiser les données collectées.

Le projet s'est déroulé sur deux semestres :
- **Semestre 1 — Électronique & Signal** : conception du système de capture sonore, amplification, filtrage, traitement du signal, intégration sur carte TIVA.
- **Semestre 2 — Informatique** : développement de l'application web (SQL, back-end PHP, front-end).

Ce dépôt contient exclusivement la **partie web** du projet.

---

## Présentation de l'application

L'application Night Owls est un site multi-pages permettant de :

- Consulter les **établissements** partenaires (boîtes de nuit) et leurs événements.
- Visualiser en détail les **statistiques sonores** d'un événement : intensité en dB, fréquence dominante et morceau joué, relevés toutes les 5 minutes.
- S'inscrire, se connecter et participer à un **forum communautaire**.
- Administrer l'ensemble des données via un **back-office** réservé aux administrateurs.

---

## Stack technique

| Couche | Technologie |
|---|---|
| Back-end | PHP 7.4 (architecture MVC maison) |
| Base de données | MariaDB 10.4 / MySQL via PDO |
| Front-end | HTML5 · CSS3 · JavaScript |
| Graphiques | Chart.js |
| Serveur local | Apache (XAMPP / WAMP) |

---

## Architecture du projet

Le projet suit le patron **MVC** (Modèle-Vue-Contrôleur) avec un point d'entrée unique.

```
APP---Night-Owls/
├── index.php          # Front controller — routage via ?controle=&action=
├── app.sql            # Schéma complet de la base de données + données de démo
├── controle/          # Contrôleurs (logique métier, appels modèle → vue)
│   ├── accueil.php
│   ├── connexion.php
│   ├── inscription.php
│   ├── deconnexion.php
│   ├── etablissement.php
│   ├── evenement.php
│   ├── statistiquesJS.php
│   ├── forum.php
│   ├── backoffice.php
│   ├── CGU.php
│   ├── faq.php
│   ├── mentionlegales.php
│   ├── entreprise.php
│   └── function.php   # Fonctions utilitaires partagées
├── modele/            # Accès aux données (requêtes PDO)
│   ├── connectSQL.php
│   ├── utilisateurBD.php
│   ├── etablissementBD.php
│   ├── evenementBD.php
│   ├── statistiquesBD.php
│   ├── forumBD.php
│   └── backoffice.php
└── vue/               # Templates PHP (rendu HTML)
    ├── navbar/
    ├── footer/
    ├── accueil/
    ├── etablissement/
    ├── evenement/
    ├── statistiquesJS/
    ├── forum/
    ├── backoffice/
    ├── CGU/
    ├── faq/
    ├── mentionlegales/
    └── img/
```

### Routage

Le routage repose sur deux paramètres GET transmis à `index.php` :

```
index.php?controle=statistiquesJS&action=statistiques
```

`index.php` inclut dynamiquement le fichier contrôleur correspondant et appelle la fonction d'action, ce qui permet d'ajouter de nouvelles pages sans modifier le point d'entrée.

---

## Base de données

Le schéma `app.sql` contient les tables suivantes :

```
utilisateur      — comptes utilisateurs (email, mot de passe hashé bcrypt, rôle admin/superadmin)
etablissement    — boîtes de nuit partenaires (nom, adresse, capacité)
evenement        — soirées organisées dans un établissement (nom, date, capacité)
capteur          — association capteur ↔ événement
capteur_data     — relevés toutes les 5 min (fréquence Hz, intensité dB, morceau joué, horodatage)
sujet            — sujets du forum
message          — messages postés dans un sujet
participer       — relation utilisateur ↔ événement
faq / question   — questions fréquentes
```

### Exemples de données de démo

Trois événements sont pré-chargés (soirée du 8 au 9 janvier 2024, 23h → 5h) dans des établissements parisiens réels :
- **Le Duplex** — 2 bis Avenue Foch, 75016 Paris
- **Batofar** — 11 Quai François Mauriac, 75013 Paris

Chaque capteur enregistre un relevé toutes les 5 minutes avec la fréquence dominante, l'intensité sonore (entre 60 et 110 dB) et le titre du morceau en cours.

---

## Fonctionnalités

### Espace public
- **Accueil** : présentation de la plateforme Night Owls.
- **Établissements** : liste des boîtes de nuit partenaires avec leur adresse et capacité.
- **Événements** : liste des soirées par établissement.
- **Statistiques sonores** : graphiques interactifs (Chart.js) sur une soirée — évolution de l'intensité dB et de la fréquence dans le temps, identification du morceau joué à chaque instant.
- **FAQ** & **Mentions légales** & **CGU**.

### Espace membre
- **Inscription / Connexion / Déconnexion** avec sessions PHP et mots de passe hashés (bcrypt).
- **Forum** : création de sujets et publication de messages.
- **Thème clair/sombre** (theme-switcher.js).

### Back-office (administrateurs)
Interface CRUD complète accessible aux comptes `estAdmin = 1` ou `estSuperAdmin = 1` :
- Gestion des utilisateurs, événements, établissements, capteurs et données capteur.
- Modération du forum (sujets & messages).
- Suppression d'entrées via API JSON interne.

---

## Partie électronique & traitement du signal (non incluse dans ce dépôt)

Le dispositif physique développé en parallèle repose sur une **carte TIVA** (microcontrôleur TM4C123GH6PM) programmée sous Energia et comprend :

| Bloc | Rôle |
|---|---|
| Microphone électret | Capture des variations de pression acoustique |
| Amplificateur opérationnel (gain ×110) | Mise à niveau du signal pour l'ADC (0 → 3,3 V) |
| Filtre passe-bande (16 Hz – 16 kHz) | Isolation de la plage audible, rejet des bruits parasites |
| ADC (12 bits) | Conversion analogique-numérique du signal conditionné |
| Microcontrôleur TIVA | Calcul du niveau sonore en dB, gestion des sorties |
| Affichage OLED | Affichage temps réel du niveau sonore et de la température |
| LEDs tricolores | Indicateur visuel (vert = sûr / rouge = niveau trop élevé) |
| Module Bluetooth | Transmission sans fil vers interface externe |
| Capteur de température | Surveillance de l'environnement intérieur |
| Passerelle de communication | Remontée des données vers le serveur web |

### Travaux de traitement du signal
Quatre problématiques ont été traitées sous MATLAB/Python :
1. **Détection et classification du bruit ambiant** — caractérisation fréquentielle de l'environnement sonore.
2. **Détection et caractérisation d'une note de musique** — identification de la fréquence fondamentale.
3. **Enregistrement numérique** — quantification, fréquence d'échantillonnage, rapport signal/bruit.
4. **Détection de signaux pénibles** — isolation des fréquences dangereuses par filtrage, comparaison avant/après traitement dans le domaine fréquentiel.

---

## Installation locale

### Prérequis
- PHP 7.4+
- MariaDB / MySQL
- Serveur Apache (XAMPP, WAMP ou équivalent)

### Étapes

1. **Cloner le dépôt** dans le répertoire web de votre serveur local (`htdocs/` ou `www/`) :
   ```bash
   git clone <url-du-repo> APP---Night-Owls
   ```

2. **Créer la base de données** via phpMyAdmin ou en ligne de commande :
   ```sql
   CREATE DATABASE app;
   USE app;
   SOURCE app.sql;
   ```

3. **Configurer la connexion** dans `modele/connectSQL.php` :
   ```php
   $host = '127.0.0.1';
   $db   = 'app';
   $user = 'root';
   $pass = '';
   ```

4. **Accéder à l'application** : `http://localhost/APP---Night-Owls/`

### Comptes de démo

| Email | Rôle |
|---|---|
| `mr.estevesgabriel@hotmail.fr` | Super Admin |
| `test@gmail.com` | Admin |
| `testtest@gmail.com` | Admin |

> Les mots de passe sont hashés en bcrypt dans la base — réinitialiser via phpMyAdmin si nécessaire.

---

## Équipe

Projet réalisé dans le cadre de l'**APP (Apprentissage Par Problèmes) — Système Numérique**, 1ère année du cycle ingénieur, année académique 2023-2024.

| Nom | Prénom |
|---|---|
| ESTEVES | Gabriel |
| DELIGNIERES | Axel |
| MANSOUR | Ines |
| DELANGLE | Valentin |
| BERI | François |
| MOUSTAHSINE | Douaa |
