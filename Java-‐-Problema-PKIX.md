Updated todo list

## Causa Raiz

O erro **não é um bug de código** — é um problema de infraestrutura/ambiente. A cadeia de erros é:

```
GratificacaoMapper.getDadosGratificacao()
  → folhaService.consultarFolhaCorrente()
    → FolhaClientWrapper → MainframeConnectorZApi
      → tenta obter token OAuth via HTTPS
        → SSLHandshakeException: PKIX path building failed  ← CAUSA RAIZ
          → InvokeException: Erro na autenticação via Plin
```

O problema é que a **JVM não confia no certificado SSL** do servidor Plin/ZApi. Isso ocorre tipicamente em ambiente local porque o certificado do servidor usa uma CA corporativa (SERPRO/Governo Federal) que não está na `cacerts` da JVM local.

---

## Como corrigir

### Opção 1 — Importar o certificado da CA corporativa na JVM (recomendado)

1. Obtenha o certificado da CA raiz do ambiente (com o time de infraestrutura ou extraindo do servidor):
   ```bash
   openssl s_client -showcerts -connect <host-plin>:<porta> </dev/null 2>/dev/null | openssl x509 -outform PEM > ca-corporativa.crt
   ```

2. Importe na `cacerts` da JVM usada para rodar a aplicação:
   ```bash
   keytool -import -trustcacerts -keystore $JAVA_HOME/lib/security/cacerts \
     -storepass changeit -noprompt \
     -alias ca-corporativa -file ca-corporativa.crt
   ```

3. Reinicie a aplicação.

---

### Opção 2 — Passar uma truststore customizada via propriedade da JVM

Se você já tiver um arquivo `.jks` com os certificados corporativos:

```bash
java -Djavax.net.ssl.trustStore=/caminho/para/truststore.jks \
     -Djavax.net.ssl.trustStorePassword=senha \
     -jar sua-aplicacao.jar
```

Ou no `application.yml` local (ambiente de desenvolvimento):
```yaml
server:
  ssl:
    trust-store: classpath:truststore.jks
    trust-store-password: senha
```

---

### Opção 3 — Verificar se o ambiente já fornece o certificado

Verifique se existe algum sigepe-config.properties ou configuração de truststore já utilizada pelo projeto: 

Searched for text `trustStore|truststore|ssl|keystore|cacerts` (`**/*.properties`), no results

Searched for text `trustStore|ssl.trust|cacerts` (`**/*.yml`), 3 results

O projeto já tem configuração de truststore. Verifique se o arquivo truststore.jks existe: 

Searched for files matching `**/src/main/resources/truststore.jks`, 1 match

O arquivo truststore.jks existe. Veja o contexto da configuração no application.yml: 

Read [](file:///home/s817842443/PAULOJR/Desenvolvimento/gratificacao-backend/src/main/resources/application.yml#270-270), lines 270 to 295

---

## Diagnóstico Completo

O projeto **já tem** o truststore.jks configurado, mas o `MainframeConnectorZApi` (biblioteca externa do SERPRO) **não usa** esse truststore do Feign — ele usa diretamente a JVM padrão via `HttpURLConnection` para obter o token OAuth (veja na stack: `sun.net.www.protocol.https`).

Portanto, a truststore configurada em `sigepe.feign.ssl.truststore` **não cobre** a chamada HTTPS do conector ZApi.

## Solução Mais Provável

Importe o certificado do servidor Plin diretamente na JVM local:

```bash
# Descobrir o host (verificar no application.yml ou sigepe-config.properties)
# Extrair o certificado
openssl s_client -showcerts -connect <host-zapi>:443 </dev/null 2>/dev/null \
  | openssl x509 -outform PEM > zapi-cert.pem

# Importar na JVM local (ajuste o path do JAVA_HOME)
keytool -import -trustcacerts \
  -keystore $JAVA_HOME/lib/security/cacerts \
  -storepass changeit \
  -noprompt \
  -alias zapi-serpro \
  -file zapi-cert.pem
```

Ou, alternativamente, configure o JVM arg ao rodar a aplicação apontando para o truststore.jks já existente no projeto:

```bash
java -Djavax.net.ssl.trustStore=src/main/resources/truststore.jks \
     -Djavax.net.ssl.trustStorePassword=adminadmin \
     -jar target/sua-aplicacao.jar
```

Se já existe o truststore.jks com os certificados corporativos, **essa segunda opção é a mais rápida** — o conector ZApi vai usar a mesma truststore que o Feign já usa.

Created 3 todos