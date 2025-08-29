# 🐝 Guide d'Utilisation de l'API Databeez

## 📋 Table des Matières
1. [Problème résolu](#problème-résolu)
2. [URLs correctes](#urls-correctes)
3. [Utilisation de Swagger](#utilisation-de-swagger)
4. [Tests des endpoints](#tests-des-endpoints)
5. [Dépannage](#dépannage)

## ✅ Problème Résolu

**Erreur initiale :** `404 Not Found` sur `/auth/register`

**Cause :** 
- Services Docker (PostgreSQL, Redis) non démarrés
- Application NestJS ne pouvait pas se connecter à la base de données
- Routes non enregistrées à cause de l'échec d'initialisation

**Solution appliquée :**
```bash
sudo docker-compose up -d
npm start
```

## 🔗 URLs Correctes

### ⚠️ **IMPORTANT : Utilisez TOUJOURS le préfixe `/api/v1`**

| Endpoint | URL Correcte | URL Incorrecte |
|----------|--------------|----------------|
| Inscription | `POST /api/v1/auth/register` | ❌ `POST /auth/register` |
| Connexion | `POST /api/v1/auth/login` | ❌ `POST /auth/login` |
| Santé API | `GET /api/v1/health` | ❌ `GET /health` |
| Utilisateurs | `GET /api/v1/users` | ❌ `GET /users` |

### 🌐 URLs de Base
- **API principale :** `http://localhost:3000/api/v1`
- **Documentation Swagger :** `http://localhost:3000/api`
- **Health check :** `http://localhost:3000/api/v1/health`

## 📚 Utilisation de Swagger

### 1. Accéder à Swagger
Ouvrez votre navigateur et allez sur : `http://localhost:3000/api`

### 2. Sélectionner le bon serveur
Dans Swagger, en haut à droite, sélectionnez :
- **Serveur de développement local** : `http://localhost:3000`

### 3. Tester les endpoints
- Cliquez sur l'endpoint souhaité
- Cliquez sur "Try it out"
- Remplissez les données
- Cliquez sur "Execute"

### 4. Exemple d'inscription via Swagger
```json
{
  "numeroTelephone": "+221782980108",
  "nom": "VotreNom",
  "prenom": "VotrePrenom",
  "email": "votre.email@example.com",
  "motDePasse": "MotDePasse123!",
  "role": "USER",
  "photoProfil": "string"
}
```

## 🧪 Tests des Endpoints

### Script de test automatique
```bash
./test-swagger-endpoints.sh
```

### Test manuel avec curl

#### 1. Test de santé
```bash
curl -X GET http://localhost:3000/api/v1/health
```

#### 2. Test d'inscription
```bash
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "numeroTelephone": "+221782980109",
    "nom": "Test",
    "prenom": "Curl",
    "email": "test.curl@example.com",
    "motDePasse": "MotDePasse123!",
    "role": "USER",
    "photoProfil": "string"
  }'
```

#### 3. Test de connexion
```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test.curl@example.com",
    "motDePasse": "MotDePasse123!"
  }'
```

## 🔧 Dépannage

### Problème : Erreur 404
**Solution :** Vérifiez que vous utilisez le bon préfixe `/api/v1`

### Problème : Erreur de connexion à la base de données
**Solution :** 
```bash
sudo docker-compose up -d
sudo docker ps  # Vérifier que les services sont actifs
```

### Problème : Application ne démarre pas
**Solution :**
```bash
# Arrêter l'application
pkill -f "node dist/main.js"

# Redémarrer
npm start
```

### Problème : Swagger affiche des erreurs
**Solution :**
1. Vérifiez que l'application est démarrée
2. Sélectionnez le bon serveur dans Swagger
3. Utilisez les URLs complètes avec `/api/v1`

## 📱 Exemples d'Intégration

### JavaScript/Fetch
```javascript
const response = await fetch('http://localhost:3000/api/v1/auth/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    numeroTelephone: "+221782980110",
    nom: "Nom",
    prenom: "Prenom",
    email: "email@example.com",
    motDePasse: "MotDePasse123!",
    role: "USER",
    photoProfil: "string"
  })
});

const data = await response.json();
console.log(data);
```

### Python/Requests
```python
import requests

response = requests.post(
    'http://localhost:3000/api/v1/auth/register',
    json={
        'numeroTelephone': '+221782980111',
        'nom': 'Nom',
        'prenom': 'Prenom',
        'email': 'email@example.com',
        'motDePasse': 'MotDePasse123!',
        'role': 'USER',
        'photoProfil': 'string'
    }
)

print(response.json())
```

## 🚀 Commandes Utiles

### Démarrer l'environnement complet
```bash
# Démarrer les services Docker
sudo docker-compose up -d

# Démarrer l'application
npm start
```

### Vérifier l'état des services
```bash
# Vérifier les conteneurs Docker
sudo docker ps

# Vérifier la santé de l'API
curl http://localhost:3000/api/v1/health
```

### Arrêter l'environnement
```bash
# Arrêter l'application
pkill -f "node dist/main.js"

# Arrêter les services Docker
sudo docker-compose down
```

## 📞 Support

Si vous rencontrez encore des problèmes :

1. **Vérifiez les logs de l'application** dans le terminal
2. **Vérifiez l'état des services Docker** : `sudo docker ps`
3. **Testez la connectivité** : `curl http://localhost:3000/api/v1/health`
4. **Consultez la documentation Swagger** : `http://localhost:3000/api`

---

**🎯 Rappel important :** Utilisez TOUJOURS le préfixe `/api/v1` dans vos requêtes ! 