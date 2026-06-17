Aqui está uma configuração pronta e otimizada do **Docker Compose para o Valkey** (o fork de código aberto do Redis).

Essa configuração inclui o container do Valkey e o **Valkey Insight** (interface gráfica para você gerenciar os dados visualmente, similar ao Redis Insight).

### `docker-compose.yml`

```yaml
services:
  valkey:
    image: valkey/valkey:8.0-alpine
    container_name: valkey_server
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - valkey_data:/data
    command: valkey-server --appendonly yes --requirepass "SuaSenhaSeguraAqui"
    networks:
      - valkey_network

  valkey-insight:
    image: valkey/valkey-insight:latest
    container_name: valkey_insight
    restart: always
    ports:
      - "5540:5540"
    volumes:
      - valkey_insight_data:/db
    networks:
      - valkey_network
    depends_on:
      - valkey

volumes:
  valkey_data:
    driver: local
  valkey_insight_data:
    driver: local

networks:
  valkey_network:
    driver: bridge

```

---

### 🚀 Como usar

1. Crie uma pasta para o projeto e entre nela:
```bash
mkdir meu-valkey && cd meu-valkey

```


2. Crie um arquivo chamado `docker-compose.yml` e cole o código acima.
3. Altere `"SuaSenhaSeguraAqui"` no arquivo para a senha de sua preferência.
4. Inicie os containers em segundo plano:
```bash
docker compose up -d

```



---

### 🛠️ Detalhes da configuração

* **Persistência de Dados (`--appendonly yes`):** Garante que seus dados não sumam se o container for reiniciado. Os dados ficam salvos de forma segura no volume `valkey_data`.
* **Segurança:** O servidor já sobe exigindo autenticação (`--requirepass`).
* **Interface Gráfica:** Você pode acessar o **Valkey Insight** abrindo o navegador em `http://localhost:5540`.
* *Dica para conectar:* Ao adicionar a base de dados no Insight, use `valkey_server` como o Host, a porta `6379` e a senha que você definiu.

----------------------

O Valkey é 100% compatível com os comandos tradicionais do Redis. Se você já usou o Redis antes, vai se sentir em casa.

Para treinar estes comandos, você pode entrar no terminal do seu container Valkey (criado com o Docker Compose do primeiro passo) rodando o seguinte comando no seu terminal:

```bash
docker exec -it valkey_server valkey-cli -a SuaSenhaSeguraAqui

```

Abaixo estão os principais comandos divididos por categorias e tipos de dados.

---

## 🔹 1. Chaves Globais (Gerenciamento)

Comando úteis para gerenciar qualquer tipo de chave dentro do banco.

* **`PING`**: Testa a conexão com o servidor. Deve retornar `PONG`.
* **`EXISTS chave`**: Verifica se uma chave existe (retorna `1` se sim, `0` se não).
* **`DEL chave`**: Deleta uma chave do banco de dados.
* **`EXPIRE chave 30`**: Define um tempo de vida (TTL) para a chave. Neste caso, ela se autodestruirá em 30 segundos.
* **`TTL chave`**: Mostra quanto tempo (em segundos) resta para a chave expirar. Retorna `-1` se não tiver expiração e `-2` se a chave não existir.
* **`FLUSHALL`**: **(Cuidado!)** Apaga absolutamente todos os dados salvos no banco.

---

## 🔹 2. Strings (O tipo mais comum)

Ideal para caches simples, tokens de sessão ou guardar JSONs como texto.

* **`SET chave valor`**: Salva um valor em uma chave.
```bash
SET usuario:email "joao@email.com"

```



```
*   **`GET chave`**: Busca o valor daquela chave.
    ```bash
    GET usuario:email  # Retorna: "joao@email.com"

```

* **`INCR chave`**: Incrementa um número em +1 (ótimo para contadores de acesso ou acessos a API).
```bash
SET acessos 10
INCR acessos       # Retorna: 11

```



```
*   **`DECRBY chave valor`**: Decrementa um número pelo valor especificado.
    ```bash
    DECRBY acessos 5   # Retorna: 6

```

---

## 🔹 3. Hashes (Objetos / Dicionários)

Perfeito para representar objetos estruturados, como o perfil de um usuário ou dados de um produto, sem precisar serializar tudo em string.

* **`HSET chave campo valor`**: Define campos dentro de um objeto.
```bash
HSET perfil:100 nome "Ana" idade 28 status "ativo"

```



```
*   **`HGET chave campo`**: Busca o valor de um campo específico.
    ```bash
    HGET perfil:100 nome   # Retorna: "Ana"

```

* **`HGETALL chave`**: Retorna todos os campos e valores daquele objeto.
```bash
HGETALL perfil:100

```



```
*   **`HDEL chave campo`**: Deleta um campo específico do objeto.
    ```bash
    HDEL perfil:100 status

```

---

## 🔹 4. Lists (Filas e Pilhas)

Listas ordenadas de strings baseadas na ordem de inserção. Muito usadas para sistemas de mensageria e filas de tarefas (background jobs).

* **`LPUSH chave valor`**: Adiciona um ou mais itens no **início (esquerda)** da lista.
```bash
LPUSH tarefas "enviar_email"
LPUSH tarefas "gerar_pdf"

```



```
*   **`RPUSH chave valor`**: Adiciona um item no **final (direita)** da lista.
    ```bash
    RPUSH tarefas "limpar_logs"

```

* **`LRANGE chave inicio fim`**: Retorna os itens da lista em um intervalo (use `0 -1` para listar tudo).
```bash
LRANGE tarefas 0 -1   # Retorna: 1) "gerar_pdf", 2) "enviar_email", 3) "limpar_logs"

```



```
*   **`RPOP chave`**: Remove e retorna o **último** elemento da lista (padrão FIFO se usado com `LPUSH`).
    ```bash
    RPOP tarefas          # Retorna e remove: "limpar_logs"

```

---

## 🔹 5. Sets (Conjuntos Não-Ordenados e Únicos)

Conjuntos de elementos onde **não são permitidos itens duplicados**. Útil para sistemas de tags, seguidores, ou checagem de presença.

* **`SADD chave membro`**: Adiciona itens ao conjunto.
```bash
SADD tags:artigo "tecnologia" "programacao" "valkey"
SADD tags:artigo "valkey" # Não fará nada, pois "valkey" já existe

```



```
*   **`SMEMBERS chave`**: Lista todos os itens do conjunto.
    ```bash
SMEMBERS tags:artigo

```

* **`SISMEMBER chave membro`**: Verifica se um item específico faz parte do conjunto (retorna `1` se sim, `0` se não).
```bash
SISMEMBER tags:artigo "design"  # Retorna: 0

```



```
*   **`SREM chave membro`**: Remove um item do conjunto.
    ```bash
    SREM tags:artigo "tecnologia"

```

---

### 💡 Dica de ouro do Valkey Terminal

Se você esquecer como usar qualquer comando ou quais argumentos ele aceita enquanto estiver no terminal do Valkey, digite `COMMAND HELP` seguido do comando. Exemplo:

```bash
COMMAND HELP HSET

```
------------------------

Aqui estão os exemplos práticos de como se conectar e interagir com o seu container Valkey usando **Node.js** e **Python**.

Como o Valkey é totalmente compatível com o protocolo do Redis, nós usamos as bibliotecas oficiais do Redis em ambas as linguagens.

---

## 🟢 Exemplo em Node.js

Para o Node.js, vamos usar o pacote oficial `redis`.

### 1. Instalação das dependências

No seu terminal, inicialize o projeto e instale o driver:

```bash
npm init -y
npm install redis

```

### 2. Código (`index.js`)

```javascript
const { createClient } = require('redis');

async function run() {
  // Configura a URL de conexão: redis://:senha@host:porta
  const client = createClient({
    url: 'redis://:SuaSenhaSeguraAqui@localhost:6379'
  });

  client.on('error', (err) => console.error('Erro no cliente Valkey:', err));

  // Conecta ao servidor
  await client.connect();
  console.log('🚀 Conectado ao Valkey com sucesso (Node.js)!');

  // 1. Salvando uma String (com expiração de 60 segundos)
  await client.set('usuario:nome', 'Carlos Silva', { EX: 60 });
  
  // 2. Buscando a String
  const nome = await client.get('usuario:nome');
  console.log(`\n[GET] Nome do usuário: ${nome}`);

  // 3. Trabalhando com um Contador (Incr/Decr)
  await client.set('acessos:pagina', 10);
  const novosAcessos = await client.incr('acessos:pagina');
  console.log(`[INCR] Novo contador de acessos: ${novosAcessos}`);

  // Desconecta
  await client.disconnect();
}

run();

```

---

## 🟡 Exemplo em Python

Para o Python, utilizaremos a biblioteca padrão `redis`.

### 1. Instalação das dependências

Instale o pacote via pip:

```bash
pip install redis

```

### 2. Código (`app.py`)

```python
import redis

def run():
    try:
        # Configura a conexão com o Valkey
        client = redis.Redis(
            host='localhost',
            port=6379,
            password='SuaSenhaSeguraAqui',
            decode_responses=True # Converte os bytes retornados em strings automagicamente
        )

        # Testa a conexão
        if client.ping():
            print("🚀 Conectado ao Valkey com sucesso (Python)!\n")

        # 1. Salvando uma String (com expiração de 60 segundos)
        client.set('produto:nome', 'Notebook Gamer', ex=60)

        # 2. Buscando a String
        produto = client.get('produto:nome')
        print(f"[GET] Nome do produto: {produto}")

        # 3. Trabalhando com Hashes (Dicionários estruturados)
        client.hset('sesson:user123', mapping={
            "status": "online",
            "carrinho_itens": "3"
        })
        
        # Buscando o Hash completo
        user_session = client.hgetall('sesson:user123')
        print(f"[HGETALL] Dados da sessão: {user_session}")

    except Exception as e:
        print(f"Erro ao conectar ou operar no Valkey: {e}")

if __name__ == "__main__":
    run()

```

### 💡 Nota importante

Lembre-se de substituir `"SuaSenhaSeguraAqui"` pela senha exata que você definiu no arquivo `docker-compose.yml` do passo anterior! Se você rodar os scripts enquanto o container estiver ativo, verá os dados aparecendo em tempo real lá no **Valkey Insight** (`http://localhost:5540`).

