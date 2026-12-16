# Tutorat - Plateforme de Répétition Universitaire

Plateforme web d'entraide académique conçue pour accompagner les étudiants de Licence 1 (L1). Des étudiants de niveaux supérieurs (L2/L3) encadrent des séances de répétition en vue de préparer les compositions.

## Fonctionnalités (Version 2 - Campagne 2026)

### Espace Public (Étudiants L1)
- Consultation des séances de répétition à venir (les séances passées sont automatiquement masquées selon la date d'Abidjan UTC+0).
- Bouton "Rejoindre" : saisie du prénom pour déclarer sa présence, puis redirection sécurisée vers le lien Google Meet ou Zoom.
- Bibliothèque de documents : consultation et téléchargement des cours, exercices et corrigés au format PDF.
- Tutoriel d'aide intégré (bouton "Aide" dans la barre latérale et ouverture automatique à la première visite).

### Espace Répétiteur (protégé par code d'accès)
- Tableau de bord avec cartes de statistiques globales.
- Graphique interactif d'évolution des présences par matière (Chart.js).
- Clic sur un point du graphique : affichage de la liste nominative des présents et export au format JSON.
- Réinitialisation du graphique (suppression des présences).
- Suivi global des séances : séparation entre séances à venir et séances passées.
- Rédaction de bilans pédagogiques post-séance (notions vues, difficultés, recommandations).
- Upload et suppression de documents PDF (cours, exercices, corrigés).

### Espace Administrateur (protégé par code d'accès)
- Cartes de statistiques : nombre de séances, répétiteurs, étudiants uniques, présences totales.
- Graphique interactif par matière avec liste des présents et export JSON au clic.
- Création, modification et suppression des séances (titre, matière, répétiteur, date, horaires, lien visio).
- Ajout, modification et suppression des répétiteurs (nom, niveau L2/L3, matières).
- Gestion documentaire complète (upload, consultation, suppression).
- Basculement thème clair / thème sombre.
- Affichage/masquage des codes d'accès dans les paramètres.
- Gestion du fuseau horaire : toutes les dates de séance sont affichées et filtrées sur le fuseau Africa/Abidjan (UTC+0) pour éviter tout décalage selon l'appareil de l'utilisateur.

## Architecture Technique

- Frontend : HTML5, CSS3, Bootstrap 5, Bootstrap Icons, JavaScript (Fetch API), Chart.js. Hébergé sur GitHub Pages.
- Backend : Node.js, Express.js, Multer (upload PDF). Hébergé sur Render.
- Base de données et stockage : Supabase (PostgreSQL + Storage).

### Tables Supabase
- matieres : liste des matières (Analyse, Algèbre, Algorithme de base, Langage C, Électricité).
- tuteurs : répétiteurs L2/L3.
- tuteur_matieres : liaison plusieurs-à-plusieurs entre tuteurs et matières.
- seances : séances planifiées (matière, tuteur, titre, description, date, heures, lien visio, statut).
- presences : déclarations de présence (séance, prénom, horodatage).
- documents : ressources PDF (titre, type, matière, URL, uploadeur, date).
- bilans : comptes-rendus pédagogiques post-séance.

### Stockage Supabase
- Bucket : emplois-du-temps (public) utilisé pour stocker les documents PDF.

## Variables d'environnement Backend (.env sur Render)

PORT=3000
SUPABASE_URL=https://votre-projet.supabase.co
SUPABASE_SERVICE_ROLE_KEY=votre_cle_service_role
ADMIN_SECRET_TOKEN=votre_code_admin
REPETITEUR_SECRET_TOKEN=votre_code_repetiteur

Aucun mot de passe n'est stocké en clair dans le code source du frontend ni du backend. Les codes d'accès sont vérifiés côté serveur via les headers Authorization: Bearer.

## Installation en local

### Backend
1. Cloner le dépôt backend et se placer dans le dossier.
2. Installer les dépendances :
   npm install
3. Créer un fichier .env avec les variables ci-dessus.
4. Démarrer le serveur :
   node server.js

### Frontend
1. Ouvrir index.html et vérifier la constante API_URL (URL du backend Render ou http://localhost:3000).
2. Servir le fichier via Live Server ou tout serveur statique.

## Sécurité et bonnes pratiques

- Ne jamais commiter le fichier .env ni exposer la clé service_role côté frontend.
- Le bucket Supabase contenant les PDF doit rester public en lecture, mais les opérations d'écriture et de suppression passent par le backend protégé.
- Les séances passées disparaissent de l'affichage public dès le lendemain de leur date (référence Abidjan UTC+0).
- Le contrôle des accès administrateur et répétiteur est effectué côté serveur à chaque requête sensible.

## Feuille de route (Version 3 - Campagne 2027)

- Création de comptes étudiants avec authentification (email / mot de passe).
- Espace personnel "Mon Parcours" pour chaque étudiant (historique, bilans, progression).
- Retours pédagogiques des étudiants après chaque séance (compréhension, difficultés).
- Gestion des listes d'attente et détection automatique des conflits d'horaires.
- Notifications automatiques par email avant les séances.

## Auteur

Projet réalisé pour l'accompagnement académique des étudiants de Licence 1.
Année académique 2026-2027.
