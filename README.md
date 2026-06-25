# Checker - Système de Pointage Biométrique

## Présentation

Checker est une application web de gestion de présence et de pointage biométrique permettant de suivre les entrées et sorties des employés à l'aide d'un capteur d'empreintes digitales connecté à un ESP32.

Le système comprend :

* Une interface web d'administration développée en PHP.
* Une base de données MySQL.
* Un module ESP32 relié à un capteur d'empreintes digitales.
* Un système de suivi des présences en temps réel.
* Des tableaux de bord statistiques et des rapports d'activité.

---

## Fonctionnalités

### Gestion des employés

* Ajout d'employés
* Modification des informations
* Suppression d'employés
* Gestion des photos de profil
* Attribution des identifiants biométriques

### Authentification

* Connexion sécurisée
* Gestion des rôles utilisateurs
* Déconnexion sécurisée

### Pointage biométrique

* Enregistrement des arrivées
* Enregistrement des départs
* Identification par empreinte digitale
* Synchronisation avec l'interface web

### Tableau de bord

* Vue d'ensemble des présences
* Statistiques journalières
* Statistiques par employé
* Historique des passages

### Rapports

* Export des rapports quotidiens
* Consultation des historiques
* Suivi des heures de présence

---

## Architecture du projet

```text
checker/
│
├── api/                    # API de communication
├── config/                 # Configuration base de données
├── css/                    # Feuilles de style
├── js/                     # Scripts JavaScript
├── includes/               # Fichiers partagés
├── images/                 # Ressources graphiques
├── uploads/                # Photos et fichiers uploadés
├── sql/                    # Scripts SQL
├── vendor/                 # Dépendances Composer
│
├── connexion.php           # Authentification
├── dashboard.php           # Tableau de bord
├── listemploye.php         # Gestion des employés
├── presence.php            # Gestion des présences
├── statistique.php         # Statistiques
├── administrateur.php      # Administration
├── inscription.php         # Gestion des utilisateurs
└── logout.php              # Déconnexion
```

---

## Prérequis

### Logiciels

* PHP 8.x ou supérieur
* MySQL 8.x
* Apache ou Nginx
* Composer

### Matériel

* ESP32 Nano
* Capteur d'empreintes digitales compatible Adafruit
* Alimentation 5V
* Câbles de connexion

---

## Installation

### 1. Cloner le projet

```bash
git clone https://github.com/votre-utilisateur/checker.git
cd checker
```

### 2. Installer les dépendances

```bash
composer install
```

### 3. Créer la base de données

Importer le fichier SQL :

```bash
piasoft.sql
```

Depuis phpMyAdmin ou via la ligne de commande :

```bash
mysql -u root -p nom_base < piasoft.sql
```

### 4. Configurer la connexion MySQL

Modifier le fichier :

```php
config/database.php
```

Exemple :

```php
$host = "localhost";
$dbname = "piasoft";
$user = "root";
$password = "";
```

### 5. Configurer les permissions

Donner les droits d'écriture au dossier :

```bash
uploads/
```

---

## Configuration ESP32

Le microcontrôleur ESP32 communique avec le système afin :

* d'enregistrer les empreintes,
* d'identifier les employés,
* de transmettre les événements de présence.

Téléverser le programme Arduino fourni dans le projet :

```text
fingerprint.ino
```

Configurer :

* le réseau Wi-Fi,
* l'adresse du serveur,
* les paramètres API.

---

## Sécurité

Le système intègre :

* Hachage des mots de passe avec `password_hash()`
* Sessions PHP sécurisées
* Validation des formulaires
* Gestion des accès administrateurs

---

## Base de données

Principales tables :

* `employes`
* `passages`
* `utilisateurs`
* `horaires_travail`

Ces tables permettent la gestion complète des employés et du suivi des présences.

---

## Technologies utilisées

### Backend

* PHP
* MySQL
* PDO

### Frontend

* HTML5
* CSS3
* JavaScript

### IoT

* ESP32
* Capteur biométrique d'empreintes digitales

---

##  Évolutions possibles

* Notifications en temps réel
* Export PDF et Excel
* Gestion multi-sites
* API REST complète
* Application mobile Android/iOS
* Reconnaissance faciale

---

##  Licence

Ce projet est distribué à des fins pédagogiques et professionnelles.

---

##  Auteur

Développé dans le cadre d'un système de gestion de présence biométrique basé sur ESP32 et PHP/MySQL.
