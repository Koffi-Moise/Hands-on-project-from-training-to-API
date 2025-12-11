
---

# Installation et Mise en Place

## Option 1 : Développement local avec uv

1. **Installer les dépendances :**

   ```bash
   uv sync
   ```

2. **Activer l’environnement virtuel :**

   ```bash
   source .venv/bin/activate
   # .venv\Scripts\activate (sur Windows)
   ```

3. **Démarrer le serveur FastAPI :**

   ```bash
   uvicorn app:app --reload --port 5000
   ```

4. **Utiliser le script de test** : Exécutez le script de test inclus pour vérifier que l’API fonctionne.

   ```bash
   python test.py
   ```

## Option 2 : Déploiement avec Docker

ASSUREZ-VOUS QUE DOCKER EST INSTALLÉ ET EN COURS D’EXÉCUTION SUR VOTRE SYSTÈME.

1. **Construire l’image Docker :**

   ```bash
   docker build -t iris-api .
   ```

2. **Exécuter le conteneur :**

   ```bash
   docker run -p 5000:80 iris-api
   ```

3. **Utiliser le script de test** : Exécutez le script de test inclus pour vérifier que l’API fonctionne.

   ```bash
   python test.py
   ```

## Réentraînement du Modèle

Pour réentraîner le modèle avec de nouvelles données ou des paramètres différents :

```bash
python train.py
```

Cela générera un nouveau fichier `iris_model.pkl` que l’API utilisera automatiquement. (Le versioning n’est pas encore implémenté/utilisé pour simplifier la simulation.)

**Note :** Vous devrez reconstruire l’image Docker en cas de réentraînement.
