docker run --name enap-redis -d -p 6379:6379 redis:latest

docker start enap-redis

docker exec -it enap-redis redis-cli

hset conjunto chave valor
hget conjunto chave
hlen conjunto
hdel conjunto chave
hkeys conjunto

- lpush conjunto valor    ---> adiciona na cabeça da lista um elemento
- lpop conjunto valor     ---> remove e retorna o elemento da cabeça da lista
- rpop conjunto valor     ---> remove e retorna o elemento do rabo da lista --> usar esse caso queira pegar a lista a partir do primeiro que 
inseriu

- llen conjunto           ---> tamanho da lista


keys *  ==> verifica todos as chaves cadastradas