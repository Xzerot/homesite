# CLAUDE.md — Contexte du projet mozinfr

## Présentation
Site web de présentation d'un client : parcours, activités, et hébergement de quelques applications.

## Stack technique

| Couche     | Technologie                     | Version  |
|------------|----------------------------------|----------|
| Frontend   | React + Vite                    | React 19 |
| Backend    | Django + Django REST Framework  | Django 5.2 / DRF 3.17 |
| Python     | Anaconda env `mozin_website`    | 3.13.2   |
| Node       | Node.js                         | 22.x     |
| BDD (dev)  | SQLite (fichier `backend/db.sqlite3`) | —   |

## Structure du projet

```
mozinfr/
├── backend/               # Django
│   ├── config/            # Package de configuration Django (settings, urls, wsgi, asgi)
│   ├── manage.py
│   └── requirements.txt
├── frontend/              # React + Vite
│   ├── src/
│   ├── public/
│   └── package.json
├── .gitignore
└── CLAUDE.md
```

## Lancer le projet en développement

### Backend Django
```bash
conda activate mozin_website
cd backend
python manage.py migrate
python manage.py runserver
# → http://localhost:8000
```

### Frontend React
```bash
cd frontend
npm run dev
# → http://localhost:5173
```

## Configuration notable

- **CORS** : le backend autorise les requêtes depuis `http://localhost:5173` (dev React)
- **Langue / Timezone** : `fr-fr` / `Europe/Paris`
- **DRF** : permission par défaut `IsAuthenticatedOrReadOnly`

## Conventions

- Les apps Django sont créées dans `backend/` : `python manage.py startapp <nom>`
- Les composants React vont dans `frontend/src/components/`
- Les appels API React → Django passent par `/api/`

## À faire / Roadmap

- [ ] Définir les sections du site (qui est le client, quelles activités ?)
- [ ] Créer les premières apps Django (ex: `pages`, `portfolio`)
- [ ] Configurer React Router pour la navigation
- [ ] Définir la charte graphique
- [ ] Déploiement (à définir)
