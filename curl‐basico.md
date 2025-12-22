---
# CURL BASICO PARA NAO ESQUECER
---


### fazendo um get request - pegando o response body

curl localhost:5000

### no get padrão poderia usar o parametro abaixo, mas é opcional para o GET

curl -X GET localhost:5000

### fazendo um get request - pegando o response body e os response headers

curl -i localhost:5000

### fazendo um get request - pegando apenas o response headers

curl -I localhost:5000

### fazendo um POST

curl -X POST -d "variavel1=valor1%variavel2=valor2" localhost:5000

### fazendo um POST - enviando os dados em formato JSON

curl -d '{"option": "value", "something": "anothervalue"}' -H "Content-Type: application/json" -X POST https://exemplo.com/

### fazendo um POST - enviando os dados de um arquivo JSON no seu computador

curl -d "@my-file.json" -X POST https://exemplo.com/

### fazendo um PUT - funciona da mesma forma que o POST, apenas muda o verbo para PUT

curl -X PUT -d "variavel1=valor1%variavel2=valor2" localhost:5000
curl -d '{"option": "value", "something": "anothervalue"}' -H "Content-Type: application/json" -X PUT https://exemplo.com/
curl -d "@my-file.json" -X PUT https://exemplo.com/

### aplicando um redirecionamento

curl -L http://exemplo.com/

### armazenando o response num arquivo

curl -o file.html https://exemplo.com/

### armazenando o response num arquivo - Você também pode apenas salvar um arquivo pelo nome no servidor, usando a opção

curl -O https://exemplo.com/index.html

### usando autenticação http

curl -u user:pass https://exemplo.com/

### definindo um user-agent diferente = um user agente diz ao servidor qual cliente está fornecendo a requisição

por default o curl envia um user agente no formato curl/<version> : curl/7.54.0

```shell
curl --user-agent "my-user-agent" https://exmplo.com
```


### inspecionando todos os detalhes do response e request

```shell
curl --verbose -I https://exemplo.com/
```
