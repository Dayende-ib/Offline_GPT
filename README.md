# OfflineGPT

[![CI](https://github.com/Dayende-ib/Offline_GPT/actions/workflows/ci.yml/badge.svg)](https://github.com/Dayende-ib/Offline_GPT/actions/workflows/ci.yml)
![Flutter](https://img.shields.io/badge/Flutter-Riverpod-02569B?logo=flutter&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Railway](https://img.shields.io/badge/déployé%20sur-Railway-0B0D0E?logo=railway&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

Assistant conversationnel mobile pensé pour fonctionner **sans connexion internet**.
L'application télécharge une seule fois un modèle de langage (format GGUF) depuis un
catalogue sécurisé, vérifie son intégrité, puis le garde sur le téléphone. Utile là où la
connexion est chère ou instable.

![Aperçu d'OfflineGPT](docs/apercu.webp)

> **Statut :** le catalogue de modèles, le téléchargement vérifié par SHA-256,
> l'authentification et l'historique local sont fonctionnels. L'inférence locale sur
> l'appareil est en cours d'intégration : le chat renvoie pour l'instant une réponse simulée.

## Fonctionnalités

- **Catalogue de modèles** servi par l'API, mis à jour en masse par un script d'administration
- **Téléchargement vérifié** : chaque fichier est contrôlé par empreinte SHA-256 avant usage
- **Historique local** des conversations (SQLite), disponible hors ligne
- **Authentification** JWT avec refresh tokens, stockés dans `flutter_secure_storage`
- **Sécurité** : l'application n'embarque jamais l'URI MongoDB ni de secret serveur

## Architecture

```mermaid
flowchart LR
    subgraph Téléphone
        A[App Flutter<br/>Riverpod, go_router, dio] --> S[(SQLite<br/>historique)]
        A --> M[(Modèle GGUF<br/>stockage local)]
    end
    A -- JWT --> B[API Express<br/>Railway]
    B --> D[(MongoDB Atlas<br/>utilisateurs, catalogue)]
    A -. téléchargement unique<br/>+ vérification SHA-256 .-> M
```

| Dossier | Contenu |
|---|---|
| `backend/` | API Node.js + Express, MongoDB, JWT, tests Jest, Dockerfile, config Railway |
| `offline_gpt/` | Application Flutter organisée par fonctionnalité (`auth`, `chat`, `models`, `settings`) |

## Démarrage local

**Backend**

```bash
cd backend
cp .env.example .env   # renseigner MONGODB_URI, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET…
npm install
npm run dev
npm test               # tests avec une base MongoDB en mémoire
```

**Application Flutter**

```bash
cd offline_gpt
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:4000
```

L'émulateur Android utilise `10.0.2.2` pour joindre `localhost`. Sur le simulateur iOS,
utilisez `http://localhost:4000`, et sur un appareil physique l'IP de votre machine sur le
réseau local. Plus de détails dans [`offline_gpt/README.md`](offline_gpt/README.md).

## API

| Méthode | Route | Accès |
|---|---|---|
| `POST` | `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` | Public |
| `GET` | `/me` | Jeton d'accès |
| `GET` | `/models` | Public |
| `POST` | `/models/upsert` | En-tête `x-admin-key` |
| `GET` | `/health` | Public |

## Déploiement (Railway)

Définir `backend/` comme dossier racine du service. Le backend a son propre `railway.json`.

Variables requises : `MONGODB_URI`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`,
`ACCESS_TOKEN_TTL`, `REFRESH_TOKEN_TTL`, `CORS_ORIGIN`, `MODEL_UPSERT_SECRET`.

### Mettre à jour le catalogue de modèles

Après avoir téléchargé les fichiers GGUF en local, depuis `backend/` :

```bash
export API_BASE_URL=https://votre-api.up.railway.app
export MODEL_UPSERT_SECRET=votre_cle_admin
export MODELS_JSON=./scripts/models.sample.json
npm run upsert-models
```

Le script calcule l'empreinte SHA-256 de chaque fichier et l'envoie avec les métadonnées.

## Feuille de route

- [x] API, authentification et catalogue de modèles
- [x] Téléchargement et vérification SHA-256 des modèles
- [x] Historique local des conversations
- [ ] Inférence locale sur l'appareil (llama.cpp)
- [ ] Choix du modèle selon la mémoire disponible du téléphone

## Licence

[MIT](LICENSE)
