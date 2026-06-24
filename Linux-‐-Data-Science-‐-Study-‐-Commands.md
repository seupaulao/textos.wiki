
## capitulo 01 02 03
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

## capitulo 04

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

# top-words-1.sh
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

#!/usr/bin/env bash

sed -i '2d' top-words-4.sh

- o comando acima extrai a segunda linha do curl

# top-words-4.sh
#!/usr/bin/env bash
tr '[:upper:]' '[:lower:]' |
grep -oE "[a-z\']{2,}" |
sort |
grep -Fvwf stopwords | 
uniq -c |
sort -nr |
head -n 10

- agora posso entrar assim:

curl -sL 'https://www.gutenberg.org/files/11/11-0.txt' | ./top-words-4.sh

curl -sL 'https://www.gutenberg.org/files/12/12-0.txt' | ./top-words-4.sh

man bash | ./top-words-4.sh

cp -v top-words-{4,5}.sh

### Arguments - top-words-5.sh

#!/usr/bin/env bash

NUM_WORDS="${1:-10}"

tr '[:upper:]' '[:lower:]' |
grep -oE "[a-z\']{2,}" |
sort |
grep -Fvwf stopwords | 
uniq -c |
sort -nr |
head -n "${NUM_WORDS}"

curl -sL "https://www.gutenberg.org/files/11/11-0.txt" > alice.txt

< alice.txt ./top-words-5.sh 20

< alice.txt ./top-words-5.sh

### 4.2.6 Step 6: Extend Your PATH

cp -v top-words{-5.sh,}

export PATH="${PATH}:/data/ch04"

curl "https://www.gutenberg.org/files/11/11-0.txt" | top-words 10

### criando comandos com python e R

top-words.py

   1   │ #!/usr/bin/env python
   2   │ import re
   3   │ import sys
   4   │
   5   │ from collections import Counter
   6   │ from urllib.request import urlopen
   7   │
   8   │ def top_words(text, n):
   9   │     with urlopen("https://raw.githubusercontent.com/stopwords-iso/stopw
       │ ords-en/master/stopwords-en.txt") as f:
  10   │         stopwords = f.read().decode("utf-8").split("\n")
  11   │
  12   │     words = re.findall("[a-z']{2,}", text.lower())
  13   │     words = (w for w in words if w not in stopwords)
  14   │
  15   │     for word, count in Counter(words).most_common(n):
  16   │         print(f"{count:>7} {word}")
  17   │
  18   │
  19   │ if __name__ == "__main__":
  20   │     text = sys.stdin.read()
  21   │
  22   │     try:
  23   │         n = int(sys.argv[1])
  24   │     except:
  25   │         n = 10
  26   │
  27   │     top_words(text, n)

top-word.R

     │ File: top-words.R
───────┼────────────────────────────────────────────────────────────────────────
   1   │ #!/usr/bin/env Rscript
   2   │ n <- as.integer(commandArgs(trailingOnly = TRUE))
   3   │ if (length(n) == 0) n <- 10
   4   │
   5   │ f_stopwords <- url("https://raw.githubusercontent.com/stopwords-iso/sto
       │ pwords-en/master/stopwords-en.txt")
   6   │ stopwords <- readLines(f_stopwords, warn = FALSE)
   7   │ close(f_stopwords)
   8   │
   9   │ f_text <- file("stdin")
  10   │ lines <- tolower(readLines(f_text))
  11   │
  12   │ words <- unlist(regmatches(lines, gregexpr("[a-z']{2,}", lines)))
  13   │ words <- words[is.na(match(words, stopwords))]
  14   │
  15   │ counts <- sort(table(words), decreasing = TRUE)
  16   │ cat(sprintf("%7d %s\n", counts[1:n], names(counts[1:n])), sep = "")
  17   │ close(f_text)

time < alice.txt top-words 5
time < alice.txt top-words.py 5
time < alice.txt top-words.R 5