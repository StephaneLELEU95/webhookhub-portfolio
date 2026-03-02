# WebhookHub - Portfolio Case Study

Ce depot public presente le projet sous forme d'etude technique.
Le code source complet est volontairement prive.

## 1) Contexte et objectif produit

WebhookHub traite un probleme classique en SaaS: recevoir des webhooks tiers de facon fiable, verifier leur authenticite, puis redistribuer les evenements vers des destinations internes/externe.

Objectifs principaux:
- ingestion securisee des evenements
- delivery asynchrone resiliente
- auditabilite complete des tentatives de livraison
- observabilite exploitable en prod

## 2) Architecture (vue engineering)

Architecture en couches:
- `api/`: endpoints HTTP (ingest, auth, observabilite)
- `services/`: logique metier (validation, orchestration)
- `repositories/`: acces donnees
- `models/` + `schemas/`: SQLAlchemy + Pydantic
- `core/`: config, DB session, logging, securite
- `tasks.py`: orchestration Celery (delivery/retry)

Flux principal:
1. Reception webhook signe
2. Verification HMAC + anti-replay
3. Persistance evenement
4. Envoi en file asynchrone
5. Tentatives de livraison + retry/backoff
6. Exposition des stats et traces

## 3) Securite implementee

- Signature HMAC SHA-256 sur l'ingestion
- Protection anti-replay (timestamp + nonce unique)
- JWT pour endpoints de gestion
- Separation des routes publiques/privees
- Hygiene secrets (`.env` exclu, `.env.example` documente)

## 4) Decisions d'engineering et trade-offs

- Asynchrone (Celery/Redis) plutot que sync: meilleure resilience lors des pics
- Retry avec backoff: compromis entre fiabilite et charge
- Couche repository dediee: facilite tests et evolution du stockage
- OpenAPI + routes explicites: onboarding plus rapide pour equipes API

## 5) Qualite logicielle

- Tests automatises sur auth, ingestion et workflows de delivery
- CI GitHub Actions (lint + tests)
- Structure de code orientee maintenabilite
- Validation de schemas et erreurs metier explicites

## 6) Exemples de scenarios couverts

- webhook valide -> enqueue -> livraison reussie
- webhook invalide (signature/timestamp) -> rejet securise
- indisponibilite destination -> retries puis echec trace
- consultation des tentatives et metriques

## 7) Travail realise (responsabilites)

- Conception de l'architecture backend
- Implementation du pipeline de webhook securise
- Mise en place du systeme de retries asynchrones
- Structuration des couches API/services/repositories
- Ecriture et stabilisation de tests automatiques
- Industrialisation CI et hygiene repository

## 8) Roadmap technique

- idempotence renforcee multi-destinations
- rate limiting par endpoint et par tenant
- dashboards d'observabilite plus avances
- hardening prod (rotation secrets, policies d'expiration)

## Stack

FastAPI, SQLAlchemy, Alembic, PostgreSQL, Redis, Celery, Pytest, GitHub Actions.

## Acces code complet

Le code integral est conserve en prive.
Acces possible pour evaluation recruteur/ecole sur demande via le profil GitHub.
