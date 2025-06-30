# EPIC 2 — Gestion des demandes

## Objectif de l’EPIC  
Permettre aux **clients** de soumettre des demandes de travaux de manière claire, précise et intuitive, et offrir aux **employés** la possibilité de les consulter, les accepter ou les refuser.  
Ce processus initie la relation entre le client et l’employé, et doit poser les bases d’une collaboration fluide.

---

### US 1 — Création d'une demande de travaux

> **En tant que** client,  
> **je veux** pouvoir remplir un formulaire de demande de travaux (avec titre, description, type, photos, adresse, date souhaitée),  
> **afin de** transmettre clairement mon besoin à un employé pour qu’il puisse me proposer un devis.

**Critères d’acceptation :**
- Formulaire accessible dans l’espace personnel du client.
- Champs obligatoires validés (ex : titre, description, adresse, catégorie).
- Possibilité d’ajouter des photos (fichier .jpg, .png, taille max définie).
- Enregistrement de la demande en base de données.
- Envoi d’un email de confirmation au client.

---

### US 2 — Réception et affichage des demandes côté employé

> **En tant que** employé,  
> **je veux** accéder à une liste de demandes de travaux reçues,  
> **afin de** pouvoir consulter les détails et décider si j’accepte ou non.

**Critères d’acceptation :**
- Tableau de bord listant les demandes en attente.
- Chaque ligne présente : nom du client, type de travaux, date, adresse, statut.
- Possibilité de cliquer sur une demande pour voir les détails complets.

---

### US 3 — Acceptation ou refus d’une demande

> **En tant que** employé,  
> **je veux** pouvoir accepter ou refuser une demande de travaux,  
> **afin de** gérer mes disponibilités et priorités.

**Critères d’acceptation :**
- Boutons "Accepter" ou "Refuser" présents dans la fiche de demande.
- En cas de refus, un champ de justification est obligatoire.
- Notification automatique envoyée au client (email ou espace personnel).
- Mise à jour du statut de la demande dans la base de données.

---

### US 4 — Ouverture d’un canal de discussion

> **En tant que** client ou employé,  
> **je veux** pouvoir échanger des messages liés à une demande acceptée,  
> **afin de** poser des questions ou clarifier des détails avant l’établissement du devis.

**Critères d’acceptation :**
- Ouverture automatique d’une messagerie interne à l’acceptation.
- Les messages sont horodatés et liés à la demande concernée.
- Interface simple et responsive.

---

### US 5 — Historique des demandes côté client

> **En tant que** client,  
> **je veux** accéder à l’historique de toutes mes demandes,  
> **afin de** suivre leur avancement et garder une trace des travaux effectués.

**Critères d’acceptation :**
- Page "Historique" accessible depuis le menu client.
- Chaque demande affiche : titre, statut, date, résumé.
- Accès aux détails complets et à la discussion associée.