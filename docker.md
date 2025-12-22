## Retirar o sudo para os comandos docker do usuario
sudo usermod -a -G docker usuario

## DOCKER - CONTAINER - COMANDOS

### listar os container ativos
docker ps

### listar todos os container ativos e inativos
docker ps -a

### cria e roda um container para uma imagem
docker run imagem

### rodando um container no modo iterativo
docker run -it imagem

### rodando um container para uma imagem de forma dettached - em background
docker run -d imagem

### modificando a porta do computador/host e da imagem
docker run -d -p PORTA_COMPUTADOR:PORTA_IMAGEM imagem 

OBS: A Aplicação dentro do docker/imagem tem que estar na mesma PORTA_IMAGEM
OBS: A chamada no browser do host fica : http://localhost:PORTA_COMPUTADOR

### colocando um nome ao container
docker run -d -p PORTA_COMPUTADOR:PORTA_IMAGEM --name nome_container imagem

OBS: cada vez que rodo um comando RUN é criado uma nova linha no 'docker ps' e 'docker ps -a'

### iniciando um container ja criado
docker start ID_CONTAINER_OU_NOME_CONTAINER

### iniciando um container de uma imagem no modo iterativo
docker start -i ID_CONTAINER ou NOME_CONTAINER

### parando um container
docker stop ID_CONTAINER_OU_NOME_CONTAINER

### removendo um container
docker rm nome_container_ou_id_container

### executar comando em um container rodando
docker exec nome_container COMANDO
Ex : docker exec nome_container ls

### entrar no modo iterativo em um container já rodando - entrando no terminal como root 
docker exec -it nome_container_node /bin/bash

### entrar no modo iterativo em um container já rodando - entrando no terminal rodando o node
docker exec -it nome_container_node node

### Executa o comando whoami dentro do container para verificar qual usuário está conectado.
docker exec -u 0 -it 2f92e332b379 whoami

### Executar varios comandos concatenados
docker exec nome_container bash -c 'ls; cd home; echo "comandos docker sao legais"'

### entrar em um diretorio especifico
docker exec -w diretorio nome_container comandos
Ex:
docker exec -w '/home' goofy_archimedes bash -c 'echo "eu estou em : `pwd`"; echo "\n poxa vida que legal!!!"; ls -la' 

### exibindo help - lista todos os subcomandos e argumentos de um comando docker 
docker run --help

### removendo um container quando para-lo apos sua execucao
docker run --rm nome_container

Ex:

docker run --rm -d -p 80:3000 --name rcontainer1 minhaimagem 

- vai executar a minha imagem exibindo a porta 3000 na porta 80 do host,  
- porém quando der um 'docker stop rcontainer1' o container sera removido automaticamente e nao vai parar na lista de 'docker ps -a'


### copiar arquivos entre containers 

- copiar arquivo de um diretorio para o container 
- copiar arquivo do container para um diretorio 
- logo a origem e o destino tem q ser um container ativo

docker cp origem destino

Ex:

docker run --rm -d -p 5000:3000 --name cont1 minhaimagem  #### working dir /app

docker cp cont1:/app/app.js copia/app.js

docker stop cont1

### verificando informações de processamento do container
docker top nome_ou_id_contaianer

### inspecionando o container 

- dessa maneira conseguimos verificar como o container está configurado

docker inspect nome_ou_id_contaianer

### verificar os processos que estão sendo usados em um container 

- temos acesso ao processamento e memoria gasta pelo container

docker stats

### fazer o login em uma conta criada no https://hub.docker.com 

**dessa forma conseguimos enviar nossas próprias imagens para o hub**

docker login

### remover a conexão entre nossa máquina e o hub
docker logout

## DOCKER - IMAGEM - comandos

### listar as imagens
docker images

### baixar imagem sem instalar um container
docker pull imagem

### remover uma ou mais imagens
docker rmi imagem

### remover uma ou mais imagens 

- se o container estiver usando a imagem entao devemos forçar a exclusao, assim vai parar o container e removera imagem

docker rmi -f imagem

### construir uma imagem de um dockerfile
docker build .

### alterando o nome de imagens = tags = versão da imagem

docker tag ID_IMAGEM_Q_DESEJO_COLOCAR_NOME NOME_IMAGEM

docker tag ID_IMAGEM_Q_DESEJO_COLOCAR_NOME NOME_IMAGEM:TAG_IMAGEM

### criando o nome da imagem na build
docker build -t nome:tag .

### removendo images, containers e networks que nao estao sendo utilizados
docker system prune

### para enviar uma imagem nossa ao docker hub é necessário executar o comando:
docker push **imagem**

Obs : eh necessário 3 coisas:

1. criar um repositório no site do hub
2. estar autenticado [docker login]
3. construir a imagem tageando o nome do repositorio: docker build -t repositorio/imagem .

Ex: docker push repositorio/tag

### atualizando a aplicacao, gerando a imagem e enviando ao hub
1. mudar o workingdir por exemplo
2. docker build repositorio/imagem:tag .
3. docker login
4. docker push repositorio/imagem:tag

Obs: desde que o repositorio seja PUBLICO nao preciso estar LOGADO para BAIXAR - **docker pull**


## DOCKER - IMAGEM - DOCKERFILE

### FROM
primeiro comando do Dockerfile, instancia uma base, de onde sera montada a imagem

### FROM IMAGEM

### FROM IMAGEM:TAG

### WORKDIR diretorio
eh o diretorio de trabalho que sera movidos os arquivos

### RUN
roda comandos da imagem, dentro da imagem

RUN echo 'alguma coisa'
RUN npm install -g

### COPY
copia arquivos e pastas da pasta atual para a imagem, para o workdir

COPY *json .  # copiando todos os arquivos json para o workdir

COPY . . #copia todos os arquivos para workdir

### EXPOSE porta_imagem
expoe uma porta, normalmente da aplicação, que sera usada para criar a imagem
OBS : na criacao do container deve mapear essa porta: '-p porta_computador:porta_imagem'

### CMD 

similar a RUN, porem usa o recurso de listas e eh usado para rodar aplicacoes externas a imagem, passando parametros via lista

CMD ['node','app.js']



## DOCKER VOLUMES

### listar todos os volumes
docker volume ls      


- **Exemplo**

---

FROM php:8-apache
WORKDIR /var/www/html/
COPY . . 
EXPOSE 80
RUN chown -R www-data:www-data /var/www

---

### problema containers 
  - ao criar um container, parar e inciar a persistência funciona
  - mas se eu remover o container e criar outro --> vai dar pau

---

### volumes anonimos 

- só funciona para container - não persiste os dados se o container for parado

docker run  -v /data

ex:
docker run -d -v /data -p 80:80 --name phpmessages_container phpmessager 
docker run -d -p 80:80 --name phpmessages_container --rm -v /data phpmessager 

obs : /data é o diretorio que contem o volume anonimo
      este container estara atrelado a um volume anonimo
      
      
### volumes nomeados
docker run -v nome_volume:/pasta

obs : a pasta tem que estar atrelada ao WORKDIR

ex: para o Dockerfile acima:

docker run -d -p 80:80 --name phpmessages_container --rm -v phpvolume:/var/www/html/messages phpmessager 
      
bind mount 
    = também é um volume; porém ele fica em um diretorio que nós especificamos
    = entao nao criamos um volume e sim : apontamos para um diretorio
    = comando : docker run /dir/data:/data
    = /dir/data eh o diretorio em nosso computador, e sera o volume desse container
    
    => rodar como sudo no linux ou dar privilegio na pasta que vai ficar o volume 'chmod 777 pasta'
    
    docker run -d -p 80:80 --name phpmessages_container --rm -v `pwd`/messages:/var/www/html/messages phpmessages

bind mount - atualização em tempo real
docker run -d -p 80:80 --name phpmessages_container --rm -v `pwd`:/var/www/html phpmessages

### docker volume

  create      Create a volume
  inspect     Display detailed information on one or more volumes
  ls          List volumes
  prune       Remove all unused local volumes
  rm          Remove one or more volumes

volume só para leitura   
docker run -v volume:/data:ro    

obs :ro = ready only

docker run -d -p 80:80 --name phpmessages_cont --rm -v volume1:/var/www/html:ro phpmessages

## Docker network

- usado para gerenciar conexões entre container e outras plataformas
 - redes, tal qual volumes, são criados separados
 - existem drivers de rede
 - uma rede deixa uma conexão muito mais simples entre containers
 - tipos de conexão : 
   - externa         : conexão de um API com um servidor remoto
   - com o host      : conexão com a máquina que está executando o docker
   - entre containers: conexão através de um driver bridge que permite a comunicação entre 2 ou mais containers
 - tipos de rede ou drivers:
   - bridge  : o mais comum e o default do docker, utilizado quando containers precisam se conectar - na maioria das vezes optamos por esse drive
   - host    : permite a conexão com a máquina que está hosteando/provendo o docker
   - macvlan : permite a conexão a um container por um MAC address
   - none    : remove todas sa conexões de rede de um container
   - plugins : permite extensões de terceiros para criar outras redes


### listando redes
docker network ls

### criando uma rede - tipo bridge
docker network create nome_da_rede
docker network create -d tipo_de_driver nome_da_rede

### removendo uma ou mais redes
docker network rm rede1 rede2 ...

### removendo redes não usadas
docker network prune

conexao mysql usando o host é feito automaticamente, **praticamente**, pelo comando de configuração na aplicação
app.config["MYSQL_HOST"] = "host.docker.internal"

ou seja o comando acima automaticamente cria uma rede **host** 

aí só preciso subir uma máquina, a da imagem que contem a aplicação e ela se comunicará com o banco de dados local

### conexão entre containers

- aqui 2 imagens distintas, rodando em containers separados vão se comunicar
- vamos precisar de uma rede **bridge**
- agora nosso container da aplicação vai inserir os dados em outro container rodando o banco de dados

[mysql]
docker build -t mysqlnetworkapi .
docker run -d -p 3306:3306 --name mysql_api_container --rm --network flasknetwork -e MYSQL_ALLOW_EMPTY_PASSWORD=True mysqlnetworkapi

[flask]
docker build -t flasknetworkapi .
docker run -d -p 5000:5000 --name flask_api_container --rm --network flasknetwork flasknetworkapi

-e define uma variavel de ambiente MYSQL_ALLOW_EMPTY_PASSWORD=True ;; permite inicializar o banco sem passar um password
--network flasknetwork ;; usa uma rede bridge criada com o nome flasknetwork para nosssos propositos

### conectando manualmente um container a uma rede
docker network connect rede container

### inspecionando redes
docker network inspect rede


## Docker compose

### subindo um arquivo yaml do compose [docker-compose.yaml]
docker compose up

### subindo um arquivo yaml do compose no modo dettached ou em background
docker compose up -d

### parando o docker compose
docker compose down

## Orquestração

### Definição orquestração
Orquestração é o ato de conseguir gerenciar e escalar os containers da nossa aplicação

Temos um serviço que rege sobre outros serviços, verificando se os mesmos estão funcionando como deveriam

Desta forma conseguimos garantir uma aplicação saudável e também que esteja sempre disponível

Alguns serviços: Docker Swarm, Kubernetes e Apache Mesos

### Definição docker swarm

Uma ferramenta do Docker para orquestrar containers

Podendo escalar horizontalmente nossos projetos de maneira simples

A facilidade do Swarm para outros orquestradores é que todos os comandos são muito semelhantes ao do Docker

### Conceitos fundamentais swarm

Nodes: é uma instância (máquina) que participa do Swarm;
Manager Node: Node que gerencia os demais Nodes;
Worker Node: Nodes que trabalham em função do Manager;
Service: Um conjunto de Tasks que o Manager Node manda o Work Node executar;
Task: comandos que são executados nos Nodes

### maneiras de executar o swarm

Para exemplificar corretamente o Swarm vamos precisar de Nodes, ou seja, mais máquinas;

Então temos duas soluções:

AWS, criar a conta e rodar alguns servidores (precisa de cartão de crédito, mas é gratuito);

Docker Labs, gratuito também, roda no navegador, porém expira a cada 4 horas;

## Swarm comandos

### iniciando swarm
docker swarm init

Em alguns casos precisamos declarar o IP do servidor com a flag: --advertise-addr

Isso fará com que a instância/máquina vire um Node;

E também transforma o Node em um Manager

### listando nodes ativos

docker node ls

### adicionando novos nodes

docker swarm join --token <TOKEN> <IP>:<PORTA>

Desta forma duas máquinas estarão conectadas;

Esta nova máquina entra na hierarquia como Worker;

Todas as ações (Tasks) utilizadas na Manager, serão replicadas em Nodes que foram adicionados com join;

### subindo um novo serviço

docker service create --name <nome> <imagem>

Desta forma teremos um container novo sendo adicionado ao nosso Manager;

E este serviço estará sendo gerenciado pelo Swarm;

Podemos testar com o nginx, liberando a porta 80 o container já pode ser acessado;


### listando serviços

docker service ls

Desta maneira todos os serviços que iniciamos serão exibidos;
Algumas informações importantes sobre eles estão na tabela: nome, replicas, imagem, porta;

### removendo serviços

docker service rm <nome>

### aumentando o número de replicas

docker service create --name <NOME> --replicas <NUMERO> <IMAGEM>

Desta maneira uma task será emitida, replicando este serviço nos Workers;

Agora iniciamos de fato a orquestração;

Podemos checar o status com: docker service ls

### removendo um node forçadamente

docker node rm <NOME> -f

### checar token do swarm
docker swarm join-token manager

As vezes vamos precisar checar o token do Swarm, para dar join em alguma outra instância futuramente;

Desta forma recebemos o token pelo terminal;

### checando o swram
docker info

### removendo/parando instancia do swarm

docker swarm leave

A partir deste momento, a instância não é contada mais como um Node para o Swarm

### removendo um node

docker node rm <ID>

Desta forma a instância não será considerada mais um Node, saindo do Swarm;

O container continuará rodando na instância;

Precisamos utilizar o -f

### inspecionando serviços

docker service inspect <ID>

### vendo quais serviços um container rodou

docker service ps <ID>

Receberemos uma lista de containers que estão rodando e também dos que já receberam baixa;

### rodando composer com swarm

docker stack deploy -c <ARQUIVO.YAML> <NOME>

Teremos então o arquivo compose sendo executado;

Porém agora estamos em modo swarm e podemos utilizar os Nodes como réplicas

### aumentando as replicas do Stack

docker service scale <NOME>=<REPLICAS>

### fazer os serviços não mais receberem ordens do manager ou tasks

docker node update --availability drain <ID>

O status de drain, é o que não recebe tasks;

Podemos voltar para active, e ele volta ao normal

### atualizando configurações do nosso node

docker service update --image <IMAGEM> <SERVICO>

Desta forma apenas os nodes que estão com o status active receberão atualizações

### criando uma rede para swarm

docker network create 

A conexão entre instâncias usa um driver diferente, o overlay

E depois ao criar um service adicionar a flag --network <REDE> para inserir as instâncias na nossa nova rede

### conectar um serviço a uma rede

docker service update --network <REDE> <NOME>

## Kubernates comandos

### verificar a versão do kubernates
kubectl version

### verificar a versão do minikube
minikube version

### apresentar a dashboard
minikube dashboard

### obter apenas a url
minikube dashboard --url

### iniciar o kubernates para um driver do tipo docker 
minikube start --driver=docker

outros tipos de driver : hiper-v, virtualbox, e docker

### parar o minikube
minikube stop 


### criando nosso deployment : aula 159 e 160

kubectl create deployment <NOME> --image=<IMAGEM>

antes de dar um create temos que

1. criar um projeto e verificar se está rodando
2. criar o Dockerfile
3. docker build -t usuario/nometag .
4. docker run -d -p 5000:5000 --name nome_do_container nome_da_imagem --rm  usuario/nometag 
5. docker login 
   -> esse passo é obrigatório
   -> deve enviar essa imagem para o docker hub
   -> criar a conta no docker hub e fazer o processo de autenticação
5. docker push usuario/nometag

### checando desployments

#### verificar o Deployment vamos utilizar

kubectl get deployments

#### receber mais detalhes deles

kubectl describe deployments

Desta forma conseguimos saber se o projeto está de fato rodando e também o que está rodando nele

### verificar os Pods utilizamos

kubectl get pods

### pegando mais detalhes dos pods

kubectl describe pods

Os Pods são componentes muito importantes também, onde os containers realmente são executados;

Recebemos o status dos Pods que estão ligados e também informações importantes sobre eles;

### verificar como o Kubernetes está configurado

kubectl config view

### criando services

as aplicações kubernates não tem acesso ao mundo externo

para fazer isso criamos os services, que possibilita expor os Pods

isso acontece porque os pods sao criados para serem destruidos = perdem tudo, os dados são efêmeros, não são guardados

Logo os Services são entidades separadas dos pods, que expoem eles a uma rede

Para criar services usamos o comando:

kubectl expose deployment <NOME> --type=<TIPO> --port=<PORT>

o tipo de service -> ha vários tipos, porem o mais comum é o LoadBalancer

### gerando um IP para o service

minikube service <NOME>

dessa forma o IP aparece no terminal e também uma aba no navegador é aberta

### detalhes dos serviços

quais serviços rodando

kubectl get services

mais detalhes do serviço rodando

kubectl describe services/<NOME>
 
### escalando a aplicação - replicar a aplicação

kubectl scale deployment/<NOME> --replicas=<NUMERO_REPLICAS>

### verificando o numero de replicas

kubectl get rs

### diminuindo o numero de replicas

técnica utilizada para diminuir o numero de pods : scale down

o comando eh o mesmo que aumentar, porem aqui colocamos menos replicas, e o kubernates faz o resto

kubectl scale deployments/<NOME> --replicas=<NUMERO>

### atualizando imagem do projeto

kubectl set image deployment/<NOME> <NOME_CONTAINER>=<NOVA_IMAGEM>

passo 1. atualizar a imagem
passo 2. docker build -t usuario/nome-da-imagem:2 .

o :2 porque eh a 2a versao da imagem original

passo 3. docker push usuario/nome-da-imagem:2
passo 4. olhar o nome do container no minikube dashboard
passo 5. kubectl set image deployment/<NOME> nome_container=usuario/nome-da-imagem:2 

### desfazer alteração do projeto

comando para verificar se uma alteração está acontecendo

kubectl rollout status deployment/<NOME>

com esse comando acima e com o kubectl get pods podemos identificar problemas

para voltar a alteração usamos o comando

kubectl rollout undo deployment/<NOME>

### deletando services

kubectl delete service <NOME>

Desta maneira nossos Pods não terão mais a conexão externa;

Ou seja, não poderemos mais acessar eles;

### deletando deployments
 
kubectl delete deploymnet <NOME>

Desta maneira o container não estará mais rodando, pois paramos os Pods;

Assim precisaremos criar um deployment novamente com a mesma ou outra imagem, para acessar algum projeto;

### modo declarativo

Até agora utilizamos o modo imperativo, que é quando iniciamos a aplicação com comandos;

O modo declarativo é guiado por um arquivo, semelhante ao Docker Compose;

Desta maneira tornamos nossas configurações mais simples e centralizamos tudo em um comando;

Também escrevemos em YAML o arquivo de Kubernetes;

### Chaves mais utilizadas

apiVersion: versão utilizada da ferramenta;

kind: tipo do arquivo (Deployment, Service);

metadata: descrever algum objeto, inserindo chaves como name;

replicas: número de réplicas de Nodes/Pods;

containers: definir as especificações de containers como: nome e imagem;

### criando nosso arquivo modo declarivo

flask.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
   name: flask-app-deployment
spec:
   replicas: 4
   selector:
     matchLabels:
          app: flask-app
   templates:
     metadata:
       labels:
          app: flask-app
     spec:
       containers: 
          - name: flask
          image: paulojunior/flask-kub-projetos:2
          
### rodando arquivo de deployment

kubectl apply -f arquivo_deployment_yaml               

kubectl apply -f flask.yaml

### parando o deployment

kubectl delete -f <arquivo>

### criando o arquivo de service

flask-service.yaml

apiVersion: v1
kind: Service
metadata:
   name: flask-service
spec:
   selector:
     app: flask-app 
   ports:
     - protocol: 'TCP'
     port: 5000
     targetPort: 5000
   type: LoadBalancer   

### iniciando o service

passo 1. kubectl apply -f arquivo_service_yaml

para ver se foi criado : kubectl get services

assim o serviço ficará disponivel

passo 2. minikube service <nome>

para gerar o IP de acesso      


### parando o service = o serviço nao ficara mais disponivel

kubectl delete -f <arquivo>

### atualizando o projeto

1. criar uma nova versao da imagem
2. docker build com a tag nova
3. docker push para o hub
4. alterar o arquivo deployment com a nova tag
5. rodar o kubectl apply -f arquivo_deployment novamente

### unindo arquivos

unindo deployment e service num projeto

separação das seções no arquivo com ---

1. deletar o pod e o serviço
2. não pode ter pods rodando
3. criar novo arquivo flask-projeto.yaml

---
apiVersion: apps/v1
kind: Deployment
metadata:
   name: flask-app-deployment
spec:
   replicas: 4
   selector:
     matchLabels:
          app: flask-app
   templates:
     metadata:
       labels:
          app: flask-app
     spec:
       containers: 
          - name: flask
          image: paulojunior/flask-kub-projetos:2
---
apiVersion: v1
kind: Service
metadata:
   name: flask-service
spec:
   selector:
     app: flask-app 
   ports:
     - protocol: 'TCP'
     port: 5000
     targetPort: 5000
   type: LoadBalancer   

4. kubectl apply -f flask-project.yaml

## exportando imagens e containers

### hub

docker login

docker build -t my-account/my-image:latest .

docker push my-account/my-image:latest

### arquivos tar

docker save my-image:latest > my-image.tar

docker load < my-image.tar

### containers

docker export my-container > my-container.tar

docker import my-container.tar my-image:latest
