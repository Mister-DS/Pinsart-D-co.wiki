# EPIC 5 — Historique et notation

## Objectif de l’EPIC  
Permettre aux clients de consulter l’historique de leurs interventions passées, et de **noter les prestations** pour améliorer la qualité des services.

---

### US 1 — Affichage de l’historique client

> **En tant que** client,  
> **je veux** avoir accès à un historique de toutes mes demandes passées,  
> **afin de** consulter les devis, dates d’intervention et prestations réalisées.

**Critères d’acceptation :**
- Page dédiée affichant les demandes terminées.
- Filtres par date, type de travaux ou employé.
- Lien vers devis et messages associés.

---

### US 2 — Système de notation

> **En tant que** client,  
> **je veux** pouvoir noter une prestation à la fin d’un chantier,  
> **afin de** donner mon avis sur la qualité du service.

**Critères d’acceptation :**
- Interface simple (note sur 5 étoiles + commentaire facultatif).
- Système de modération côté admin.
- Affichage anonyme des moyennes dans l’espace admin.

---

### US 3 — Affichage des notes par employé (admin)

> **En tant que** administrateur,  
> **je veux** consulter les notes moyennes attribuées à chaque employé,  
> **afin de** suivre leur performance.

**Critères d’acceptation :**
- Tableau récapitulatif par employé.
- Détail des commentaires si nécessaires.
- Moyenne des notes sur une période donnée.