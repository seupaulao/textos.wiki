## SQL Uteis - DBMS - Oracle

### campos
```sql
SELECT column_name,
       data_type
FROM all_tab_columns
WHERE owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO'
ORDER BY column_id;
```

### indices

```sql
SELECT index_name,
       uniqueness
FROM all_indexes
WHERE table_owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```  
  
### chaves

```sql

SELECT c.constraint_name,
       c.constraint_type,
       cc.column_name
FROM all_constraints c
JOIN all_cons_columns cc
  ON c.owner = cc.owner
 AND c.constraint_name = cc.constraint_name
WHERE c.owner = 'GRATIFICACAO'
  AND c.table_name = 'RESULTADO_APURACAO';
```
  
### privilegios

```sql
SELECT * FROM session_privs ORDER BY privilege;
```  
### roles

```sql

SELECT * FROM session_roles;

```

### objetos

```sql
SELECT owner, object_name, object_type
  FROM all_objects
  WHERE UPPER(object_name) = 'RESULTADO_APURACAO';
```  
---
  
  Se você não tem acesso ao `DBMS_METADATA.GET_DDL`, ainda consegue descobrir praticamente toda a estrutura da tabela usando as views `ALL_*`.

Vou assumir:

```sql
OWNER = 'GRATIFICACAO'
TABLE_NAME = 'RESULTADO_APURACAO'
```

## 1. Estrutura das colunas

```sql
SELECT column_id,
       column_name,
       data_type,
       data_length,
       data_precision,
       data_scale,
       nullable,
       data_default
FROM all_tab_columns
WHERE owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO'
ORDER BY column_id;
```

---

## 2. Chave primária

```sql
SELECT c.constraint_name,
       cc.column_name,
       cc.position
FROM all_constraints c
JOIN all_cons_columns cc
  ON c.owner = cc.owner
 AND c.constraint_name = cc.constraint_name
WHERE c.owner = 'GRATIFICACAO'
  AND c.table_name = 'RESULTADO_APURACAO'
  AND c.constraint_type = 'P'
ORDER BY cc.position;
```

---

## 3. Chaves estrangeiras

```sql
SELECT c.constraint_name,
       cc.column_name,
       c.r_owner,
       c.r_constraint_name
FROM all_constraints c
JOIN all_cons_columns cc
  ON c.owner = cc.owner
 AND c.constraint_name = cc.constraint_name
WHERE c.owner = 'GRATIFICACAO'
  AND c.table_name = 'RESULTADO_APURACAO'
  AND c.constraint_type = 'R';
```

---

## 4. Descobrir para qual tabela aponta cada FK

```sql
SELECT a.constraint_name,
       a.column_name,
       c_pk.owner AS referenced_owner,
       c_pk.table_name AS referenced_table
FROM all_cons_columns a
JOIN all_constraints c
  ON a.owner = c.owner
 AND a.constraint_name = c.constraint_name
JOIN all_constraints c_pk
  ON c.r_owner = c_pk.owner
 AND c.r_constraint_name = c_pk.constraint_name
WHERE c.constraint_type = 'R'
  AND c.owner = 'GRATIFICACAO'
  AND c.table_name = 'RESULTADO_APURACAO';
```

---

## 5. Todas as constraints

```sql
SELECT constraint_name,
       constraint_type,
       status,
       validated
FROM all_constraints
WHERE owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

Legenda:

| Tipo | Significado      |
| ---- | ---------------- |
| P    | Primary Key      |
| R    | Foreign Key      |
| U    | Unique           |
| C    | Check Constraint |
| V    | View Constraint  |

---

## 6. Índices da tabela

```sql
SELECT index_name,
       uniqueness,
       status
FROM all_indexes
WHERE table_owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

---

## 7. Colunas dos índices

```sql
SELECT index_name,
       column_name,
       column_position
FROM all_ind_columns
WHERE table_owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO'
ORDER BY index_name, column_position;
```

---

## 8. Comentários das colunas

```sql
SELECT column_name,
       comments
FROM all_col_comments
WHERE owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

Muitos sistemas documentam as regras de negócio aqui.

---

## 9. Comentário da tabela

```sql
SELECT comments
FROM all_tab_comments
WHERE owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

---

## 10. Sequências do schema

Frequentemente a PK é alimentada por uma sequence.

```sql
SELECT sequence_name,
       min_value,
       max_value,
       increment_by
FROM all_sequences
WHERE sequence_owner = 'GRATIFICACAO'
ORDER BY sequence_name;
```

---

## 11. Triggers da tabela

(Bônus)

```sql
SELECT trigger_name,
       triggering_event,
       trigger_type,
       status
FROM all_triggers
WHERE table_owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

---

## 12. Código-fonte das triggers

(Bônus muito útil)

```sql
SELECT trigger_name,
       trigger_body
FROM all_triggers
WHERE table_owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

---

## 13. Quantidade de registros

(Bônus)

```sql
SELECT COUNT(*)
FROM GRATIFICACAO.RESULTADO_APURACAO;
```

---

## 14. Estatísticas da tabela

(Bônus)

```sql
SELECT num_rows,
       blocks,
       last_analyzed
FROM all_tables
WHERE owner = 'GRATIFICACAO'
  AND table_name = 'RESULTADO_APURACAO';
```

---

## 15. Gerar uma "DDL aproximada"

Com as consultas 1, 2, 3, 6 e 11 você consegue reconstruir algo como:

```sql
CREATE TABLE RESULTADO_APURACAO (
    ID NUMBER(19) NOT NULL,
    CPF VARCHAR2(11),
    DATA_APURACAO DATE,
    VALOR NUMBER(15,2)
);

ALTER TABLE RESULTADO_APURACAO
ADD CONSTRAINT PK_RESULTADO_APURACAO
PRIMARY KEY (ID);

CREATE INDEX IDX_RESULTADO_APURACAO_01
ON RESULTADO_APURACAO (CPF);
```

Mesmo sem acesso ao `DBMS_METADATA`, essas consultas geralmente fornecem 95% das informações necessárias para entender ou recriar a tabela.
