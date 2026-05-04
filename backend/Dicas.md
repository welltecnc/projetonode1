1- Criar a pasta do Projeto
2- Criar uma pasta Backend e outra Frontend
3- Botão direito em cima de backend open integrated terminal
4- Botão direito em cima de frontend open integrated terminal
5- No terminal do backend touch index.js
6- No terminal do backend: npm install express
7- No terminal do backend: npm install nodemon
8- No package.json do backend verifica se esta assim:
{
  "scripts":{
    "server":"nodemon index.js"
  },
  "dependencies": {
    "express": "^5.2.1",
    "nodemon": "^3.1.14"
  }
}

