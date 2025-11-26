# SAVOIRECOLE - Système de Gestion Scolaire

Système complet de gestion scolaire développé avec Laravel, incluant la gestion des classes, enseignants, élèves, matières, examens, notes, horaires, événements et annonces.

## Fonctionnalités

### Gestion des Classes
- Support pour toutes les classes : CI, CP1, CP2, CE1, CE2, CM1, CM2, 6ème, 5ème, 4ème, 3ème, SECONDE, 1ère, TERMINALE
- Jusqu'à 20 matières par classe
- Attribution d'un titulaire de classe
- Gestion des élèves par classe

### Gestion des Enseignants
- Profil complet avec nom, email, téléphone
- Attribution des matières et classes enseignées
- Gestion des horaires
- Modification du profil par l'enseignant

### Gestion des Élèves
- Profil complet avec informations personnelles
- Attribution à une classe
- Consultation des notes
- Consultation de l'emploi du temps des examens

### Gestion des Examens
- Création d'examens par les administrateurs
- Emploi du temps des examens consultable par les élèves
- Informations détaillées (date, heure, salle, instructions)

### Événements et Annonces
- Gestion des événements scolaires
- Système d'annonces avec priorités
- Affichage sur le dashboard

### Paramètres
- Changement de langue (Français/Anglais)
- Changement de thème (Clair/Sombre)
- Préférences utilisateur

## Installation

1. Cloner le projet
2. Installer les dépendances :
```bash
composer install
npm install
```

3. Configurer l'environnement :
```bash
cp .env.example .env
php artisan key:generate
```

4. Configurer la base de données dans `.env`

5. Exécuter les migrations :
```bash
php artisan migrate
```

6. Lancer le serveur :
```bash
php artisan serve
```

## Structure du Projet

- **Migrations** : Toutes les tables de la base de données
- **Modèles** : User, Teacher, Student, ClassModel, Subject, Schedule, Exam, Grade, Event, Announcement, Setting
- **Contrôleurs** : Contrôleurs pour chaque module avec CRUD complet
- **Vues** : Interface utilisateur moderne avec Bootstrap 5
- **Traductions** : Support FR/EN

## Rôles

- **Admin** : Accès complet à toutes les fonctionnalités
- **Teacher** : Gestion de son profil et de ses classes
- **Student** : Consultation des notes et examens

## Technologies Utilisées

- Laravel 12
- Bootstrap 5
- Bootstrap Icons
- MySQL/PostgreSQL

## Auteur

Développé pour SAVOIRECOLE
