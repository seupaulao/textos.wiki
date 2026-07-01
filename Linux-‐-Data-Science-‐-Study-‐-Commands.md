
## capitulo 01 02

### ferramentas no docker 
docker pull datasciencetoolbox/dsatcl2e

docker run --rm -it datasciencetoolbox/dsatcl2e

### dados

https://www.datascienceatthecommandline.com/2e/data.zip

### OSEMN Model

OSEMN model for data science

- Obtain
- Scrub
- Explore
- Model
- Interpret

##  capitulo 03 - obtendo dados

curl -s "https://en.wikipedia.org/wiki/List_of_windmills_in_Friesland"
curl -s "https://en.wikipedia.org/wiki/List_of_windmills_in_Friesland" -O
curl -s "ftp://ftp.gnu.org/welcome.msg" | trim
curl -s "dict://dict.org/d:windmill" | trim
curl -s "https://bit.ly/2XBxvwK"
curl -sI "https://youtu.be/dQw4w9WgXcQ" | trim

tar -tzf logs.tar.gz | trim

csvlook tmnt-with-header.csv

curl https://cms-assets.nporadio.nl/npoRadio2/TOP-2000-2020.xlsx > top2000.xlsx

in2csv top2000.xlsx | tee top2000.csv | trim

csvgrep top2000.csv --columns ARTIEST --regex '^Queen$' | csvlook -I

in2csv --names top2000.xlsx

sql2csv --db 'sqlite:///r-datasets.db' --query 'SELECT row_names AS car, mpg FROM mtcars ORDER BY mpg' | csvlook

curl -s "https://anapioficeandfire.com/api/characters/583" | jq '.'

curl -s "http://newsapi.org/v2/everything?q=linux" | jq .

curl -s "http://newsapi.org/v2/everything?q=linux&apiKey=$(< /data/.secret/new
sapi.org_apikey)" | jq '.' | trim 30

curl -s "https://stream.wikimedia.org/v2/stream/recentchange" | sample -s 10 > wikimedia-stream-sample

< wikimedia-stream-sample sed -n 's/^data: //p' | jq 'select(.type == "edit" and .server_name == "en.wikipedia.org") | .title'

curl -sL "https://www.gutenberg.org/files/11/11-0.txt" | trim

## capitulo 04 - Criando Scripts

curl -sL "https://www.gutenberg.org/files/11/11-0.txt" | 
tr '[:upper:]' '[:lower:]' | 
grep -oE "[a-z\']{2,}" | 
sort | 
uniq -c | 
sort -nr | 
head -n 10

curl -sL "https://raw.githubusercontent.com/stopwords-iso/stopwords-en/master/
stopwords-en.txt" |
> sort | tee stopwords | trim 20

### top-words-1.sh
curl -sL "https://www.gutenberg.org/files/11/11-0.txt" |
tr '[:upper:]' '[:lower:]' |
grep -oE "[a-z\']{2,}" |
sort |
grep -Fvwf stopwords | 
uniq -c |
sort -nr |
head -n 10

fc

cp -v top-words-{1,2}.sh

### Step 4: Remove Fixed Input


`#!/usr/bin/env bash`

sed -i '2d' top-words-4.sh

- o comando acima extrai a segunda linha do curl

```
# top-words-4.sh
#!/usr/bin/env bash
tr '[:upper:]' '[:lower:]' |
grep -oE "[a-z\']{2,}" |
sort |
grep -Fvwf stopwords | 
uniq -c |
sort -nr |
head -n 10
```

- agora posso entrar assim:

curl -sL 'https://www.gutenberg.org/files/11/11-0.txt' | ./top-words-4.sh

curl -sL 'https://www.gutenberg.org/files/12/12-0.txt' | ./top-words-4.sh

man bash | ./top-words-4.sh

cp -v top-words-{4,5}.sh

### Arguments - top-words-5.sh

```
#!/usr/bin/env bash

NUM_WORDS="${1:-10}"

tr '[:upper:]' '[:lower:]' |
grep -oE "[a-z\']{2,}" |
sort |
grep -Fvwf stopwords | 
uniq -c |
sort -nr |
head -n "${NUM_WORDS}"
```

curl -sL "https://www.gutenberg.org/files/11/11-0.txt" > alice.txt

< alice.txt ./top-words-5.sh 20

< alice.txt ./top-words-5.sh

### 4.2.6 Step 6: Extend Your PATH

cp -v top-words{-5.sh,}

export PATH="${PATH}:/data/ch04"

curl "https://www.gutenberg.org/files/11/11-0.txt" | top-words 10

### criando comandos com python e R

top-words.py

```
   #!/usr/bin/env python
   import re
   import sys
   from collections import Counter
   from urllib.request import urlopen
   
   def top_words(text, n):
        with urlopen("https://raw.githubusercontent.com/stopwords-iso/stopwords-en/master/stopwords-en.txt") as f:
           stopwords = f.read().decode("utf-8").split("\n")
  
           words = re.findall("[a-z']{2,}", text.lower())
           words = (w for w in words if w not in stopwords)
           for word, count in Counter(words).most_common(n):
               print(f"{count:>7} {word}")

  if __name__ == "__main__":
       text = sys.stdin.read()
  
       try:
           n = int(sys.argv[1])
       except:
           n = 10
   top_words(text, n)
```

top-word.R

```
    #!/usr/bin/env Rscript
    n <- as.integer(commandArgs(trailingOnly = TRUE))
    if (length(n) == 0) n <- 10
   
    f_stopwords <- url("https://raw.githubusercontent.com/stopwords-iso/sto
    pwords-en/master/stopwords-en.txt")
    stopwords <- readLines(f_stopwords, warn = FALSE)
    close(f_stopwords)
   
    f_text <- file("stdin")
    lines <- tolower(readLines(f_text))
  
    words <- unlist(regmatches(lines, gregexpr("[a-z']{2,}", lines)))
    words <- words[is.na(match(words, stopwords))]
   
    counts <- sort(table(words), decreasing = TRUE)
    cat(sprintf("%7d %s\n", counts[1:n], names(counts[1:n])), sep = "")
    close(f_text)
```

time < alice.txt top-words 5

time < alice.txt top-words.py 5

time < alice.txt top-words.R 5



```
## fizzbuzz.py

#!/usr/bin/env python
import sys

 CYCLE_OF_15 = ["fizzbuzz", None, None, "fizz", None,
                "buzz", "fizz", None, None, "fizz",
                "buzz", None, "fizz", None, None]

 def fizz_buzz(n: int) -> str:
     return CYCLE_OF_15[n % 15] or str(n)

 if __name__ == "__main__":
     try:
         while (n:= sys.stdin.readline()):
             print(fizz_buzz(int(n)))
     except:
         pass
```

## capitulo 05 - Escovando Dados

seq 100 /data/ch04/fizzbuzz.py | tee fb.seq | trim

grep -E "fizz|buzz" fb.seq | sort | uniq -c | sort -nr > fb.cnt

< fb.cnt awk 'BEGIN { print "value,count" } { print $2","$1 }' > fb.csv

csvlook fb.csv

rush plot -x value -y count --geom col --height 2 fb.csv > fb.png

display fb.png

seq -f "Line %g" 10 | tee lines

< lines head -n 3
ou
< lines sed -n '1,3p'
ou
< lines awk 'NR <= 3'

< lines tail -n 3

< lines sed -n '1,3!p'

< lines sed '1,3d'

### Here I print lines 4, 5, and 6:`

< lines sed -n '4,6p'
ou
< lines awk '(NR>=4) && (NR<=6)'
ou
< lines head -n 6 | tail -n 3

### print odd lines

< lines sed -n '1~2p'
ou
< lines awk 'NR%2'

### Printing even lines

< lines sed -n '0~2p'
ou
< lines awk '(NR+1)%2'

### baseado num padrão

< alice.txt grep -i chapter

< alice.txt grep -E '^CHAPTER (.*)\. The'

< alice.txt grep '^CHAPTER (.*)\. The'

< alice.txt grep -Ev '^\s$' | wc -l

### baseado em aleatoriedade

seq -f "Line %g" 1000 | sample -r 1%

seq -f "Line %g" 1000 | sample -r 1% -d 1000 -s 5 | ts

### extraindo valores

grep -i chapter alice.txt | cut -d ' ' -f 3-

sed -rn 's/^CHAPTER ([IVXLCDM]{1,})\. (.*)$/\2/p' alice.txt | trim 3

< alice.txt grep -oE '\w{2,}' | trim 

< alice.txt tr '[:upper:]' '[:lower:]' | grep -oE '\w{2,}' | grep -E '^a.*e$' | sort | uniq | sort -nr | trim

### trocando e deletando

echo 'hello world!' | tr ' !' '_?'

echo 'hello world!' | tr -d ' !'

echo 'hello world!' | tr -d -c '[a-z]'

echo 'hello world!' | tr '[a-z]' '[A-Z]'

echo 'hello world!' | tr '[:lower:]' '[:upper:]'

echo ' hello     world!' | sed -re 's/hello/bye/' | sed -re 's/\s+/ /g' | sed -re 's/\s+//' 

### csv

echo -e "value\n7\n2\n5\n3" | body sort -n

seq 5 | header -a count

< tips.csv header

< iris.csv header -d | trim

< tips.csv cols -c day body "tr '[a-z]' '[A-Z]'" | head -n 5 | csvlook

### rodando sql em csv

seq 5 | header -a val | csvsql --query "SELECT SUM(val) AS sum FROM stdin"

### extraindo e reordenando colunas

< iris.csv csvcut -c sepal_length,petal_length,sepal_width,petal_width | csvlook

< iris.csv csvcut -C species | csvlook

echo 'a,b,c,d,e,f,g,h,i\n1,2,3,4,5,6,7,8,9' | csvcut -c $(seq 1 2 9 | paste -sd,)

echo 'a,b,c,d,e,f,g,h,i\n1,2,3,4,5,6,7,8,9' | cut -d, -f 5,1,3

< iris.csv csvsql --query "SELECT sepal_length, petal_length, " "sepal_width, petal_width FROM stdin" | head -n 5 | csvlook

### filtrando linhas

csvgrep -c size -i -r "[1-4]" tips.csv

< tips.csv awk -F, 'NR==1 || ($1 > 40.0) && ($5 ~ /^S/)'

csvsql --query "SELECT * FROM tips WHERE bill > 40 AND day LIKE 'S%'" tips.csv

### mesclando colunas

csvlook -I names.csv

< names.csv sed -re '1s/.*/id,full_name,born/g;2,$s/(.*),(.*),(.*),(.*)/\1,\3 \2,\4/g' | csvlook -I

< names.csv awk -F, 'BEGIN{OFS=","; print "id,full_name,born"} {if(NR > 1) {print $1,$3" "$2,$4}}' | csvlook -I

< names.csv cols -c first_name,last_name tr \",\" \" \" | header -r full_name,id,born | csvcut -c id,full_name,born | csvlook -I

< names.csv csvsql --query "SELECT id, first_name || ' ' || last_name " "AS full_name, born FROM stdin" | csvlook -I

`Only csvsql is able to combine first_name and full_name:`

< names-comma.csv sed -re '1s/.*/id,full_name,born/g;2,$s/(.*),(.*),(.*),(.*)/
\1,\3 \2,\4/g' | tail -n 1

< names-comma.csv awk -F, 'BEGIN{OFS=","; print "id,full_name,born"} {if(NR >
1) {print $1,$3" "$2,$4}}' | tail -n 1

< names-comma.csv | cols -c first_name,last_name tr \",\" \" \" | header -r full_name,id,born | csvcut -c id,full_name,born | tail -n 1

< names-comma.csv csvsql --query "SELECT id, first_name || ' ' || last_name AS
 full_name, born FROM stdin" | tail -n 1

< names-comma.csv rush run -t 'unite(df, full_name, first_name, last_name, sep
 = " ")' - | tail -n 1

### combinando multiplos csv

< tips.csv csvcut -c bill,tip | tee bills.csv | head -n 3 | csvlook

< tips.csv csvcut -c day,time | tee datetime.csv | head -n 3 | csvlook -I

< tips.csv csvcut -c sex,smoker,size | tee customers.csv | head -n 3 | csvlook

paste -d, {bills,customers,datetime}.csv | head -n 3 | csvlook -I

### juntando

csvlook irismeta.csv

csvjoin -c species iris.csv irismeta.csv | csvcut -c sepal_length,sepal_width,
species,usda_id | sed -n '1p;49,54p' | csvlook

csvsql --query 'SELECT i.sepal_length, i.sepal_width, i.species, m.usda_id FROM iris i JOIN irismeta m ON (i.species = m.species)' iris.csv irismeta.csv | sed -n '1p;49,54p' | csvlook

### trabalhando com xml/html e json

sed -e 's/"gender":/"sex":/g' users.json | jq | trim

curl -sL 'http://en.wikipedia.org/wiki/List_of_countries_and_territories_by_bo
rder/area_ratio' > wiki.html

< wiki.html trim

grep wikitable -A 21 wiki.html

< wiki.html pup 'table.wikitable tbody' | tee table.html | trim

< table.html xml2json > table.json

jq . table.json | trim 20

< table.json jq -r '.tbody.tr[1:][] | [.td[]["$t"]] | @csv' | header -a rank,country,border,surface,ratio > countries.csv

## Capitulo 07 - Explorando Dados

head -n 3 venture.csv | nl

< venture.csv trim 5

### util para inspecionar todos os dados

less -S venture.csv   

### features names

< venture.csv head -n 1 | tr , '\n'

csvcut -n venture.csv

csvlook datatypes.csv

csvsql datatypes.csv
```
CREATE TABLE datatypes (
        a DECIMAL NOT NULL,
        b DECIMAL,
        c BOOLEAN NOT NULL,
        d VARCHAR NOT NULL,
        e TIMESTAMP,
        f DATE
);
```

csvsql venture.csv
```
CREATE TABLE venture (
        "FREQ" VARCHAR NOT NULL,
        "TIME_FORMAT" VARCHAR NOT NULL,
        "TIME_PERIOD" DECIMAL NOT NULL,
        "EXPEND" VARCHAR NOT NULL,
        "UNIT" VARCHAR NOT NULL,
        "GEO" VARCHAR NOT NULL,
        "OBS_STATUS" BOOLEAN,
        "OBS_VALUE" DECIMAL NOT NULL,
        "FREQ_DESC" VARCHAR NOT NULL,
        "TIME_FORMAT_DESC" VARCHAR NOT NULL,
        "TIME_PERIOD_DESC" VARCHAR NOT NULL,
        "OBS_STATUS_DESC" VARCHAR NOT NULL,
        "EXPEND_DESC" VARCHAR NOT NULL,
        "UNIT_DESC" VARCHAR NOT NULL,
        "GEO_DESC" VARCHAR NOT NULL
);
```

### Unique Identifiers, Continuous Variables, and Factors

wc -l tips.csv
245 tips.csv

< tips.csv csvcut -c day | header -d | sort | uniq | wc -l
4

csvstat tips.csv --unique
```
  1. bill: 229
  2. tip: 123
  3. sex: 2
  4. smoker: 2
  5. day: 4
  6. time: 2
  7. size: 6
```

csvstat venture.csv --unique

```
  1. FREQ: 1
  2. TIME_FORMAT: 1
  3. TIME_PERIOD: 9
  4. EXPEND: 1
  5. UNIT: 3
  6. GEO: 20
  7. OBS_STATUS: 1
  8. OBS_VALUE: 286
  9. FREQ_DESC: 1
 10. TIME_FORMAT_DESC: 1
 11. TIME_PERIOD_DESC: 9
 12. OBS_STATUS_DESC: 1
 13. EXPEND_DESC: 1
 14. UNIT_DESC: 3
 15. GEO_DESC: 20
```

< venture.csv csvcut -C $( csvstat venture.csv --unique | grep ': 1$' | cut -d. -f 1 |  tr -d ' ' | paste -sd, ) | trim  

### Estatistica descritiva

csvstat venture.csv | trim 32

**csvstats functions**

```
--max (maximum)
--min (minimum)
--sum (sum)
--mean (mean)
--median (median)
--stdev (standard deviation)
--nulls (whether column contains nulls)
--unique (unique values)
--freq (frequent values)
--len (maximum value length)
```

csvstat venture.csv --freq | trim

csvstat venture.csv -c 3,GEO

csvstat venture.csv | tail -n 1

xsv count venture.csv

### R one-liners

$ R --quiet

```
> library(tidyverse)
> df <- read_csv("tips.csv")
> df <- mutate(df, percent = tip / bill * 100)  
> write_csv(df, "percent.csv")                  
> q("no")
```

< percent.csv trim 5

rush run -t 'mutate(df, percent = tip / bill * 100)' tips.csv > percent.csv

rush run --help

rush run -n --tidyverse 'mutate(df, percent = tip / bill * 100)' tips.csv

$ < percent.csv rush run 'mean(df$percent)' -
16.0802581722505
 
$ < percent.csv rush run 'max(df$size)' -
6
 
$ < percent.csv rush run 'unique(df$time)' -
Dinner
Lunch
 
$ < percent.csv rush run 'cor(df$bill, df$tip)' -
0.675734109211365
 
$ < percent.csv rush run 'df$tip' - | trim

### visualizações

rush plot --x bill --y tip --color size --facets '~day' tips.csv

curl -s "https://iterm2.com/utilities/imgcat" > display && chmod u+x display

servewd 9999

pkill -f http.server

rush run --library ggplot2 'ggplot(df, aes(x = bill, y = tip, color = size)) +
 geom_point() + facet_wrap(~day)' tips.csv > tips.png

rush plot --x bill --y tip --color size --facets '~day' tips.csv > tips.png

R -q -e '?ggplot2::qplot' | trim 14

rush plot --help

**Bar charts**

rush plot --x time tips.csv > plot-bar.png
display plot-bar.png

**Histogram**

rush plot --x tip --fill time tips.csv

!! > plot-histogram.png

Isso acima é o mesmo q `rush plot --x tip --fill time tips.csv > plot-histogram.png`

display !$

Isso acima é o mesmo q `display plot-histogram.png`

**Density Plot**

rush plot --x tip --fill time --geom density tips.csv > plot-density.png

**Happy Little Accidents**

rush plot --x tip --y bill --color size --size day --geom path tips.csv > plot
-accident.png

**Scatter plots**

rush plot --x bill --y tip --color time tips.csv > plot-scatter.png

**Trend Lines**

rush plot --x bill --y tip --color time --geom smooth tips.csv > plot-trend.png

rush run --library ggplot2 'ggplot(df, aes(x = bill, y = tip, color = time)) + geom_point() + geom_smooth()' tips.csv > plot-trend-points.png

display plot-trend-points.png

**Box Plots**

rush plot --x 'factor(size)' --y bill --geom boxplot tips.csv > plot-boxplot.png

**Adicionando Rotulos**

rush plot --x 'factor(size)' --y bill --geom violin --title 'Distribution of b
ill amount per party size' --xlab 'Party size' --ylab 'Bill (USD)' tips.csv > pl
ot-labels.png

## Capítulo 08 - Paralelismo

echo "4^2" | bc
16

```
for i in {0..100..2}  
> do
> echo "$i^2" | bc      
> done | trim
0
4
16
36
64
100
144
196
256
324
```

**looping over lines**

curl -s "https://randomuser.me/api/1.2/?results=5&seed=dsatcl2e" > users.json
 
< users.json jq -r '.results[].email' > emails
 
bat emails

Você pode percorrer as linhas dos e-mails usando um loop while:

```
$ while read line                         ➊
> do
> echo "Sending invitation to ${line}."   ➋
> done < emails                           ➌
Sending invitation to selma.andersen@example.com.
Sending invitation to kent.clark@example.com.
Sending invitation to ditmar.niehaus@example.com.
Sending invitation to benjamin.robinson@example.com.
Sending invitation to paulo.muller@example.com.
```

```
$ while read line; do echo "You typed: ${line}."; done < /dev/stdin
one
You typed: one.
two
You typed: two.
three
You typed: three.
```

**Loop em arquivos**

```
$ for chapter in /data/*
> do
> echo "Processing Chapter ${chapter}."
> done
Processing Chapter /data/ch02.
Processing Chapter /data/ch03.
Processing Chapter /data/ch04.
Processing Chapter /data/ch05.
Processing Chapter /data/ch06.
Processing Chapter /data/ch07.
Processing Chapter /data/ch08.
Processing Chapter /data/ch09.
Processing Chapter /data/ch10.
Processing Chapter /data/csvconf.
```
Assim como na expansão de chaves, a expressão `/data/*` é primeiro expandida em uma lista pelo shell Z antes de ser processada pelo loop `for`. 

Uma alternativa mais elaborada para listar arquivos é o `find98`, que: 

- permite percorrer diretórios; 
- possibilita buscas detalhadas em propriedades como tamanho, tempo de acesso e permissões; 
- e lida com caracteres especiais como espaços e quebras de linha.

Por exemplo, a seguinte invocação do comando find lista todos os arquivos localizados no diretório /data que possuem a extensão csv e são menores que 2 kilobytes

```
$ find /data -type f -name '*.csv' -size -2k
/data/ch03/tmnt-basic.csv
/data/ch03/tmnt-missing-newline.csv
/data/ch03/tmnt-with-header.csv
/data/ch05/irismeta.csv
/data/ch05/names-comma.csv
/data/ch05/names.csv
/data/ch07/datatypes.csv
```

**Processamento Paralelo**

Seja o arquivo `slow.sh`

```shell
    #!/bin/bash
    echo "Starting job $1" | ts ➊
    duration=$((1+RANDOM%5)) ➋
    sleep $duration ➌
    echo "Job $1 took ${duration} seconds" | ts
```

Um exemplo de uso:

```
$ for i in {A..C}; do
> ./slow.sh $i & ➊
> done
[2] 386 ➋
[3] 388
[4] 391
 
$ Dec 14 11:54:18 Starting job A
Dec 14 11:54:18 Starting job B
Dec 14 11:54:18 Starting job C
Dec 14 11:54:20Dec 14 11:54:20 Job B took 2 seconds
 Job C took 2 seconds
 
[3]  - done       ./slow.sh $i
$
[4]  + done       ./slow.sh $i
$ Dec 14 11:54:23 Job A took 5 seconds
 
[2]  + done       ./slow.sh $i
$
```

### introdução ao GNU Parallel

Permita-me apresentar o `parallel`, uma ferramenta de linha de comando que permite paralelizar e distribuir comandos e pipelines. A grande vantagem dessa ferramenta é que as ferramentas existentes podem ser usadas sem qualquer modificação.

Tenha em mente que existem duas ferramentas de linha de comando com o nome parallel. Se você estiver usando a imagem do Docker, já tem a versão correta instalada. Caso contrário, você pode verificar se possui a versão correta executando parallel --version. O resultado deve ser “GNU parallel”.

```shell
$ seq 0 2 100 | parallel "echo {}^2 | bc" | trim
0
16
4
36
64
100
144
196
324
400
… with 41 more lines
```

```

$ parallel --jobs 2 ./slow.sh ::: {A..C}
Dec 14 11:54:28 Starting job B
Dec 14 11:54:31 Job B took 3 seconds
Dec 14 11:54:28 Starting job A
Dec 14 11:54:33 Job A took 5 seconds
Dec 14 11:54:32 Starting job C
Dec 14 11:54:37 Job C took 5 seconds

```

Aqui, usando a opção `--jobs`, especifico que o `parallel` pode executar no máximo duas tarefas simultaneamente. Os argumentos para `slow.sh` são especificados como um argumento em vez de serem inseridos via entrada padrão.


```
$ seq 3 | parallel cowsay
 
 ___
< 1 >
 ---
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
 ___
< 2 >
 ---
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
 ___
< 3 >
 ---
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

o comando acima é o mesmo q:

```
$ cowsay 1 > /dev/null ➊
 
$ cowsay 2 > /dev/null
 
$ cowsay 3 > /dev/null
```

seq 3 | parallel cowsay {} > /dev/null

```
$ find /data/ch03 -type f | parallel echo '{#}\) \"{}\" has basename \"{/}\"' ➊
1) "/data/ch03/tmnt-basic.csv" has basename "tmnt-basic.csv"
2) "/data/ch03/logs.tar.gz" has basename "logs.tar.gz"
3) "/data/ch03/tmnt-missing-newline.csv" has basename "tmnt-missing-newline.csv"
4) "/data/ch03/r-datasets.db" has basename "r-datasets.db"
5) "/data/ch03/top2000.xlsx" has basename "top2000.xlsx"
6) "/data/ch03/tmnt-with-header.csv" has basename "tmnt-with-header.csv"
```

< input.csv parallel --colsep , "mv {2} {1}" > /dev/null

< input.csv parallel -C, --header : "invite {name} {email}"

**controlando o numero de jobs concorrentes**

seq 5 | parallel -j0 "echo Hi {}"

seq 5 | parallel -j200% "echo Hi {}"

Por padrão, o comando `parallel` executa uma tarefa por núcleo de CPU. 
Você pode controlar o número de tarefas que serão executadas simultaneamente com a opção `jobs` ou `j`. 
Especificar um número significa que quantas tarefas serão executadas simultaneamente. 
Se você colocar um sinal de mais (+) antes do número, o comando `parallel` executará N tarefas mais o número de núcleos de CPU. 
Se você colocar um sinal de menos (-) antes do número, o comando `parallel` executará NM tarefas, 
onde N é o número de núcleos de CPU. 

Você também pode especificar uma porcentagem, sendo o padrão 100% do número de núcleos da CPU. 
O número ideal de tarefas a serem executadas simultaneamente depende dos comandos específicos que você está executando.

Se você especificar -j1, os comandos serão executados em série. 
Embora isso não faça jus ao nome da ferramenta, ainda tem suas utilidades. 
Por exemplo, quando você precisa acessar uma API que permite apenas uma conexão por vez. 
Se você especificar -j0, o comando `parallel` executará o máximo de tarefas possível em paralelo. 
Isso pode ser comparado ao seu loop com o caractere "&". Não é recomendável.

**logging e output**

seq 5 | parallel "echo \"Hi {}\" > hi-{}.txt"

seq 5 | parallel "echo Hi {}" >> one-big-file.txt

seq 10 | parallel --results outdir "curl 'https://anapioficeandfire.com/api/characters/{}' | jq -r '.aliases[0]'" 2>/dev/null 1>&2

```
$ seq 5 | parallel --tag "echo 'sqrt({})' | bc -l"
1       1
3       1.73205080756887729352
4       2.00000000000000000000
2       1.41421356237309504880
5       2.23606797749978969640
 
$ parallel --tag --keep-order "echo '{1}*{2}' | bc -l" ::: 3 4 ::: 5 6 7
3 5     15
3 6     18
3 7     21
4 5     20
4 6     24
4 7     28
```

**Criando parallel tools**

seja `pbc.sh`

```bash
#!/bin/bash
# pbc: parallel bc. First column of input CSV is mapped to {1}, second to {2}, and so forth.
# Example usage: paste -d, <(seq 100) <(seq 100 -1 1) | ./pbc 'sqrt({1}  │ *{2})'
# Dependency: GNU parallel
# Author: http://jeroenjanssens.com
parallel -C, -k -j100% "echo '$1' | bc -l"
```

```
$ seq 100 | pbc '{1}^2' | trim
1
4
9
16
25
36
49
64
81
100
… with 90 more lines
 
$ paste -d, <(seq 4) <(seq 4) <(seq 4) | pbc 'sqrt({1}+{2})^{3}'
1.41421356237309504880
4.00000000000000000000
14.69693845669906858905
63.99999999999999999969
```

**Processamento distribuido**

aws ec2 describe-instances | jq '.Reservations[].Instances[] | {public_dns: .PublicDnsName, state: .State.Name}'

aws ec2 describe-instances | jq -r '.Reservations[].Instances[] | select(.State.Name=="running") | .PublicDnsName' | tee hostnames
ec2-54-88-122-140.compute-1.amazonaws.com
ec2-54-88-89-208.compute-1.amazonaws.com

**rodando comandos em maquinas remotas**

$ parallel --nonall --sshloginfile hostnames hostname
ip-172-31-23-204
ip-172-31-23-205

$ parallel --nonall --sshlogin : hostname
data-science-toolbox

```
$ seq 2 | parallel --slf hostnames echo 2>&1
bash: parallel: command not found
parallel: Warning: Could not figure out number of cpus on ec2-54-88-122-140.comp
ute-1.amazonaws.com (). Using 1.
1
2
```

parallel --nonall --slf hostnames "sudo apt-get install -y parallel"

```
eq 1000 | parallel -N100 --pipe --slf hostnames "(hostname; wc -l) | paste -s
d:"
ip-172-31-23-204:100
ip-172-31-23-205:100
ip-172-31-23-205:100
ip-172-31-23-204:100
ip-172-31-23-205:100
ip-172-31-23-204:100
ip-172-31-23-205:100
ip-172-31-23-204:100
ip-172-31-23-205:100
ip-172-31-23-204:100
```

```
$ seq 1000 | parallel -N100 --pipe --slf hostnames "paste -sd+ | bc" | paste -sd
500500

$ seq 1000 | paste -sd+ | bc
500500
```

```
$ echo '#!/usr/bin/env bash' > add
 
$ echo 'paste -sd+ | bc' >> add
 
$ bat add
───────┬────────────────────────────────────────────────────────────────────────
       │ File: add
───────┼────────────────────────────────────────────────────────────────────────
   1   │ #!/usr/bin/env bash
   2   │ paste -sd+ | bc
───────┴────────────────────────────────────────────────────────────────────────
 
$ chmod u+x add
 
$ seq 1000 | ./add
500500
```

seq 1000 | parallel -N100 --basefile add --pipe --slf hostnames './add' | ./add

** processando arquivos em maquinas remotas **

seq 0 100 900 | parallel  "curl -sL 'http://data.cityofnewyork.us/resource/erm2-nwe9.json?\$limit=100&\$offset={}' | jq -c '.[]' | gzip > nyc-{#}.json.gz"

```
$ zcat nyc-1.json.gz | trim
{"unique_key":"52779474","created_date":"2021-12-13T02:10:31.000","agency":"NYP…
{"unique_key":"52776058","created_date":"2021-12-13T02:09:50.000","agency":"NYP…
{"unique_key":"52775678","created_date":"2021-12-13T02:08:53.000","agency":"NYP…
{"unique_key":"52782776","created_date":"2021-12-13T02:07:37.000","closed_date"…
{"unique_key":"52778629","created_date":"2021-12-13T02:07:32.000","agency":"NYP…
{"unique_key":"52776019","created_date":"2021-12-13T02:07:23.000","agency":"NYP…
{"unique_key":"52776002","created_date":"2021-12-13T02:04:07.000","agency":"NYP…
{"unique_key":"52775975","created_date":"2021-12-13T02:02:46.000","agency":"NYP…
{"unique_key":"52776757","created_date":"2021-12-13T02:01:36.000","agency":"NYP…
{"unique_key":"52780492","created_date":"2021-12-13T02:01:35.000","agency":"NYP…
… with 90 more lines
```

```
$ zcat nyc-1.json.gz | head -n 1
{"unique_key":"52779474","created_date":"2021-12-13T02:10:31.000","agency":"NYPD
","agency_name":"New York City Police Department","complaint_type":"Encampment",
"descriptor":"N/A","location_type":"Subway","status":"In Progress","community_bo
ard":"Unspecified QUEENS","borough":"QUEENS","x_coordinate_state_plane":"1039396
","y_coordinate_state_plane":"195150","open_data_channel_type":"MOBILE","park_fa
cility_name":"Unspecified","park_borough":"QUEENS","bridge_highway_name":"E","br
idge_highway_segment":"Mezzanine","latitude":"40.702146602995356","longitude":"-
73.80111202259863","location":{"latitude":"40.702146602995356","longitude":"-73.
80111202259863","human_address":"{\"address\": \"\", \"city\": \"\", \"state\":
\"\", \"zip\": \"\"}"},":@computed_region_efsh_h5xi":"24340",":@computed_region_
f5dn_yrer":"41",":@computed_region_yeji_bk3q":"3",":@computed_region_92fq_4b7q":
"6",":@computed_region_sbqj_enih":"61"}


$ zcat nyc*json.gz | 
> jq -r '.borough' | tr '[A-Z] ' '[a-z]_' | sort | uniq -c | sort -nr | awk '{print $2","$1}' | header -a borough,count | 
> csvlook
│ borough       │ count │
├───────────────┼───────┤
│ brooklyn      │   285 │
│ queens        │   271 │
│ manhattan     │   226 │
│ bronx         │   200 │
│ staten_island │    18 │


$ ls *.json.gz | 
> parallel -v --basefile jq \ 
> --trc {.}.csv \ 
> --slf hostnames \ 
> "zcat {} | ./jq -r '.borough' | tr '[A-Z] ' '[a-z]_' | sort | uniq -c | awk '{
print \$2\",\"\$1}' > {.}.csv"

Se, durante esse processo, você executar o comando `ls` 
em uma das máquinas remotas, verá que o comando `parallel` 
de fato transfere (e limpa) o binário `jq`, os arquivos JSON 
e os arquivos CSV.

$ ssh $(head -n 1 hostnames) ls

> cat nyc-1.json.csv
bronx,3
brooklyn,5
manhattan,24
queens,3
staten_island,2

$ cat nyc*csv | header -a borough,count |
> rush run -t 'group_by(df, borough) %>% summarize(count = sum(count))' - |
> csvsort -rc count | csvlook
│ borough       │ count │
├───────────────┼───────┤
│ brooklyn      │   285 │
│ queens        │   271 │
│ manhattan     │   226 │
│ bronx         │   200 │
│ staten_island │    18 │


$ cat nyc*csv | header -a borough,count |
> csvsql --query 'SELECT borough, SUM(count) AS count FROM stdin GROUP BY boroug
h ORDER BY count DESC' |
> csvlook
│ borough       │ count │
├───────────────┼───────┤
│ brooklyn      │   285 │
│ queens        │   271 │
│ manhattan     │   226 │
│ bronx         │   200 │
│ staten_island │    18 │
```

## Capitulo 09 - Modelando

Abordaremos:

- redução de dimensionalidade - usando `tapkee`
- regressão 
- classificação

- prevendo a qualidade de vinhos com `vw`
- classificando vinhos tinto e branco com `skll`

parallel "curl -sL http://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-{}.csv > wine-{}.csv" ::: red white

O triplo ':' é apenas outra forma de passar dados para `parallel`

cp /data/.cache/wine-*.csv .

```
$ < wine-red.csv nl | ➊
> fold | ➋
> trim
     1  "fixed acidity";"volatile acidity";"citric acid";"residual sugar";"chlor
ides";"free sulfur dioxide";"total sulfur dioxide";"density";"pH";"sulphates";"a
lcohol";"quality"
     2  7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5
     3  7.8;0.88;0;2.6;0.098;25;67;0.9968;3.2;0.68;9.8;5
     4  7.8;0.76;0.04;2.3;0.092;15;54;0.997;3.26;0.65;9.8;5
     5  11.2;0.28;0.56;1.9;0.075;17;60;0.998;3.16;0.58;9.8;6
     6  7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5
     7  7.4;0.66;0;1.8;0.075;13;40;0.9978;3.51;0.56;9.4;5
     8  7.9;0.6;0.06;1.6;0.069;15;59;0.9964;3.3;0.46;9.4;5
… with 1592 more lines
 
$ < wine-white.csv nl | fold | trim
     1  "fixed acidity";"volatile acidity";"citric acid";"residual sugar";"chlor
ides";"free sulfur dioxide";"total sulfur dioxide";"density";"pH";"sulphates";"a
lcohol";"quality"
     2  7;0.27;0.36;20.7;0.045;45;170;1.001;3;0.45;8.8;6
     3  6.3;0.3;0.34;1.6;0.049;14;132;0.994;3.3;0.49;9.5;6
     4  8.1;0.28;0.4;6.9;0.05;30;97;0.9951;3.26;0.44;10.1;6
     5  7.2;0.23;0.32;8.5;0.058;47;186;0.9956;3.19;0.4;9.9;6
     6  7.2;0.23;0.32;8.5;0.058;47;186;0.9956;3.19;0.4;9.9;6
     7  8.1;0.28;0.4;6.9;0.05;30;97;0.9951;3.26;0.44;10.1;6
     8  6.2;0.32;0.16;7;0.045;30;136;0.9949;3.18;0.47;9.6;6
… with 4891 more lines
 
$ wc -l wine-{red,white}.csv
  1600 wine-red.csv
  4899 wine-white.csv
  6499 total
```

for COLOR in red white; do
< wine-$COLOR.csv tr '[A-Z]; ' '[a-z],_' | tr -d \" > wine-${COLOR}-clean.csv
done

csvstack -g red,white -n type wine-{red,white}-clean.csv | xsv select 2-,1 > wine.csv 

```
$ csvstat wine.csv --nulls
  1. fixed_acidity: False
  2. volatile_acidity: False
  3. citric_acid: False
  4. residual_sugar: False
  5. chlorides: False
  6. free_sulfur_dioxide: False
  7. total_sulfur_dioxide: False
  8. density: False
  9. ph: False
 10. sulphates: False
 11. alcohol: False
 12. quality: False
 13. type: False


$ rush run -t 'ggplot(df, aes(x = quality, fill = type)) + geom_density(adjust = 3, alpha = 0.5)' wine.csv > wine-quality.png
 
$ display wine-quality.png

$ rush plot --x alcohol --y quality --color type --geom smooth wine.csv > wine-alcohol-vs-quality.png
 
$ display wine-alcohol-vs-quality.png

```

**Usando tapkee para dimensionalidade reduzida**

O objetivo da redução de dimensionalidade é mapear pontos de dados de alta dimensão em um mapeamento de menor dimensão. O desafio é manter pontos de dados semelhantes próximos uns dos outros no mapeamento de menor dimensão.

A redução de dimensionalidade é frequentemente considerada parte da exploração. É útil quando há muitas características para serem plotadas. Você poderia criar uma matriz de dispersão, mas isso mostraria apenas duas características por vez. Também é útil como uma etapa de pré-processamento para outros algoritmos de aprendizado de máquina.

A maioria dos algoritmos de redução de dimensionalidade não são supervisionados. Isso significa que eles não utilizam os rótulos dos pontos de dados para construir o mapeamento de menor dimensionalidade.

```
$ rush run --tidyverse --output wine-scaled.csv \
> 'select(df, -type) %>% ➊
> scale() %>% ➋
> as_tibble() %>% ➌
> mutate(type = df$type)' wine.csv ➍
 
$ csvlook wine-scaled.csv
│ fixed_acidity │ volatile_acidity │ citric_acid │ residual_sugar │ chlorides │…
├───────────────┼──────────────────┼─────────────┼────────────────┼───────────┤…
│        0.142… │           2.189… │     -2.193… │        -0.745… │    …
│        0.451… │           3.282… │     -2.193… │        -0.598… │    …
│        0.451… │           2.553… │     -1.917… │        -0.661… │    …
│        3.074… │          -0.362… │      1.661… │        -0.745… │    …
│        0.142… │           2.189… │     -2.193… │        -0.745… │    …
│        0.142… │           1.946… │     -2.193… │        -0.766… │    …
│        0.528… │           1.581… │     -1.780… │        -0.808… │    …
│        0.065… │           1.885… │     -2.193… │        -0.892… │    …
… with 6489 more lines
```

Agora aplicamos técnicas de redução de dimensionalidade e visualizamos o mapeamento usando o Rio-scatter:

```
$ xsv select '!type' wine-scaled.csv | header -d | 
> tapkee --method pca | tee wine-pca.txt | trim
-0.568882,3.34818
-1.19724,3.22835
-0.952507,3.23722
-1.60046,1.67243
-0.568882,3.34818
-0.556231,3.15199
-0.53894,2.28288
1.104,2.56479
0.231315,2.86763
-1.18363,1.81641
… with 6487 more lines


$ < wine-pca.txt header -a pc1,pc2 | paste -d, - <(xsv select type wine-scaled.csv) | 
> tee wine-pca.csv | csvlook
│      pc1 │     pc2 │ type  │
├──────────┼─────────┼───────┤
│  -0.569… │  3.348… │ red   │
│  -1.197… │  3.228… │ red   │
│  -0.953… │  3.237… │ red   │
│  -1.600… │  1.672… │ red   │
│  -0.569… │  3.348… │ red   │
│  -0.556… │  3.152… │ red   │
│  -0.539… │  2.283… │ red   │
│   1.104… │  2.565… │ red   │
… with 6489 more lines



$ rush plot --x pc1 --y pc2 --color type --shape type wine-pca.csv > wine-pca.png
 
$ display wine-pca.png

```

Vamos realizar o t-SNE com a mesma abordagem.

```
$ xsv select '!type' wine-scaled.csv | header -d | 
> tapkee --method t-sne | header -a x,y | 
> paste -d, - <(xsv select type wine-scaled.csv) | 
> rush plot --x x --y y --color type --shape type > wine-tsne.png ➏

$ display wine-tsne.png
```

**Regressão com VW - Vowpal Wabbit**

**preparando os dados** 

```
$ csv2vw wine-white-clean.csv --label quality | trim
6 | alcohol:8.8 chlorides:0.045 citric_acid:0.36 density:1.001 fixed_acidity:7 …
6 | alcohol:9.5 chlorides:0.049 citric_acid:0.34 density:0.994 fixed_acidity:6.…
6 | alcohol:10.1 chlorides:0.05 citric_acid:0.4 density:0.9951 fixed_acidity:8.…
6 | alcohol:9.9 chlorides:0.058 citric_acid:0.32 density:0.9956 fixed_acidity:7…
6 | alcohol:9.9 chlorides:0.058 citric_acid:0.32 density:0.9956 fixed_acidity:7…
6 | alcohol:10.1 chlorides:0.05 citric_acid:0.4 density:0.9951 fixed_acidity:8.…
6 | alcohol:9.6 chlorides:0.045 citric_acid:0.16 density:0.9949 fixed_acidity:6…
6 | alcohol:8.8 chlorides:0.045 citric_acid:0.36 density:1.001 fixed_acidity:7 …
6 | alcohol:9.5 chlorides:0.049 citric_acid:0.34 density:0.994 fixed_acidity:6.…
6 | alcohol:11 chlorides:0.044 citric_acid:0.43 density:0.9938 fixed_acidity:8.…
… with 4888 more lines

$ csv2vw wine-white-clean.csv --label quality | shuf | split -d -n r/5 - wine-part-
 
$ wc -l wine-part-*
   980 wine-part-00
   980 wine-part-01
   980 wine-part-02
   979 wine-part-03
   979 wine-part-04
  4898 total

$ mv wine-part-00 wine-test.vw
 
$ cat wine-part-* > wine-train.vw
 
$ rm wine-part-*
 
$ wc -l wine-*.vw
   980 wine-test.vw
  3918 wine-train.vw
  4898 total
```

**treinando o modelo**

```
$ vw \
> --data wine-train.vw --final_regressor wine.model --passes 10 --cache_file wine.cache \ 
> --nn 3 --quadratic :: --l2 0.000005 --bit_precision 25 
```

**testando o modelo**

```
$ vw --data wine-test.vw --initial_regressor wine.model --testonly --predictions predictions > --quiet 
 
$ bat predictions | trim
6.702528
6.537283
5.633761
6.569905
5.934127
5.485150
5.768181
6.452881
4.978302
5.834136
… with 970 more lines
```

```
$ paste -d, predictions <(cut -d '|' -f 1 wine-test.vw) | tee results.csv |
> awk -F, '{E+=sqrt(($1-$2)^2)} END {print "MAE: " E/NR}' | cowsay 
 _______________
< MAE: 0.586385 >
 ---------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||

$ < results.csv header -a "predicted,observed" > rush plot --x observed --y predicted --geom jitter > wine-regression.png
 
$ display wine-regression.png

$ vw -d wine-train.vw -f wine2.model --quiet 
 
$ vw -data wine-test.vw -i wine2.model -t -p predictions --quiet 
 
$ paste -d, predictions <(cut -d '|' -f 1 wine-test.vw) | awk -F, '{E+=sqrt(($1-$2)^2)} END {print "MAE: " E/NR}'
MAE: 0.61905

```

**classificação com scikit learn laboratory**

```
$ alias skll=run_experiment
 
$ skll
usage: run_experiment [-h] [-a NUM_FEATURES] [-A] [-k] [-l] [-m MACHINES]
                      [-q QUEUE] [-r] [-v] [--version]
                      config_file [config_file ...]
run_experiment: error: the following arguments are required: config_file
```

Espera-se que os conjuntos de dados de treinamento e teste tenham os mesmos nomes de arquivo, localizados em diretórios separados.

Como as previsões não estão necessariamente na mesma ordem do conjunto de dados original, adicionei uma coluna, `id`, que contém um identificador único para que eu possa associar as previsões aos pontos de dados corretos. Vamos criar um conjunto de dados balanceado.

```
$ NUM_RED="$(< wine-red-clean.csv wc -l)" 
 
$ csvstack -n type -g red,white >  wine-red-clean.csv <(< wine-white-clean.csv body shuf | head -n $NUM_RED) |
> body shuf | nl -s, -w1 -v0 | sed '1s/0,/id,/' | tee wine-balanced.csv | csvlook
│    id │ type  │ fixed_acidity │ volatile_acidity │ citric_acid │ residual_sug…
├───────┼───────┼───────────────┼──────────────────┼─────────────┼─────────────…
│     1 │ white │          7.30 │            0.300 │        0.42 │           7.…
│     2 │ white │          6.90 │            0.210 │        0.81 │           1.…
│     3 │ red   │          7.80 │            0.760 │        0.04 │           2.…
│     4 │ red   │          7.90 │            0.300 │        0.68 │           8.…
│     5 │ red   │          8.80 │            0.470 │        0.49 │           2.…
│     6 │ white │          6.40 │            0.150 │        0.29 │           1.…
│     7 │ white │          7.80 │            0.210 │        0.34 │          11.…
│     8 │ white │          7.00 │            0.130 │        0.37 │          12.…
… with 3190 more lines
```

Divindo o dataset entre treino e teste:

```
$ mkdir -p {train,test}
 
$ HEADER="$(< wine-balanced.csv header)"

$ < wine-balanced.csv header -d | shuf | split -d -n r/5 - wine-part-
 
$ wc -l wine-part-*
   640 wine-part-00
   640 wine-part-01
   640 wine-part-02
   639 wine-part-03
   639 wine-part-04
  3198 total
 
$ cat wine-part-00 | header -a $HEADER > test/features.csv && rm wine-part-00
 
$ cat wine-part-* | header -a $HEADER > train/features.csv && rm wine-part-*
 
$ wc -l t*/features.csv
   641 test/features.csv
  2559 train/features.csv
  3200 total
```

**rodando o experimento**

Considere o arquivo `classify.cfg`:

```bash
1   │ [General]
   2   │ experiment_name = wine
   3   │ task = evaluate
   4   │
   5   │ [Input]
   6   │ train_directory = train
   7   │ test_directory = test
   8   │ featuresets = [["features"]]
   9   │ feature_scaling = both
  10   │ label_col = type
  11   │ id_col = id
  12   │ shuffle = true
  13   │ learners = ["KNeighborsClassifier", "LogisticRegression", "DecisionTree
       │ Classifier", "RandomForestClassifier"]
  14   │ suffix = .csv
  15   │
  16   │ [Tuning]
  17   │ grid_search = false
  18   │ objectives = ["neg_mean_squared_error"]
  19   │ param_grids = [{}, {}, {}, {}]
  20   │
  21   │ [Output]
  22   │ logs = output
  23   │ results = output
  24   │ predictions = output
  25   │ models = output
```

skll -l classify.cfg 2>/dev/null

**Analisando [Parsing] os resultados**

```
$ ls -1 output
wine_features_DecisionTreeClassifier.log
wine_features_DecisionTreeClassifier.model
wine_features_DecisionTreeClassifier_predictions.tsv
wine_features_DecisionTreeClassifier.results
wine_features_DecisionTreeClassifier.results.json
wine_features_KNeighborsClassifier.log
wine_features_KNeighborsClassifier.model
wine_features_KNeighborsClassifier_predictions.tsv
wine_features_KNeighborsClassifier.results
wine_features_KNeighborsClassifier.results.json
wine_features_LogisticRegression.log
wine_features_LogisticRegression.model
wine_features_LogisticRegression_predictions.tsv
wine_features_LogisticRegression.results
wine_features_LogisticRegression.results.json
wine_features_RandomForestClassifier.log
wine_features_RandomForestClassifier.model
wine_features_RandomForestClassifier_predictions.tsv
wine_features_RandomForestClassifier.results
wine_features_RandomForestClassifier.results.json
wine.log
wine_summary.tsv

< output/wine_summary.tsv csvsql --query "SELECT learner_name, accuracy FROM s
tdin ORDER BY accuracy DESC" | csvlook -I
│ learner_name           │ accuracy  │
├────────────────────────┼───────────┤
│ RandomForestClassifier │ 0.9921875 │
│ LogisticRegression     │ 0.990625  │
│ KNeighborsClassifier   │ 0.9890625 │
│ DecisionTreeClassifier │ 0.984375  │

$ jq -r '.[] | "\(.learner_name):\n\(.result_table)\n"' output/*.json
DecisionTreeClassifier:
+-------+-------+---------+-------------+----------+-------------+
|       |   red |   white |   Precision |   Recall |   F-measure |
+=======+=======+=========+=============+==========+=============+
|   red | [313] |       7 |       0.991 |    0.978 |       0.984 |
+-------+-------+---------+-------------+----------+-------------+
| white |     3 |   [317] |       0.978 |    0.991 |       0.984 |
+-------+-------+---------+-------------+----------+-------------+
(row = reference; column = predicted)
 
KNeighborsClassifier:
+-------+-------+---------+-------------+----------+-------------+
|       |   red |   white |   Precision |   Recall |   F-measure |
+=======+=======+=========+=============+==========+=============+
|   red | [314] |       6 |       0.997 |    0.981 |       0.989 |
+-------+-------+---------+-------------+----------+-------------+
| white |     1 |   [319] |       0.982 |    0.997 |       0.989 |
+-------+-------+---------+-------------+----------+-------------+
(row = reference; column = predicted)
 
LogisticRegression:
+-------+-------+---------+-------------+----------+-------------+
|       |   red |   white |   Precision |   Recall |   F-measure |
+=======+=======+=========+=============+==========+=============+
|   red | [315] |       5 |       0.997 |    0.984 |       0.991 |
+-------+-------+---------+-------------+----------+-------------+
| white |     1 |   [319] |       0.985 |    0.997 |       0.991 |
+-------+-------+---------+-------------+----------+-------------+
(row = reference; column = predicted)
 
RandomForestClassifier:
+-------+-------+---------+-------------+----------+-------------+
|       |   red |   white |   Precision |   Recall |   F-measure |
+=======+=======+=========+=============+==========+=============+
|   red | [315] |       5 |       1.000 |    0.984 |       0.992 |
+-------+-------+---------+-------------+----------+-------------+
| white |     0 |   [320] |       0.985 |    1.000 |       0.992 |
+-------+-------+---------+-------------+----------+-------------+
(row = reference; column = predicted)

```

---
**FIM**
---

