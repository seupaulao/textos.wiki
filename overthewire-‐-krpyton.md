### nivel 0 -> 1


krypton.labs.overthewire.org with username krypton1 using SSH on port 2231.

echo 'S1JZUFRPTklTR1JFQVQ=' | base64 -d

ssh krypton.labs.overthewire.org -p 2231 -l krypton1 ou ssh krypton1@krypton.labs.overthewire.org -p 2231
KRYPTONISGREAT

### nivel 1 -> 2

ROT13 com tr

cat krypton2 | tr 'a-zA-Z' 'n-za-mN-ZA-M'

LEVEL TWO PASSWORD ROTTEN

--> ROTTEN é o password

### nivel 2 -> 3 === ROT Caesar Crypt

passo 0. login e abrindo objetivo 
ssh krypton2@krypton.labs.overthewire.org -p 2231
ROTTEN

cat /krypton/krypton2/krypton3
OMQEMDUEQMEK

passo 1. realizar a operação descrita no final do README

note que usamos /etc/issue encriptado

cat /etc/issue
Ubuntu 24.04 LTS \n \l

cat ciphertext 
GNGZFGXFEZX

passo 2. com os valores do texto encriptado novo fazer um de-para e extrair o ROT

plain:  U b u n t u ...
cipher: G N G Z F G ...

A ideia pra achar o a decriptação é achar a letra "A" na forma encriptada, na sequencia do arquivo sera a letra que inicia a rotacao

   a. ou seja, encriptei o arquivo com "ABCDEFGHIJKLMNOPQ"
   b. o cipher text fica   : MNOPQRSTUVWXYZABC
   c. qual elemento em (a) corresponde a letra 'A' do passo (b) ==> é a letra 'O'
   
   logo o elemento inicial da sequencia será 'o', o codigo do rot sera algo do tipo >> o-za-nO-ZA-N
   ==> A-N [porque N é a última letra antes do O, se O é o inicio do novo alfabeto, N é a letra final]  
   
   Entao o programa encypt faz o seguinte
   
   $$ echo 'TEXTO OBJETIVO' | tr o-za-nO-ZA-N a-zA-Z

então a solução para descriptografar é:

$$ cat /krypton/krypton2/krypton3 | tr a-zA-Z o-za-nO-ZA-N

--> CAESARISEASY



