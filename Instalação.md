# Instalação

   A ferramenta consiste em um cliente web e um servidor para o processamento das requisições e do log de eventos. Os softwares necessários para o funcionamento local são:

* [Docker](https://www.docker.com/) e [docker-compose](https://docs.docker.com/compose/install/)
* [node](https://nodejs.org/en/) >= 8.0.0

## cliente

### com o yarn

vá a pasta web/client/ e instale as dependências do node:

`cd web/client/ && yarn install`

rode o client. Ele estará disponível na porta 8080 por default.

`yarn serve`

### com o npm

vá a pasta web/client/ e instale as dependências do node:

`cd web/client && npm install`

rode o client. Ele estará disponível na porta 8080 por default.

`npm run serve`

## servidor

vá a pasta web/server/ e rode o build do servidor pelo Docker:

`cd web/server && docker-compose build server`

rode o servidor. Ele escuta por default na porta 8081.

`docker-compose up`