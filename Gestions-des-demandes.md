# EPIC 2 — Gestion des demandes

## Objectif
Permettre aux clients de soumettre des demandes de travaux, et aux employés de les recevoir, traiter, accepter ou refuser. Ce processus doit être fluide, clair et sécurisé.

## User Stories à développer

### 1. Création d'une demande de travaux par le client
Le client doit pouvoir remplir un formulaire détaillé avec :
- Titre de la demande
- Description des travaux souhaités
- Catégorie (ex : plomberie, peinture…)
- Adresse
- Disponibilités souhaitées
- Téléversement de photos (facultatif)

Une fois envoyée, la demande est enregistrée et transmise à un employé. Le client reçoit une confirmation.

---

### 2. Réception et affichage des demandes par les employés
Les employés doivent disposer d’un tableau de bord listant toutes les demandes reçues, avec :
- Nom du client
- Date d’envoi
- Type de travaux
- Adresse
- Statut de la demande (nouvelle, acceptée, refusée, etc.)

---

### 3. Acceptation ou refus d’une demande
L’employé peut :
- Accepter la demande, ce qui déclenche l’ouverture d’une discussion.
- Refuser la demande, avec obligation d’ajouter un message explicatif.

Le client est notifié par email de la décision prise.

---

### 4. Ouverture d’un canal de discussion après acceptation
Une messagerie interne s’ouvre automatiquement lorsque la demande est acceptée. Elle permet au client et à l’employé d’échanger des messages liés à la demande avant l’établissement du devis.

---

### 5. Historique des demandes côté client
Le client peut consulter toutes ses anciennes demandes dans un espace dédié. Chaque demande affichera :
- Son statut (en attente, acceptée, refusée, terminée)
- La date de création
- Les échanges réalisés (si existants)
- Les documents ou devis associés