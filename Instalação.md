# Instalação

   A ferramenta consiste em um cliente web e um servidor para o processamento das requisições e do log de eventos. Os softwares necessários para o funcionamento local são:

* [Docker](https://www.docker.com/) e [docker-compose](https://docs.docker.com/compose/install/)
* [node](https://nodejs.org/en/) >= 8.0.0

## Cliente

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

## Servidor

vá a pasta web/server/ e rode o build do servidor pelo Docker:

`cd web/server && docker-compose build server`

rode o servidor. Ele escuta por default na porta 8081.

`docker-compose up server`

# Configurações necessárias

* É preciso alterar o conteúdo das variáveis de ambiente no arquivo `.env` na pasta `web/`.
* para redirecionar a URL do client para o servidor é preciso alterar o `.env` na pasta `web/client`.

# Sobre o banco de dados

A aplicação utiliza o [mongo](https://docs.mongodb.com/manual/tutorial/getting-started/) como base de dados para armazenar os repositórios. Ao dar início no servidor o Docker automaticamente disponibiliza uma instância do mongo para a persistência. A imagem do mongo puxada é reutilizada a cada vez que o servidor for iniciado, garantindo a persistência dos commits. Como alternativa, é possível providenciar uma URI para um serviço do mongo em cloud como, por exemplo, o [atlas](https://www.mongodb.com/cloud/atlas). Para isso, forneça a variável `DB_URI` no `.env` com a uri para o serviço.

Para acessar a instância do mongo no Docker use (se a instância do servidor já estiver rodando): `docker-compose exec mongo mongo -u USERNAME -p PASSWORD --authenticationDatabase AUTH_DB`. Para mais informações ver a [documentação](https://docs.mongodb.com/manual/mongo/#mongodb-instance-with-authentication) para iniciar o shell do mongo.

Alternativamente, há como acessar a instância do mongo no Docker utilizando GUIs como, por exemplo, o [robomongo](https://robomongo.org/). Para isso, basta seguir as instruções de conexão da GUI escolhida e usar a porta padrão do mongo, 27017.