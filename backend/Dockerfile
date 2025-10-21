# Utilise l'image Python 3.11 légère
FROM python:3.11-alpine

# Définit le dossier de travail
WORKDIR /app

# Installe les dépendances système nécessaires à psycopg2 et cryptography
RUN apk add --no-cache gcc musl-dev libffi-dev openssl-dev python3-dev postgresql-dev

# Copie le fichier requirements.txt
COPY requirements.txt .

# Installe les dépendances Python
RUN pip install --no-cache-dir -r requirements.txt

# Copie le reste du code
COPY . .

# Expose le port Flask
EXPOSE 5000

# Démarre le serveur Flask
CMD ["python", "app.py"]
