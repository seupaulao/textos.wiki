
## capitulo 01 02

docker pull datasciencetoolbox/dsatcl2e

docker run --rm -it datasciencetoolbox/dsatcl2e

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

echo ' hello     world!' |
> sed -re 's/hello/bye/' | 
> sed -re 's/\s+/ /g' | 
> sed -re 's/\s+//' 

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

< names.csv csvsql --query "SELECT id, first_name || ' ' || last_name "\
> "AS full_name, born FROM stdin" | csvlook -I

`Only csvsql is able to combine first_name and full_name:`

< names-comma.csv sed -re '1s/.*/id,full_name,born/g;2,$s/(.*),(.*),(.*),(.*)/
\1,\3 \2,\4/g' | tail -n 1

< names-comma.csv awk -F, 'BEGIN{OFS=","; print "id,full_name,born"} {if(NR >
1) {print $1,$3" "$2,$4}}' | tail -n 1

< names-comma.csv | cols -c first_name,last_name tr \",\" \" \" |
> header -r full_name,id,born | csvcut -c id,full_name,born | tail -n 1

< names-comma.csv csvsql --query "SELECT id, first_name || ' ' || last_name AS
 full_name, born FROM stdin" | tail -n 1

< names-comma.csv rush run -t 'unite(df, full_name, first_name, last_name, sep
 = " ")' - | tail -n 1

### combinando multiplos csv

< tips.csv csvcut -c bill,tip | tee bills.csv | head -n 3 | csvlook

< tips.csv csvcut -c day,time | tee datetime.csv |
> head -n 3 | csvlook -I

< tips.csv csvcut -c sex,smoker,size | tee customers.csv |
> head -n 3 | csvlook

paste -d, {bills,customers,datetime}.csv | head -n 3 | csvlook -I

### juntando

csvlook irismeta.csv

csvjoin -c species iris.csv irismeta.csv | csvcut -c sepal_length,sepal_width,
species,usda_id | sed -n '1p;49,54p' | csvlook

csvsql --query 'SELECT i.sepal_length, i.sepal_width, i.species, m.usda_id FRO
M iris i JOIN irismeta m ON (i.species = m.species)' iris.csv irismeta.csv | sed
 -n '1p;49,54p' | csvlook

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




