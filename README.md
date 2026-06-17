# 🇲🇦 Landing Page - Itinéraires Maroc avec Claude

Une landing page interactive pour créer et obtenir des propositions d'itinéraires au Maroc grâce à l'API Claude.

## 🎯 Fonctionnalités

- 📍 Formulaire pour proposer un itinéraire personnalisé
- 🤖 Suggestions créées automatiquement par Claude
- 🎨 Interface utilisateur moderne et responsive
- 🚀 Backend intégré avec Express.js
- 🔐 Clé API Claude sécurisée

## 📋 Structure du projet

```
.
├── public/                 # Fichiers statiques
│   └── index.html         # Landing page
├── src/
│   └── server.js          # Serveur Express
├── .env.example           # Variables d'environnement
├── package.json           # Dépendances
└── README.md
```

## 🚀 Installation

1. Clone le projet
2. Installe les dépendances :
   ```bash
   npm install
   ```

3. Crée un fichier `.env` basé sur `.env.example`
4. Ajoute ta clé API Claude

5. Lance le serveur :
   ```bash
   npm start
   ```

## 📝 Utilisation

- Accède à `http://localhost:3000`
- Remplis le formulaire avec tes préférences d'itinéraire
- Clique sur "Générer des suggestions"
- Reçois des propositions personnalisées créées par Claude

## 🔑 Variables d'environnement

```
CLAUDE_API_KEY=votre_clé_api_ici
PORT=3000
```

## 📚 Ressources

- [API Claude - Anthropic](https://console.anthropic.com/)
- [Express.js Documentation](https://expressjs.com/)
