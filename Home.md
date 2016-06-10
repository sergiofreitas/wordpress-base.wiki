## Fluxo de trabalho ideal ##

Dev baixa wordpress-base e executa comando para instalar todos os requisitos

`$ npm install `

Dev inicia o projeto, dando o nome do projeto

`$ gulp init`

Adiciona o projeto no gitlab

`git remote add origin <path> && git push -u origin master`



# comandos do Gulp #

## init ##
  - move o tema para o nome correspondente
  - executa o comando init:env
  - executa o comando init:git


## init:env ##
  - gera arquivo .env


## init:git ##
  - remove o .git antigo
  - cria um novo repositorio .git
  - adiciona todos os arquivos
  - commita com mensagem padrao (init git project)


## watch ##
  - pega os caminhos no arquivo paths.js
  - executa os assets (sass, js, images)


## build ##
  - prepara os assets para producao


## clean ##
  - limpa os arquivos de producao





## Fluxo de trabalho com Docker ##

Dev inicia a maquina

`docker-compose up`

  - a maquina vai baixar o apache, mysql e requisitos
  - a maquina vai executar o comando `composer install`
  - o mysql vai importar, se houver, o database.sql do diretorio seed
  - o docker vai unzipar o uploads.zip e mover para code/web/app/uploads
