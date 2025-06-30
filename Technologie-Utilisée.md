# Architecture technologique

## Vue d’ensemble

Le projet **Pinsart Déco** est une application web moderne conçue pour connecter des clients recherchant des prestations de décoration et rénovation avec des professionnels qualifiés.  
L’architecture technologique repose sur une stack full JavaScript avec une base de données relationnelle gérée par Supabase, qui offre une solution complète backend-as-a-service.

---

## Stack technique

| Côté       | Technologie       | Rôle principal                                      |
|------------|-------------------|----------------------------------------------------|
| Frontend   | React.js          | Interface utilisateur dynamique et réactive       |
|            | Tailwind CSS      | Design et styles rapides et modulaires             |
| Backend    | Node.js           | Serveur web et API REST                             |
|            | Express.js        | Framework backend pour gérer les routes et logique |
| Base de données | Supabase (PostgreSQL) | Stockage relationnel, authentification, stockage média, et fonctionnalités temps réel |
| Authentification | Supabase Auth  | Gestion sécurisée des utilisateurs                  |
| Stockage fichiers | Supabase Storage | Hébergement et gestion des fichiers médias (images, documents) |
| Notifications   | Nodemailer (SMTP) | Envoi d’emails (notifications, confirmations)      |

---

## Architecture détaillée

### Frontend

- Développé en **React.js**, utilisant la bibliothèque **Tailwind CSS** pour la mise en forme.
- Communique avec le backend via des appels API REST sécurisés.
- Gère les sessions utilisateurs avec des tokens JWT fournis par Supabase Auth.
- Interface distincte pour clients et employés, avec accès conditionnel aux fonctionnalités.

### Backend

- Serveur **Node.js** avec **Express.js**.
- Gestion des routes pour les demandes de travaux, devis, planification, et gestion des utilisateurs.
- Utilisation de la bibliothèque Supabase SDK pour interagir avec la base de données et les services Supabase.
- Logique métier centrale pour valider les devis, gérer les plannings, et envoyer les notifications par email.

### Base de données & services Supabase

- Utilisation de **PostgreSQL** via Supabase pour stocker toutes les données structurées :  
  - Clients, employés, demandes de travaux, devis, plannings, évaluations, etc.
- Authentification intégrée avec Supabase Auth : gestion des comptes, réinitialisation de mot de passe, sécurité renforcée.
- Stockage de fichiers (images, documents PDF, etc.) via Supabase Storage.
- Notifications temps réel (websockets) possibles grâce aux fonctionnalités Realtime de Supabase.

---

## Schéma simplifié

```plaintext
[Client React.js] <---> [Backend Node.js/Express] <---> [Supabase PostgreSQL & Services]
          |                          |
          |                        Emails (Nodemailer)
          |                          |
        Notifications             Stockage fichiers