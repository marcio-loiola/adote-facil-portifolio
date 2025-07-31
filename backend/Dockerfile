FROM node:20-alpine

RUN apk add --no-cache openssl

WORKDIR /app

#INDUZINDO ERRO AQUI: Falha no comando de cópia no package.json
COPY package.json package-lock.json ./

# INDUZINDO ERRO AQUI: Comando 'npm instal' está errado
RUN npm install

COPY . .

RUN npm run generate

RUN npm run test

RUN npm run build

EXPOSE 8080

CMD ["npm", "start"]
