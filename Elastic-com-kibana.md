### -----------------Seção 1 : Introdução ----------------

docker network create elastic

docker pull docker.elastic.co/elasticsearch/elasticsearch:7.5.2

docker run --name es-node01 --net elastic -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" 

docker.elastic.co/elasticsearch/elasticsearch:7.5.2

docker pull docker.elastic.co/kibana/kibana:7.5.2

#### não funciona - tentar o tutorial https://www.elastic.co/guide/en/kibana/current/docker.html
docker run --name kib-01 --net elastic -p 5601:5601 docker.elastic.co/kibana/kibana:7.5.2

------ Exemplo Shakespeare -------

wget http://media.sundog-soft.com/es7/shakespeare_7.0.json

wget http://media.sundog-soft.com/es7/shakes-mapping.json

## criando o indice
curl -H 'Content-Type: application/json' -XPUT localhost:9200/shakespeare --data-binary @shakes-mapping.json

## inserindo os dados
curl -H 'Content-Type: application/json' -XPOST 'localhost:9200/shakespeare/_bulk?pretty' --data-binary @shakespeare_7.0.json

## consultando o texto classico
curl -H 'Content-Type: application/json' -XGET 'localhost:9200/shakespeare/_search?pretty' -d '{"query": {"match_phrase": {"text_entry": "to be or not to be"}}}'

## consultando via _id
curl -H 'Content-Type: application/json' -XGET 'localhost:9200/shakespeare/_search?pretty' -d '{"query": {"match_phrase": {"_id": "11335"}}}'

---

### ------------Secao 2 : Mappings e Indexing-------------

**Filmes**

wget https://files.grouplens.org/datasets/movielens/ml-latest-small.zip


## criando um indice
curl -H 'Content-Type: application/json' -XPUT localhost:9200/movies -d '
{"mappings": {
        "properties":{
                        "year":{
                                "type":"date"}}}}'
                            
## verificando se o indice foi criado com sucesso                                
curl -XGET localhost:9200/movies

curl -XGET localhost:9200/movies/_mapping

## incluindo um filme
curl -H 'Content-Type: application/json' -XPOST localhost:9200/movies/_doc/109487 -d '{"genre": ["IMAX","Sci-FI"], 
"title": "Interestelar", "year": 2014}'

## buscando o filme incluido
curl -XGET localhost:9200/movies/_search?pretty                                
                             
## baixando o json para incluir em serie
wget http://media.sundog-soft.com/es7/movies.json

## inserindo em serie = comando

curl -H 'Content-Type: application/json' -XPUT localhost:9200/_bulk -d '
{ "create" : { "_index" : "movies", "_id" : "135569" } }
{ "id": "135569", "title" : "Star Trek Beyond", "year":2016 , "genre":["Action", "Adventure", "Sci-Fi"] }
{ "create" : { "_index" : "movies", "_id" : "122886" } }
{ "id": "122886", "title" : "Star Wars: Episode VII - The Force Awakens", "year":2015 , "genre":["Action", "Adventure", "Fantasy", "Sci-Fi", "IMAX"] }'

repare no json os termos obrigatorios:


1. entre um registro e outro nao ha virgula para separar
2. no endereco localhost:9200 nao precisa especificar o indice, ao inves disso o indice coloca no json na chave _index
3. o id obrigatorio tambem esta dentro do json _id
4. eh necessario colocar a sessao 'create' para informar ao elastic que o proximo json '{}' sera o registro a ser alocado na base

## inserindo em serie usando o arquivo json 
curl -H 'Content-Type: application/json' -XPUT localhost:9200/_bulk?pretty --data-binary @movies.json

## atualizando o documento
curl -H 'Content-Type: application/json' -XPUT localhost:9200/movies/_doc/109487 -d '{"genre": ["IMAX","Sci-FI"], 
"title": "Interestelar foo", "year": 2014}'

## atualizacao parcial
curl -H 'Content-Type: application/json' -XPOST localhost:9200/movies/_doc/109487/_update -d '{"doc":{"title":"Interstellar"}}'

## consulta pelo id mas usando o type _doc
curl GET localhost:9200/movies/_doc/109487?pretty
 
## busca simples por um documento
curl -XGET localhost:9200/movies/_search?q=Dark

## excluir um documento
curl -XDELETE localhost:9200/movies/_doc/58559

## atualização com controle de concorreencia = se seq_no = 7 e se primary_term = 1
### so vai dar certo esse comando a primeira vez, mantendo o sistema de concorrencia integro

curl -H 'Content-Type: application/json' -XPUT "localhost:9200/movies/_doc/109487?if_seq_no=7&if_primary_term=1" -d '{
"genre": ["IMAX","Sci-FI"], 
"title": "Interestelar foo", 
"year": 2014
}'


## concorrencia - atualizando fazendo com que o elastic calcule automaticamene a proxima versao
curl -H 'Content-Type: application/json' -XPOST localhost:9200/movies/_doc/109487/_update?retry_on_conflict=5 -d '{"doc":{"title":"Interstellar"}}'

## consulta analyser

curl -H 'Content-Type: application/json' -XGET localhost:9200/movies/_search?pretty -d '{
"query": {
"match": {
"title": "Star Trek"
}}}'

curl -H 'Content-Type: application/json' -XGET localhost:9200/movies/_search?pretty -d '
{
"query": {
"match_phrase": {
"genre": "sci"
}}}'

## corrigindo o indice para fazer buscar por trechos e não apenas por palavras

### passo 1 excluir o indice
curl -XDELETE localhost:9200/movies

### passo 2 recriar o indice
curl -H 'Content-Type: application/json' -XPUT localhost:9200/movies -d '{
"mappings": {
"properties": {
"id": {"type": "integer"},
"year": {"type": "date"},
"genre": {"type": "keyword"},
"title": {"type": "text", "analyser": "english"}}}}'

note o tipo keyword para pegar o texto exato
e o analyser em english [nao funcionou isso]

  Se precisar uma busca exata use o type: keyword
  Se precisar de uma busca parcial use type: text

### reindexando os dados
curl -H 'Content-Type: application/json' -XPUT localhost:9200/_bulk?pretty --data-binary @movies.json

## mapeamento - criando um relacionamento pai e filho entre indices
curl -H 'Content-Type: application/json' -XPUT localhost:9200/series -d '{
"mappings": {
"properties": {
"film_to_franchise": {
"type": "join",
"relations": {"franchise": "film"}}}}}'

wget http://media.sundog-soft.com/es7/series.json

curl -H 'Content-Type: application/json' -XPUT localhost:9200/_bulk?pretty --data-binary @series.json

### consulta qual filme esta associado a franquia
curl -H 'Content-Type: application/json' -XGET localhost:9200/series/_search?pretty -d ' {
"query": {
"has_parent": {"parent_type": "franchise",
"query": {
"match": {
"title": "Star Wars"
}}}}}'

#### principal objetivo aqui é ter o relacionamento e facilitar a consulta

### consulta qual franquia o filme esta associado
curl -H 'Content-Type: application/json' -XGET localhost:9200/series/_search?pretty -d ' {
"query": {
"has_child": {"type": "film",
"query": {
"match": {
"title": "The Force Awakens"
}}}}}'

## Flatenned data type - scripts - buscando explorar e solucionar o mappings explosion

* mappings = metadados
   - explicito
   - dinamico - nesse caso pode ocasionar o mapping explosion
* lembrando que o mapping é o schema de um documento
* 1 cluster = vários nós
* quando o elasticsearch falha por problema de campos isso se chama mapping explosion ou explosão de mapeamento
* para evitar a explosão de mapeamento o ES criou o flattened data type = mapeia todo o objeto incluindo os campos internos/aninhados com um unico campo
  - resultado os campos alinhados nao aparecem no flattened, porem os campos existem
* problema de usar o flattened é que só aceita busca por campo exato (keyword)  

####    1.
     
    curl -H 'Content-Type: application/json' -XPUT "http://127.0.0.1:9200/demo-default/_doc/1" -d'{
      "message": "[5592:1:0309/123054.737712:ERROR:child_process_sandbox_support_impl_linux.cc(79)] FontService unique font name matching request did not receive a response.",
      "fileset": {
        "name": "syslog"
      },
      "process": {
        "name": "org.gnome.Shell.desktop",
        "pid": 3383
      },
      "@timestamp": "2020-03-09T18:00:54.000+05:30",
      "host": {
        "hostname": "bionic",
        "name": "bionic"
      }
    }'
     
     
####    2.
     
    curl -H 'Content-Type: application/json' -XGET "http://127.0.0.1:9200/demo-default/_mapping?pretty=true"
     
####    3.
     
    curl -H 'Content-Type: application/json' -XGET "http://127.0.0.1:9200/_cluster/state?pretty=true" >> es-cluster-state.json
     
####    4.
     
    curl -H 'Content-Type: application/json' -XPUT "http://127.0.0.1:9200/demo-flattened"
     
####    5. criando o campo flattened
     
    curl -H 'Content-Type: application/json' -XPUT "http://127.0.0.1:9200/demo-flattened/_mapping" -d'{
      "properties": {
        "host": {
          "type": "flattened"
        }
      }
    }'
     
####    6.
     
    curl -H 'Content-Type: application/json' -XPUT "http://127.0.0.1:9200/demo-flattened/_doc/1" -d'{
      "message": "[5592:1:0309/123054.737712:ERROR:child_process_sandbox_support_impl_linux.cc(79)] FontService unique font name matching request did not receive a response.",
      "fileset": {
        "name": "syslog"
      },
      "process": {
        "name": "org.gnome.Shell.desktop",
        "pid": 3383
      },
      "@timestamp": "2020-03-09T18:00:54.000+05:30",
      "host": {
        "hostname": "bionic",
        "name": "bionic"
      }
    }'
     
####    7.
     
    curl -H 'Content-Type: application/json' -XGET "http://127.0.0.1:9200/demo-flattened/_mapping?pretty=true"
     
####    8. adicionando mais campos alinhados ao ES
     
    curl -H 'Content-Type: application/json' -XPOST "http://127.0.0.1:9200/demo-flattened/_update/1" -d'{
        "doc" : {
            "host" : {
              "osVersion": "Bionic Beaver",
              "osArchitecture":"x86_64"
            }
        }
    }'
     
####    9.
     
    curl -H 'Content-Type: application/json' -XGET "http://127.0.0.1:9200/demo-flattened/_search?pretty=true" -d'{
      "query": {
        "term": {
          "host": "Bionic Beaver"
        }
      }
    }'
     
####    10.
     
    curl -H 'Content-Type: application/json' -XGET "http://127.0.0.1:9200/demo-flattened/_search?pretty=true" -d'{
      "query": {
        "term": {
          "host.osVersion": "Bionic Beaver"
        }
      }
    }'
     
    11.
     
    curl -XGET "http://127.0.0.1:9200/demo-flattened/_search?pretty=true" -d'{
      "query": {
        "term": {
          "host.osVersion": "Beaver"
        }
      }
    }'
    
## Mappings Exception

### scripts

####    1.
    curl --request PUT 'http://localhost:9200/microservice-logs' \
    --data-raw '{
       "mappings": {
           "properties": {
               "timestamp": { "type": "date"  },
               "service": { "type": "keyword" },
               "host_ip": { "type": "ip" },
               "port": { "type": "integer" },
               "message": { "type": "text" }
           }
       }
    }'
     
     
     
####    2.
     
    {"timestamp": "2020-04-11T12:34:56.789Z", "service": "ABC", "host_ip": "10.0.2.15", "port": 12345, "message": "Started!" }
     
     
####    3.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
    --data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "XYZ", "host_ip": "10.0.2.15", "port": "15000", "message": "Hello!" }'
     
     
####    4.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
    --data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "XYZ", "host_ip": "10.0.2.15", "port": "NONE", "message": "I am not well!" }'
     
     
     
####    5.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_close'
     
    curl --location --request PUT 'http://localhost:9200/microservice-logs/_settings' \
    --data-raw '{
       "index.mapping.ignore_malformed": true
    }'
     
    curl --request POST 'http://localhost:9200/microservice-logs/_open'
     
####    6.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
    --data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "XYZ", "host_ip": "10.0.2.15", "port": "NONE", "message": "I am not well!" }'
     
####    7.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
    --data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "ABC", "host_ip": "10.0.2.15", "port": 12345, "message": {"data": {"received":"here"}}}'
     
####    8.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
    --data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "ABC", "host_ip": "10.0.2.15", "port": 12345, "message": "Received...", "payload": {"data": {"received":"here"}}}'
     
     
    curl --request GET  'http://localhost:9200/microservice-logs/_mappings?pretty'
     
     
####    9.
     
    curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
    --data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "ABC", "host_ip": "10.0.2.15", "port": 12345, "message": "Received...", "payload": {"data": {"received": {"even": "more"}}}}'
     
     
    sudo apt-get install jq
     
     
####    10. O ES só aguenta 1000 campos, maior q isso dá exception
    thousandone_fields_json=$(echo {1..1001..1} | jq -Rn '( input | split(" ") ) as $nums | $nums[] | . as $key | [{key:($key|tostring),value:($key|tonumber)}] | from_entries' | jq -cs 'add')
     
    echo "$thousandone_fields_json"
     
    curl --location --request PUT  'http://localhost:9200/big-objects'
     
    curl --request POST  'http://localhost:9200/big-objects/_doc?pretty' \
    --data-raw "$thousandone_fields_json"
     
####  aqui estou aumentando o numero de campos, lembrando que nao eh uma pratica recomendada pois pode causar problemas no cluster
     
    curl --location --request PUT  'http://localhost:9200/big-objects/_settings' \
    --data-raw '{
    "index.mapping.total_fields.limit": 1001
    }'
    
# ---------------- Seção 3 - Buscas e Consultas --------------------

filters : são perguntar to tipo sim ou não aos dados

queries : retornam dados em termos de relevância

use filtros sempre que puder, são mais rápidos e permitem cache

exemplo de query booleana com filtro:

curl -XGET 12.0.0.1:9200/movies/_search?pretty -d '
{
   "query": {
          "bool": {
               "must": {"term": {"title": "trek"}},
               "filter": {"range": {"year": {"gte": 2010}}}}}}'

               

Nota : MUST é tipo ao AND do SQL

Alguns tipos de filtros:

term: filtra pelo valor exato 
{"term":{"year":2014}}

terms: filtra por um valor exato numa lista 
{"terms":{"genre": ["Sci-Fi", "Adventure"]}}

range: encontra numeros ou datas num intervalo (usado com gt,gte,lt,lte)
{"range":{"year":{"gte": 2014}}}

exists: busca documentos onde um campo existe 
{"exists": {"field": "tags"}}

missing: busca documentos onde um campo esta faltando
{"missing": {"field": "tags"}}

bool: combina filtros com lógica booleana (must, must_not, should) - SQL => (and, not, or)

Alguns tipos de queries:

match_all: retorna todos os documentos. É o default. Normalmente usada com um filtro.
{"match_all": {}}

match: busca resultado de analyses, como por exemplo full text search
{"match": {"title": "stat"}}

multi_match: executa a mesma consulta em multiplos campos
{"multi_match": {"query": "star", "fields": ["title", "synopsis"]}}

bool: funciona como o filtro bool, mas os resultados são rankeados por relevância


Lembrete:
  queries devem estar num bloco "query": {...}
  filters devem estar num bloco "filter": {...}


### correspondencia de frases
{"match_phrase": {"title": "star wars"}}

a ordem importa, mas pode haver algumas palavras entre os termos procurados
slop é o parâmetro que representa o quanto o ES pode movimentar entre os termos pra frente ou pra trás:

Ex: "quick brown fox" corresponde a quick fox com slop[tolerância]: 1

{
 "query": {
   "match_phrase": {
         "title": {
             "query": "star beyond",
             "slop": 1
          }}}}
       

### proximity queries - resultados são retornados por relevância
   - use um slop muito alto para retornar quaisquer documentos que tenham suas palavras chave
   - documentos q tem palavras mais proximas são mais relevantes ou seja tem pontuação maior


### exercicio

curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?pretty" -d '
{"query": {
"bool": {
"must": {"match_phrase": {"title": "Star Wars"}},
"filter": {"range": {"year": {"gte": 1980}}}}}}'

### realizando um count - vendo o numero total de registros
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_count"

### paginacao

definimos from e size
ex: from=0, size=3

ex:

curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?pretty" -d '
{
   "from": 2,
   "size": 2,
   "query": {
        "match": {
               "genre": "Sci-Fi"
        }
   }
}'

ex: vendo a terceira pagina de todos os registros do indice
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?pretty" -d '{"from": 3, "size": 2}'

ex: mesma query acima, mas com URI
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?pretty&size=2&from=3"

### ordenacao

1. é simples para campos não string
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?sort=year&pretty"

2. para campos string a história é outra pq usa indice invertido, principalmente se é usando full text search

3. se precisar ordenar um campo de texto analisado mapeie com 'keyword copy' --- observe o subtipo row no exemplo abaixo
o tipo keyword, não é um tipo especifico, apenas informa ao elastic para que a forma de armazenamento seja diferente

fields: {
  "raw": {
     "type": "keyword"
  }
}

- lembrando que para aplicar isso, eh necessario deletar os dados, remapear, reindexar

1.
curl -XDELETE localhost:9200/movies

2.
curl -H 'Content-Type: application/json' -XPUT "localhost:9200/movies" -d '
{
   "mappings": {
        "properties": {
                 "title": {
                       "type": "text",
                       "fields": {
                             "raw": {
                                  "type": "keyword"
                             }
                       }
                 }
         }
   }                                                
}'

3.
curl -H 'Content-Type: application/json' -XPUT localhost:9200/_bulk?pretty --data-binary @movies.json

4. 
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?sort=title.raw&pretty"

### consultas com filtros mais sofisticados
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?pretty" -d 
'{
"query": {
    "bool": {
          "must": {"match": {"genre": "Sci-Fi"}},
          "must_not": {"match": {"title": "trek"}},
          "filter": {
                  "range": {
                         "year": {"gte": 2010, "lt": 2015}}}
    }}}'

### exercicio = busque por filmes de ficcao cientifica lancados antes de 1960, ordenados pelo titulo
curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?sort=title.raw&pretty" -d '{
"query": {
    "bool": {
          "must": {"match": {"genre": "Sci-Fi"}},
          "filter": {
                  "range": {
                         "year": {"lte": 1960}}}
    }}}'
    
### fuzziness

forma de tratar erro de digitação e erros ortográficos:

a distancia de levenshtein trata:
   - substituição de caracteres
   - inclusão de caracteres
   - exclusão de caracteres

todos acima tem uma distância de 1

na prática: ao invés de usar match usamos fuzzy

{
"query":
   "fuzzy": {
          "title": {"value": "intrsteller", "fuzziness": 2}
   }
}

curl -H 'Content-Type: application/json' -XGET "localhost:9200/movies/_search?pretty" -d 
'
{
"query":
   "fuzzy": {
          "title": {"value": "intrsteller", "fuzziness": 2}
   }
}
'

### consultas parciais

#### consultas prefix em strings - primeiros caracteres

* lembrando que o ano aqui tem que ser mapeado como string
'{
"query": {
      "prefix": {
            "year": "201"
            }}}'

#### consultas com curingas
'{
  "query": {
        "wildcard": {
                  "year": "1*"
        }
  } 
}'

permite usar expressões regulares
'{
  "query": {
        "regexp": {
                  "year": "^[0-9]+"
        }
  } 
}'

- apague o indice
- remapeie
curl -H 'Content-Type: application/json' -XPUT "localhost:9200/movies" -d '
    '{"mappings": {
           "properties": {
                     "year": {
                            "type": "text"}}}}'
                            
- insira novamente os dados 
- realize as consultas acima
                           
            
### consultas enquanto vc digita : query-time search-as-you-type

"query": {
       "match_phrase_prefix": {
                            "title": {
                                    "query": "star",
                                    "slop": 10}}}              


"query": {
       "match_phrase_prefix": {
                            "title": {
                                    "query": "star trek",
                                    "slop": 10}}}              


"query": {
       "match_phrase_prefix": {
                            "title": {
                                    "query": "tr",
                                    "slop": 10}}}              

"query": {
       "match_phrase_prefix": {
                            "title": {
                                    "query": "star t",
                                    "slop": 10}}}              


### indexação com N-Grams
palavra: "star"
unigram [s,t,a,r]
bigram [st,ta,ar]
trigram [sta,tar]
4-gram [star]

tipo especial edge N-gram: construidos apenas no inicio de cada termo, pois é o mais importante
'star'

unigram [s]
bigram  [st]
trigram [sta]
4-gram  [star]

1. apague o indice antigo

curl -XDELETE 127.0.0.1:9200/movies

2. crie o filtro e o analyser

curl -XPUT '127.0.0.1:9200/movies?pretty' -d '
{
"settings": {
"analysis": {
"filter": {
"autocomplete_filter": {
"type": "edge_ngram",
"min_gram": 1,
"max_gram": 20
}
},
"analyzer": {
"autocomplete": {
"type": "custom",
"tokenizer": "standard",
"filter": [
"lowercase",
"autocomplete_filter"
]
}
}
}
}
}'


3. testando o analyser criado - dividindo em ngrams

curl -XGET '127.0.0.1:9200/movies/_analyze?pretty' -d '
{
"analyzer": "autocomplete",
"text": "sta"
}'


4. mapear o analyser para o campo title

curl -XPUT '127.0.0.1:9200/movies/_mapping?pretty' -d '
{
"properties" : {
"title": {
"type" : "text",
"analyzer": "autocomplete"
}
}
}'


5.  carregando os dados - reindexando

curl -XPUT 127.0.0.1:9200/_bulk --data-binary @movies.json


6. consulta apenas o titulo ---> aqui traz errado porque ele busca o ngram 's'

curl -XGET '127.0.0.1:9200/movies/_search?pretty' -d '
{
"query": {
"match": {
"title": "sta"
}
}
}'


7. consulta com o titulo e o analyser  -->> agora traz correto

curl -XGET '127.0.0.1:9200/movies/_search?pretty' -d '
{
"query": {
"match": {
"title": {
"query": "sta",
"analyzer": "standard"
}
}
}
}'

8. objetivo é retornar apenas o titulo: 'star trek' e foi feito, mas retornou o 'star wars' com score menor

curl -XGET '127.0.0.1:9200/movies/_search?pretty' -d '
{
"query": {
"match": {
"title": {
"query": "star tr",
"analyzer": "standard"
}
}
}
}'

----------------------Importacao de Dados---------------

### Importação via scripts
   1. pode ser importado via script
   2. ferramentas logstash e beats pode ingerir logs, S3, banco de dados e outros
   3. sistemas aws podem ingerir dados streaming com lambda ou kinesis firehouse
   4. kafka e spark e outros plugins em integracao com elastic search
   
   * no curso foi mostrado por script => aprendido, inclusive usando python
   * no curso foi usado o logstash => assim como outras ferramentas tudo é pago, nada free, então apenas vi mas não testei

  
----------------------Kibana-----------------------------------

* não consegui usando a pilha elastic docker versão 7.5.2
* tem que usar a versão mais nova e tentar novamente
* porém lembrar que o projeto é pago = não me interessa muito já que mesmo com esforço faz-se tudo com curl
* valeria a pena usar o do serpro.desenv e aprender a mexer nas bases de dados do serpro: oportunidades/talentos

----------------------Agregação--------------------------------

### agregacao por ratings

- chave "aggs" -> inicia uma agregacao
- na chave "ratings" não é uma palavra reservada, é apenas um NOME para IDENTIFICAR aquela agregação

curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"aggs": {
   "ratings": {
        "terms": {
           "fields": "rating" }}}}'


### agregacao contando avaliacao 5 estrelas apenas
curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"query": {
   "match" : {
       "rating": 5.0}},
"aggs": {
    "ratings": {
        "terms": {
             "field": "rating"}}}
             }'        

### AGREGACAO - AVALIACAO MEDIA DO FILME STAR WARS EPISODE IV
curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"query": {
   "match_phrase" : {
       "title": "Stars Wars Episode IV"}},
"aggs": {
    "avr_rating": {
        "avg": {
             "field": "rating"}}}
             }'        


### HISTOGRAMAS 
  - produz os dados, mas não gera
  - utiliza-se outras ferramentas pra gerar o gráfico
  - objetivo do histogram  = gerar distribuição através de intervalo
  
#### agregacao/histogram de filmes por rating inteiro
 curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"aggs": {
   "whole_ratings": {
        "histogram": {
           "fields": "rating",
           "interval": 1.0 }}}}'


  - intervalo de 1.0 ou seja
  
  1.0 2.0 3.0 4.0 ....
  
  - se não especificar fica o padrão, onde tiver valor exibe a quantidade
  
  1.0 1.25 1.5 2.0 2.5 etc...
  
#### agregacao/histogram de filmes por ano onde cada ano é representado pela década
  curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"aggs": {
   "whole_ratings": {
        "histogram": {
           "fields": "year",
           "interval": 10 }}}}'

### agregacao aninhada

curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"query": {
   "match_phrase" : {
       "title": "Stars Wars"}},
"aggs": {
    "titles": {
        "terms": {
             "field": "title"
             },
             "aggs": {
                   "avg_rating": {
                            "avg": {
                                   "field": "rating"
                                   }}}
                                   }}}'
                                   
                                           
- rodando a consulta acima vai dar pau => porque vai querer que usemos title como keyword, aí tenho 
que recriar o indice colocando um campo 'raw' como keyword - campo analisado de forma invertida

- apagando o indice
curl -XDELETE localhost:9200/ratings

- remapeando
curl -XPUT localhost:9200/ratings -d '{
"mappings": {
    "properties": {
         "title": {
                "type": "text",
                "fielddata": "true",
                "fields": {
                        "raw": {
                              "type": "keyword"}}}}}}'

- python3 IndexRatings.py [arquivo baixado para alimentar a base ratings]

curl -H 'Content-Type: application/json' -XGET 'localhost:9200/ratings/_search?size=0&pretty' -d '{
"query": {
   "match_phrase" : {
       "title": "Stars Wars"}},
"aggs": {
    "titles": {
        "terms": {
             "field": "title.raw"
             },
             "aggs": {
                   "avg_rating": {
                            "avg": {
                                   "field": "rating"
                                   }}}
                                   }}}'