# Cahier des Charges Technique - FluxaraBank

---

## Introduction

FluxaraBank est une plateforme bancaire 100 % en ligne. Elle a l'apparence et le fonctionnement d'une néobanque réelle : comptes, virements internationaux, change de devises, crypto, prêts, épargne. La plateforme est hébergée et opérationnelle.

**Stack :** Next.js 14 (frontend & backend) · PostgreSQL · Redis
**Hébergement :** Hetzner Cloud - Finlande
**CI/CD :** GitLab
**Durée totale :** 5 mois

---

## Définition

### Ce qu'est le projet

- Plateforme bancaire en ligne complète (particuliers + entreprises)
- Interface web et mobile responsive (FR + EN)
- KYC manuel : les documents sont vérifiés manuellement par l'administrateur
- Pas de carte bancaire physique (ni virtuelle dans le périmètre actuel)
- Domiciliation : **Pays-Bas (NL)** et **Irlande (IE)**
- Numéros locaux réels : Lyca Mobile / Lebara (NL + IE) - pour le SMS 2FA
- Email professionnel : à choisir

### Architecture applicative

```
Client (navigateur / mobile)
        │ HTTPS
        ▼
Next.js 14 - App Router (SSR / SSG)
        │ REST API
        ▼
Next.js 14 - modules : Auth | Users | Accounts | Transactions | KYC | Admin | Notifications
        │                    │
        ▼                    ▼
PostgreSQL (données)      Redis (cache, sessions, rate limiting)
```

### Modules Express à créer

| Module | Responsabilité |
|---|---|
| Auth | JWT, 2FA SMS, sessions, refresh tokens |
| Users | Profils, documents KYC, rôles |
| Accounts | Comptes, IBAN, soldes, multi-devises |
| Transactions | Virements, statuts, références uniques |
| KYC | Upload documents, interface validation admin |
| Admin | Back-office, configuration frais, blocage |
| Notifications | E-mails transactionnels, alertes in-app |

### Infrastructure

| Serveur | Config | Coût/mois |
|---|---|---|
| App Next.js | CX32 - 4 vCPU / 8 Go RAM | ~15 € |
| Base de données (PostgreSQL) | CX22 - 2 vCPU / 4 Go RAM | ~8 € |
| Cache + jobs (Redis) | CX11 - 2 vCPU / 2 Go RAM | ~5 € |
| **Total** | | **~28 €/mois** |

### DevOps

- **Docker + Docker Compose** - tous les services conteneurisés
- **GitLab CI/CD** - déploiement automatique sur push
- **Nginx** - reverse proxy + SSL Let's Encrypt (Certbot)
- **Fail2ban** - protection brute force SSH
- **pg_dump** automatique - backup quotidien → Hetzner Object Storage

### Branches Git

```
main       → Production (deploy auto)
staging    → Pré-production (deploy auto)
develop    → Intégration (tests auto)
feature/*  → Développement
```

---

## Objectifs

À l'issue du projet, la plateforme FluxaraBank devra permettre :
 
- Une **inscription et authentification sécurisées** avec vérification e-mail et 2FA par e-mail/SMS
- La **vérification d'identité (KYC)** via upload de documents et validation manuelle par l'admin
- L'**ouverture de comptes** mono ou multi-devises avec génération d'un IBAN ou équivalent
- La **consultation des soldes en temps réel** et l'historique complet des transactions
- L'**émission et la réception de virements** nationaux et internationaux (SEPA, SWIFT)
- La **conversion de devises** avec taux affiché en temps réel
- Le **dépôt et la conversion de cryptomonnaies** en monnaie fiduciaire
- La **demande et la gestion de prêts & crédits** pour les clients éligibles
- La **souscription à des produits d'épargne** rémunérés et comptes à terme
- La **gestion de comptes entreprises** avec multi-utilisateurs et virements en masse
- L'**envoi de notifications** automatiques par e-mail et in-app à chaque événement
- Un **back-office administrateur** complet pour gérer clients, transactions et configuration
- Une **API ouverte documentée** (Swagger) pour les intégrations tierces
- Une plateforme **hébergée, sécurisée et opérationnelle** en production sur Hetzner Cloud

---

## Utilisateurs

| Profil | Accès |
|---|---|
| **Visiteur** | Pages publiques, formulaire d'ouverture de compte, FAQ, CGU |
| **Client** | Espace personnel, comptes, virements, historique, relevés, prêts, épargne |
| **Administrateur** | Gestion clients, validation KYC, suivi transactions, blocage comptes |
| **Super Administrateur** | Tout l'admin + paramètres globaux, frais, logs, sécurité, devises actives |

---

## Besoins Fonctionnels

### Visiteur
- Consultation des pages publiques (accueil, services, tarifs, contact, FAQ)
- Formulaire de demande d'ouverture de compte
- Accès aux CGU et politique de confidentialité

### Client - Inscription & KYC
- Compte d'inscription
- Création de compte avec vérification e-mail (lien de confirmation)
- Connexion avec e-mail + mot de passe
- Vérification numéro de téléphone (code à 6 chiffres)
- Dépôt de documents d'identité (pièce d'identité + justificatif de domicile)
- Statut de la demande visible dans l'espace d'inscription
- Activation du compte uniquement après validation admin
- Envoie du numéro client par e-mail
- Espace inscription + lien de redirection espace client bank (clien.fluxarabank.nl)

### Client - Authentification
- Connexion numero client (7 à 10 chiffres) + code à 8 chiffres
- 2FA obligatoire par e-mail pour la première connexion
- Gestion des sessions : expiration automatique après inactivité
- Historique des connexions (date, IP, appareil)

### Client - Espace personnel
- Tableau de bord : soldes en temps réel par devise
- Identifiant bancaire (IBAN ou équivalent) affiché et copiable
- Historique des transactions avec filtres (date, type, montant, statut)
- Relevés PDF téléchargeables par période
- Gestion du profil : mot de passe, coordonnées, documents KYC

### Client - Comptes & Fonds
- Ouverture de compte mono ou multi-devises
- Dépôt par virement bancaire entrant
- Dépôt par paiement en ligne (carte ou portefeuille électronique)
- Dépôt en cryptomonnaies avec conversion automatique ou conservation
- Émission de virements sortants (SWIFT / SEPA)
- Conversion de devises avec taux affiché avant confirmation
- Demande de prêt ou crédit
- Souscription à un produit d'épargne

### Client - Transactions
- Référence unique générée automatiquement par transaction
- Statuts : en attente → validé / échoué / annulé
- Notification e-mail + in-app à chaque mouvement
- Validation interne avant exécution (seuils configurables)

### Administrateur
- Liste et recherche des comptes clients
- Consultation des profils et documents KYC soumis
- Validation ou rejet des demandes d'ouverture de compte (avec motif)
- Consultation de toutes les transactions de la plateforme
- Blocage ou suspension d'un compte client
- Gestion des demandes de support

### Super Administrateur
- Tout ce que fait l'administrateur, plus :
- Création et gestion des comptes administrateurs
- Configuration des frais par type d'opération
- Configuration des limites de transaction (seuils AML)
- Gestion des devises actives sur la plateforme
- Tableau de bord global : volumes, utilisateurs actifs, alertes
- Accès aux logs système et d'audit
- Paramètres de sécurité globaux (2FA obligatoire, règles de session, whitelist IP)

---

## Besoins Non Fonctionnels

### Performance
- Temps de chargement des pages : **< 2 secondes**
- Temps de réponse API : **< 500 ms** pour les opérations courantes
- Confirmation d'une transaction : **< 5 secondes**
- Pagination obligatoire sur toutes les listes (transactions, clients)
- Indexation PostgreSQL sur les colonnes fréquemment filtrées (user_id, status, created_at)
- Redis pour le cache des données fréquentes (soldes, taux de change)

### Disponibilité & Fiabilité
- SLA cible : **99,9 %** (moins de ~9h d'indisponibilité par an)
- Backup PostgreSQL automatique quotidien via `pg_dump` → Hetzner Object Storage
- Monitoring 24/7 via Uptime Kuma avec alertes e-mail
- Zero-downtime deployment via GitLab CI/CD
- Gestion gracieuse des erreurs (pages d'erreur claires, pas de crash silencieux)

### Sécurité
- Toutes les communications chiffrées : **TLS 1.3**
- Données sensibles chiffrées au repos : **AES-256**
- Mots de passe hashés : **bcrypt** (coût ≥ 12)
- Politique de moindre privilège : chaque rôle n'accède qu'à ce dont il a besoin
- Protection contre :
  - Injection SQL → Prisma ORM (requêtes paramétrées)
  - XSS → échappement côté frontend (Next.js natif)
  - CSRF → tokens CSRF sur toutes les mutations
  - Brute force → rate limiting Redis + Fail2ban
- Audit log immuable : toutes les actions sensibles (qui, quoi, quand, IP)
- Expiration automatique des sessions inactives (configurable)
- Accès serveur uniquement par clé SSH (pas de mot de passe)
- Firewall Hetzner : ports 80, 443 et SSH uniquement exposés
- Réseau privé Hetzner entre les services (PostgreSQL et Redis non exposés publiquement)
- Secrets et variables d'environnement via GitLab CI/CD Variables (chiffrés)

### Conformité
- **RGPD** : consentement explicite, droit d'accès, rectification et effacement
- **KYC manuel** : vérification systématique des documents avant activation de compte
- Traçabilité complète des transactions
- Conservation des données de transaction : minimum 5 ans
- CGU et politique de confidentialité accessibles et acceptées à l'inscription

### Maintenabilité
- Architecture modulaire Express : chaque domaine dans son propre router/controller
- Code JavaScript ou TypeScript, structure claire par domaine (routes, controllers, services)
- Conventions de code documentées (ESLint + Prettier configurés)
- Environnements séparés : dev / staging / production
- Documentation API auto-générée via Swagger et maintenue à jour
- Tests unitaires sur la logique métier critique (transactions, calculs de frais)

### Scalabilité
- Architecture capable de monter en charge horizontalement
- Séparation claire des services (facilite la migration vers microservices)
- Redis pour absorber les pics de charge (sessions, rate limiting, cache)
- Base de données dimensionnée avec indexation dès le départ

### Ergonomie
- Interface responsive : desktop, tablette, mobile
- Maximum 3 clics pour les actions courantes (virement, consultation de solde)
- Messages d'erreur clairs et explicites (pas de codes d'erreur bruts)
- Support multilingue : **français + anglais** dès le lancement (i18n Next.js)

### Interopérabilité
- API RESTful documentée Swagger / OpenAPI
- Protocoles bancaires : SWIFT, SEPA
- Format d'échange : JSON pour toutes les API internes et externes
- Intégration API taux de change externe (Phase 3)
