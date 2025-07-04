# 🚀 Déploiement de l’application CESIZen

Cette page détaille la procédure de déploiement de l’application web, mobile et API pour le projet **CESIZen**, incluant l’environnement de développement, de production, et l’intégration continue.

---

## 🧱 Architecture déployée

| Composant     | Description                          |
|---------------|--------------------------------------|
| API           | Application Next.js (port 3000)      |
| Admin         | Frontend React avec Vite (port 5173) |
| Mobile        | Build APK via **EAS Build**          |
| Reverse Proxy | Optionnel avec **Nginx** (port 80/443)|
| Base de données | PostgreSQL 15 via conteneur Docker  |

---

## 🧪 Environnement de développement

### Lancement local
```bash
docker compose -f docker-compose.dev.yml up --build
