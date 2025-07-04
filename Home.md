# 📘 Bienvenue sur le Wiki du projet CESIZen

Ce wiki documente toutes les informations utiles au développement, au déploiement et à l’utilisation du projet **CESIZen**, une plateforme web et mobile dédiée à la santé mentale.

---

## 🧠 À propos du projet

**CESIZen** est une application construite autour de 3 axes principaux :

- Une API en **Next.js** avec **Prisma**.
- Une application mobile en **React Native (Expo)**.
- Un frontend **admin en React** (panel de gestion).

L’authentification est gérée via **Clerk**, avec une surcouche de rôles (stockée en base via Prisma).

---

## 🛠️ Technologies utilisées

| Composant     | Technologie                     |
|---------------|----------------------------------|
| API           | Next.js + Prisma (PostgreSQL)   |
| Mobile        | React Native + Expo             |
| Front Admin   | React + Vite                    |
| Authentification | Clerk + rôles custom         |
| CI/CD         | GitHub Actions + Docker + SSH   |
| Conteneurs    | Docker + Docker Compose         |

---

## 🔁 CI/CD

Le projet dispose d’une CI/CD GitHub Actions avec :

- Analyse **SonarCloud** sur `master`.
- Build & push Docker images vers `ghcr.io`.
- Déploiement auto sur un serveur distant via **SSH**.

---

## 📂 Structure des dossiers

