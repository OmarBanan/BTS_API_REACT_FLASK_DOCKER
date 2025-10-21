# Utilise Node.js 18 Alpine
FROM node:18-alpine

WORKDIR /app

# Copie uniquement les fichiers nécessaires d'abord
COPY package*.json ./

# Installe les dépendances
RUN npm install

# Copie le code source
COPY . .

# Expose le port du dev server Vite
EXPOSE 5173

# Lance le serveur React
CMD ["npm", "run", "dev"]
