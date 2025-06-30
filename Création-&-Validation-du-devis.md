# EPIC 3 — Création et validation du devis

## Objectif de l’EPIC  
Permettre à l’employé, une fois une demande acceptée, de créer un **devis clair et détaillé** à destination du client. Le client pourra ensuite **accepter ou refuser** ce devis. Ce processus doit être traçable et transparent.

---

### US 1 — Rédaction d’un devis

> **En tant que** employé,  
> **je veux** pouvoir créer un devis avec description, prix, date d’intervention envisagée,  
> **afin de** le transmettre au client pour validation.

**Critères d’acceptation :**
- Formulaire de création de devis lié à une demande acceptée.
- Champs obligatoires : description, tarif total, date possible d’intervention.
- Enregistrement du devis en base de données.
- Notification envoyée au client.

---

### US 2 — Visualisation du devis par le client

> **En tant que** client,  
> **je veux** pouvoir consulter le devis proposé par l’employé,  
> **afin de** décider si je l’accepte ou non.

**Critères d’acceptation :**
- Interface claire pour lire le devis (contenu, prix, date, etc.).
- Boutons "Accepter" et "Refuser".

---

### US 3 — Validation ou refus du devis par le client

> **En tant que** client,  
> **je veux** pouvoir valider ou refuser un devis,  
> **afin de** poursuivre ou non la prestation.

**Critères d’acceptation :**
- Si accepté : changement d’état du devis → "validé", notification à l’employé.
- Si refusé : possibilité de joindre un message explicatif.