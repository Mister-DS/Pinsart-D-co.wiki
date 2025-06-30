# EPIC 4 — Planification et exécution des travaux

## Objectif de l’EPIC  
Permettre à l’employé de fixer une date pour réaliser les travaux une fois le devis accepté. Le client doit être notifié, et l’employé pourra ensuite confirmer la réalisation du chantier.

---

### US 1 — Choix de la date d’intervention

> **En tant que** employé,  
> **je veux** pouvoir choisir une date d’intervention après validation du devis,  
> **afin de** planifier la réalisation des travaux chez le client.

**Critères d’acceptation :**
- Interface de sélection de date avec calendrier.
- Vérification de non-conflit dans l’agenda.
- Envoi d’un email de confirmation au client.

---

### US 2 — Confirmation par le client

> **En tant que** client,  
> **je veux** recevoir un mail avec les détails de l’intervention prévue,  
> **afin de** valider ou demander un changement.

**Critères d’acceptation :**
- Mail clair contenant date, heure, type de travaux.
- Lien de confirmation ou demande de modification.

---

### US 3 — Validation du travail effectué

> **En tant que** employé,  
> **je veux** pouvoir confirmer que les travaux ont bien été réalisés,  
> **afin de** clôturer officiellement l’intervention.

**Critères d’acceptation :**
- Bouton "Travaux réalisés" dans l’espace employé.
- Changement de statut de la demande vers "terminée".
- Notification au client de la fin des travaux.