# EPIC 1 — Authentification & Sécurité

## Objectif de l’EPIC  
Dans ce projet, le **client** doit pouvoir se connecter en tant que **demandeur de travaux** afin de soumettre ses besoins à des **employés qualifiés**.  
L'ensemble du système d’authentification doit garantir la **sécurité des données personnelles** et la **stabilité des sessions** pour une expérience fluide.

---

### US 1 — Inscription client

> **En tant que** client,  
> **je veux** pouvoir créer un compte contenant mes informations personnelles (nom, prénom, adresse, email, mot de passe sécurisé, numéro de téléphone, etc.),  
> **afin de** pouvoir accéder à un espace personnel et soumettre des demandes de travaux.

**Critères d’acceptation :**
- Formulaire de création de compte avec vérification des champs.
- Validation de l’email (ex : confirmation par lien).
- Mot de passe sécurisé (8+ caractères, majuscules, chiffres...).

---

### US 2 — Connexion client

> **En tant que** client,  
> **je veux** pouvoir me connecter avec mon email et mon mot de passe,  
> **afin de** consulter mes demandes existantes ou en créer de nouvelles.

**Critères d’acceptation :**
- Formulaire de connexion avec validation des identifiants.
- Gestion des erreurs (email ou mot de passe incorrect).
- Redirection vers l’espace personnel du client.

---

### US 3 — Connexion employé

> **En tant que** travailleur/employé,  
> **je veux** pouvoir me connecter avec mes identifiants professionnels,  
> **afin de** visualiser, accepter ou refuser les demandes de travaux envoyées par les clients.

**Critères d’acceptation :**
- Interface d’authentification réservée aux employés.
- Séparation claire entre espace client et espace employé.
- Notification des nouvelles demandes à traiter.

---

### US 4 — Gestion des sessions

> **En tant que** client ou employé,  
> **je veux** pouvoir rester connecté durant ma session sans devoir me reconnecter à chaque action,  
> **afin de** fluidifier mon expérience d’utilisation.

**Critères d’acceptation :**
- Session persistante (JWT ou cookies sécurisés).
- Expiration automatique après X minutes d’inactivité.
- Possibilité de se déconnecter manuellement.