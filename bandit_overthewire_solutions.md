
========>  BANDIT  <========


level 00 

ssh bandit0@bandit.labs.overthewire.org -p 2220

ls -la 

cat readme

NH2SXQwcBdpmTEzi3bvBHMM9H66vVXjL

level 01

ssh bandit1@bandit.labs.overthewire.org -p 2220

ls -la 

cat ./-

ou

cat < -

rRGizSaX8Mk1RTb1CNQoXTcYZWU6lgzi

level 02

ssh bandit2@bandit.labs.overthewire.org -p 2220

ls -a 

cat spaces\ in\ this\ filename

cat "spaces in this filename"

aBZ0W5EmUfAf7kHTQeOwd8bauFJ2lAiG

level 03

ssh bandit3@bandit.labs.overthewire.org -p 2220

cd inhere

ls -la 

cat .hidden

2EW7BBsr6aMMoJ2HjW067dm8EgX26xNe

level 04

ssh bandit4@bandit.labs.overthewire.org -p 2220

cd inhere 

ls -la 

file ./*

mostra os tipos de arquivos, procuramos um arquivo ASCII text, os demais não dá pra ler pois são de dados

ou

find . -type  f   -exec file {} +

Now, let’s explain what is the above

“.” is for current directory
-type f is for the type which is “file”
-exec to execute a command (which we are executing the “file” command
{} is the find output ( which are the files we have)
+ is to combine the arguments 

This might be best illustrated with an example. Let's say that find turns up these files:

file1
file2
file3

Using -exec with a semicolon (find . -exec ls '{}' \;), will execute

ls file1
ls file2
ls file3

But if you use a plus sign instead (find . -exec ls '{}' \+), as many filenames as possible are passed as arguments to a single command:

ls file1 file2 file3
The number of filenames is only limited by the system's maximum command line length. If the command exceeds this length, the command will be called multiple times.


cat ./-file07

lrIWWI6bB37kxfiCQZqUdOIYfr6eEeqR

level 05

ssh bandit5@bandit.labs.overthewire.org -p 2220
ls -la 
cd inhere 
ls -la 
find . -type f -size 1033c

“.” is for current directory
-type f is for the type which is “file”
-size is to specify the size of the file we’re searching for
c is for bytes

cat ./maybehere07/.file2

P4L4vucdmLnm8I7Vl7jG1ApGSfjYKqJU

level 06

ssh bandit6@bandit.labs.overthewire.org -p 2220

find / -type f -group bandit6 -user bandit7 -size 33c

--> saida cheia de warnings ou permission denied 

para limpar a saida usamos 2> /dev/null

find / -type f -group bandit6 -user bandit7 -size 33c 2> /dev/null

Explicando o comando acima 

“/” is for root directory
-type f is for the type which is “file”
-size is to specify the size of the file we’re searching for
c is for bytes
-group to specify the group name
-user is to specify the user
2> /dev/null to not display errors


cat /var/lib/dpkg/info/bandit7.password
z7WtoNQU2XfjmMtWA8u5rN4vzqu4v99S


level 07
ssh bandit7@bandit.labs.overthewire.org -p 2220

cat data.txt | grep millionth

TESKZC0XvTetK0S9xNwm25STk5iWrBvP

level 08
ssh bandit8@bandit.labs.overthewire.org -p 2220

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

cat data.txt | sort | uniq -u

EN632PlfYiZbn3PhVK3XOGSlNInNE00t

level 09
ssh bandit9@bandit.labs.overthewire.org -p 2220

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

cat data.txt | strings | grep ===

G7w8LIi6J3kTb8A7j9LgrywtEUlyyp6s

level 10
ssh bandit10@bandit.labs.overthewire.org -p 2220

The password for the next level is stored in the file data.txt, which contains base64 encoded data

cat data.txt | base64 -d

The password is 6zPeziLdR2RKNdNYFNb6nVCKzphlXHBM

level 11
ssh bandit11@bandit.labs.overthewire.org -p 2220

The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions

Exemplo de ROT13 com tr 

tr 'A-Za-z' 'N-ZA-Mn-za-m' <<< "a senha eh ThisIsSpart4!"

Solução:

cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'

The password is JVNBBFSmZwKKOP0XbFXOoW8chDz5yVRv

level 12
ssh bandit12@bandit.labs.overthewire.org -p 2220

The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. 
For this level it may be useful to create a directory under /tmp in which you can work using mkdir. 
For example: mkdir /tmp/myname123. Then copy the datafile using cp, and rename it using mv (read the manpages!)

Commands you may need to solve this level
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd, mkdir, cp, mv, file

Leitura
https://en.wikipedia.org/wiki/Hex_dump

1. mkdir /tmp/trabalho
2. mv data.txt /tmp/trabalho
3. xxd -r data.txt zipfile.out

verificar o tipo de arquivo 
file zipfile.out  

mv zipfile.out zipfile.out.EXTENSAO_RELATIVA

EXTENSAO_RELATIVA 

se for gzip 
   renomeia para arquivo.gz 
   extrair gzip -d arquivo.gz 
   
se for bzip2 
   renomeia para arquivo.bz2 
   extrair bzip2 -d arquivo.bz2 

se for tar 
   renomeia para arquivo.tar 
   extrair tar -xvf arquivo.tar 
 
no final vai dar 

$ file data8.bin

data8.bin: ASCII text

$ cat data8.bin 

The password is wbWdlBxEir4CaE8LaPhauuOo6pwRmrDw

level 13
ssh bandit13@bandit.labs.overthewire.org -p 2220

The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. 
For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. 
Note: localhost is a hostname that refers to the machine you are working on

Commands you may need to solve this level
ssh, telnet, nc, openssl, s_client, nmap

Helpful Reading Material

https://help.ubuntu.com/community/SSH/OpenSSH/Keys

cat ssh_private_key

download 

coloque o conteudo num arquivo chamado private_key

chmod 600 private_key 

ssh_add private_key --- nao precisa 

level 14 

The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

ssh -i private_key bandit14@bandit.labs.overthewire.org -p 2220

cat /etc/bandit_pass/bandit14

fGrHPx402xGC7U7rXKDaxiWFTOiF0ENq

telnet localhost 30000

jN2kgmIXJ6fShzhT2avhotn4Zcka6tnt

nc localhost 30000 [outra solução]

level 15
ssh bandit15@bandit.labs.overthewire.org -p 2220

The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL encryption.

Helpful note: Getting “HEARTBEATING” and “Read R BLOCK”? Use -ign_eof and read the “CONNECTED COMMANDS” section in the manpage. 
Next to ‘R’ and ‘Q’, the ‘B’ command also works in this version of that command…

openssl s_client localhost:30001

Let’s Explain the above command

openssl
s_client implements a generic SSL client which connects to a remote host using SSL, 

-connect to initiate the connection to the server

JQttfApK4SeyHwDlI9SXGR50qclOAil1

level 16

Level Goal

The credentials for the next level can be retrieved by submitting the password of the current level 
to a port on localhost in the range 31000 to 32000. 
First find out which of these ports have a server listening on them. 
Then find out which of those speak SSL and which don’t. 
There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.

Commands you may need to solve this level
ssh, telnet, nc, openssl, s_client, nmap

Helpful Reading Material
Port scanner on Wikipedia

ssh bandit16@bandit.labs.overthewire.org -p 2220

nmap -p 31000-32000 localhost 

openssl s_client localhost:31790

-----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAvmOkuifmMg6HL2YPIOjon6iWfbp7c3jx34YkYWqUH57SUdyJ
imZzeyGC0gtZPGujUSxiJSWI/oTqexh+cAMTSMlOJf7+BrJObArnxd9Y7YT2bRPQ
Ja6Lzb558YW3FZl87ORiO+rW4LCDCNd2lUvLE/GL2GWyuKN0K5iCd5TbtJzEkQTu
DSt2mcNn4rhAL+JFr56o4T6z8WWAW18BR6yGrMq7Q/kALHYW3OekePQAzL0VUYbW
JGTi65CxbCnzc/w4+mqQyvmzpWtMAzJTzAzQxNbkR2MBGySxDLrjg0LWN6sK7wNX
x0YVztz/zbIkPjfkU1jHS+9EbVNj+D1XFOJuaQIDAQABAoIBABagpxpM1aoLWfvD
KHcj10nqcoBc4oE11aFYQwik7xfW+24pRNuDE6SFthOar69jp5RlLwD1NhPx3iBl
J9nOM8OJ0VToum43UOS8YxF8WwhXriYGnc1sskbwpXOUDc9uX4+UESzH22P29ovd
d8WErY0gPxun8pbJLmxkAtWNhpMvfe0050vk9TL5wqbu9AlbssgTcCXkMQnPw9nC
YNN6DDP2lbcBrvgT9YCNL6C+ZKufD52yOQ9qOkwFTEQpjtF4uNtJom+asvlpmS8A
vLY9r60wYSvmZhNqBUrj7lyCtXMIu1kkd4w7F77k+DjHoAXyxcUp1DGL51sOmama
+TOWWgECgYEA8JtPxP0GRJ+IQkX262jM3dEIkza8ky5moIwUqYdsx0NxHgRRhORT
8c8hAuRBb2G82so8vUHk/fur85OEfc9TncnCY2crpoqsghifKLxrLgtT+qDpfZnx
SatLdt8GfQ85yA7hnWWJ2MxF3NaeSDm75Lsm+tBbAiyc9P2jGRNtMSkCgYEAypHd
HCctNi/FwjulhttFx/rHYKhLidZDFYeiE/v45bN4yFm8x7R/b0iE7KaszX+Exdvt
SghaTdcG0Knyw1bpJVyusavPzpaJMjdJ6tcFhVAbAjm7enCIvGCSx+X3l5SiWg0A
R57hJglezIiVjv3aGwHwvlZvtszK6zV6oXFAu0ECgYAbjo46T4hyP5tJi93V5HDi
Ttiek7xRVxUl+iU7rWkGAXFpMLFteQEsRr7PJ/lemmEY5eTDAFMLy9FL2m9oQWCg
R8VdwSk8r9FGLS+9aKcV5PI/WEKlwgXinB3OhYimtiG2Cg5JCqIZFHxD6MjEGOiu
L8ktHMPvodBwNsSBULpG0QKBgBAplTfC1HOnWiMGOU3KPwYWt0O6CdTkmJOmL8Ni
blh9elyZ9FsGxsgtRBXRsqXuz7wtsQAgLHxbdLq/ZJQ7YfzOKU4ZxEnabvXnvWkU
YOdjHdSOoKvDQNWu6ucyLRAWFuISeXw9a/9p7ftpxm0TSgyvmfLF2MIAEwyzRqaM
77pBAoGAMmjmIJdjp+Ez8duyn3ieo36yrttF5NSsJLAbxFpdlc1gvtGCWW+9Cq0b
dxviW8+TFVEBl1O4f7HVm6EpTscdDxU+bCXWkfjuRb7Dy9GOtt9JPsX8MBTakzh3
vBgsyi/sN3RqRBcGU40fOoZyfAMT8s1m/uYv52O6IgeuZ/ujbjY=
-----END RSA PRIVATE KEY-----

level 17

ssh -i private_key bandit17@bandit.labs.overthewire.org -p 2220

There are 2 files in the homedirectory: passwords.old and passwords.new. 
The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new

NOTE: if you have solved this level and see ‘Byebye!’ when trying to log into bandit18, this is related to the next level, bandit19

Commands you may need to solve this level
cat, grep, ls, diff

diff passwords.old passwords.new

< 810zq8IK64u5A9Lb2ibdTGBtlcSZsoe8
---
> hga5tuuCLF6fFzUpnagiMN8ssu9LFrdg   [PASSWORD CORRETO - LINHA ALTERADA]

level 18 

ssh bandit18@bandit.labs.overthewire.org -p 2220

Se entrar do jeito acima, ocorre o logoff pelo problema abaixo : "...alguém alterou o .bashrc..."

The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

Commands you may need to solve this level
ssh, ls, cat

ssh bandit18@bandit.labs.overthewire.org -p 2220 'cat readme'

awhqfNnAbc1naukrpqDYcF95h7HoMTrC

level 19 

ssh bandit19@bandit.labs.overthewire.org -p 2220

To gain access to the next level, you should use the setuid binary in the homedirectory. 
Execute it without arguments to find out how to use it. 
The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

https://en.wikipedia.org/wiki/Setuid

o setuid é um arquivo chamado bandit20_do [executavel]

./bandit20-do cat /etc/bandit_pass/bandit20

VxCazJaVykI6W36BkBU0mJTCM8rR95XT

level 20

ssh bandit20@bandit.labs.overthewire.org -p 2220

There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost 
on the port you specify as a commandline argument. It then reads a line of text from the connection and 
compares it to the password in the previous level (bandit20). If the password is correct, 
it will transmit the password for the next level (bandit21).

NOTE: Try connecting to your own network daemon to see if it works as you think

Commands you may need to solve this level
ssh, nc, cat, bash, screen, tmux, Unix ‘job control’ (bg, fg, jobs, &, CTRL-Z, …)

comando nc ou netcat para criar um server em localhost:

To create a server on localhost, the -l flag (which means listening) is needed. 
To specify a port, the -p flag is needed. To create a “onetime server”, a server that 
sends one message and then disconnects, we can use the pipe (| - level 6) 
and echo to input the message.

If a command needs to be run, but you don’t need to interact with it for a while 
and want to keep using the same terminal with other commands while the command is 
executing, you can use &. The ampersand will send the command in the background. 
This is a part of the Linux process management. Specifically, if you want to learn 
more about this, also look into the jobs command, it shows processes/commands/jobs 
running in the background and foreground.

echo -n 'VxCazJaVykI6W36BkBU0mJTCM8rR95XT' | nc -l -p 1234 &

./suconnect 1234

Read: VxCazJaVykI6W36BkBU0mJTCM8rR95XT
Password matches, sending next password
NvEJF7oVjkddltPSrdKEFOllh9V1IBcq


level 21 

A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

Commands you may need to solve this level
cron, crontab, crontab(5) (use “man 5 crontab” to access this)


ssh bandit21@bandit.labs.overthewire.org -p 2220

cd /etc/cron.d 

ls -la

cat cronjob_bandit22

@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null

cat /usr/bin/cronjob_bandit22.sh

#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv

cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
 
WdDozAdTM2z9DiFEQ2mGlwngMfj4EZff

level 22


ssh bandit22@bandit.labs.overthewire.org -p 2220


A program is running automatically at regular intervals from cron, the time-based job scheduler. 
Look in /etc/cron.d/ for the configuration and see what command is being executed.

NOTE: Looking at shell scripts written by other people is a very useful skill. 
The script for this level is intentionally made easy to read. If you are having problems 
understanding what it does, try executing it to see the debug information it prints.

cd /etc/cron.d

ls -la 

cat cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null

#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)
echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"
cat /etc/bandit_pass/$myname > /tmp/$mytarget

$ whoami
bandit22 

quero ir para o level 23 - logo bandit23 eh o usuario q preciso 

$ echo 'I am user bandit23' | md5sum | cut -d ' ' -f 1

8ca319486bfbbc3663ea0fbe81326349

$ cat /tmp/8ca319486bfbbc3663ea0fbe81326349

QYw0Y2aiA672PsMmh9puTQuhoz8SyR2G

level 23 

ssh bandit23@bandit.labs.overthewire.org -p 2220

A program is running automatically at regular intervals from cron, 
the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

NOTE: This level requires you to create your own first shell-script. 
This is a very big step and you should be proud of yourself when you beat this level!

NOTE 2: Keep in mind that your shell script is removed once executed, 
so you may want to keep a copy around…

Commands you may need to solve this level
cron, crontab, crontab(5) (use “man 5 crontab” to access this)

cd /etc/cron.d 

ls -la

$ cat /usr/bin/cronjob_bandit24.sh

#!/bin/bash
myname=$(whoami)
cd /var/spool/$myname/foo
echo "Executing and deleting all scripts in /var/spool/$myname/foo:"
for i in * .*;
do
    if [ "$i" != "." -a "$i" != ".." ];
    then
        echo "Handling $i"
        owner="$(stat --format "%U" ./$i)"
        if [ "${owner}" = "bandit23" ]; then
            timeout -s 9 60 ./$i
        fi
        rm -f ./$i
    fi
done

- o codigo acima executa os arquivos cujo owner eh bandit23 e estao na pasta /var/spool/$myname/foo e depois remove os arquivos 
mas nao pega o password localizado sempre em 
/etc/bandit_pass/$myname onde myname=bandit24

- entao vamos criar um script novo que pegue o password e coloque dentro de um arquivo password 
- para isso criamos um script e colocamos dentro de /var/spool/$myname/foo

//passo 1
$ mktemp -d 

$ entra na pasta do passo 1
//cd /tmp/algumacoisa [lembrando q esse nome eh gerado pelo comando 'mktemp -d']

$nano bandit24_pass.sh

#!/bin/bash 
cat /etc/bandit_pass/bandit24 > /tmp/algumacoisa/password 


$ chmod +rx bandit24_pass.sh
$ chmod 777 /tmp/algumacoisa
$ chmod +rwx password
$ ls -la
$ cp bandit24_pass.sh /var/spool/bandit24/foo/bandit24_pass.sh

aguardar 1 minuto

# TODO falta fazer o procedimento e tentar novamente

cat password

VAfGXJ1PBSsPSnvsjI8p759leLZ9GGar

level 24

ssh bandit24@bandit.labs.overthewire.org -p 2220

A daemon is listening on port 30002 and will give you the password for bandit25 if given the password for bandit24 and a secret numeric 4-digit pincode. 
There is no way to retrieve the pincode except by going through all of the 10000 combinations, called brute-forcing.
You do not need to create new connections each time

mktemp -d 

for i in {0000..9999}; do echo "VAfGXJ1PBSsPSnvsjI8p759leLZ9GGar $i";  done >> poss.txt

cat poss.txt | nc localhost 30002
 
Correct!
The password of user bandit25 is p7TaowMYrmu23Ol8hiZh9UvD0O9hpx8d 
 
level 25

Logging in to bandit26 from bandit25 should be fairly easy… 
The shell for user bandit26 is not /bin/bash, but something else. 
Find out what it is, how it works and how to break out of it.

$ ssh bandit25@bandit.labs.overthewire.org -p 2220
p7TaowMYrmu23Ol8hiZh9UvD0O9hpx8d 

Each user has a user default shell. This is especially important when using ssh, because this is the shell that will be displayed. 
The information, what shell is the default for a user, can be found at the end of the line for the user in the ‘/etc/passwd’ file.

Command 'more' is a shell command that allows the display of files in an interactive mode. 
Specifically, this interactive mode only works when the content of the file is too large to fully 
be displayed in the terminal window. One command that is allowed in the interactive mode is v. 
This command will open the file in the editor ‘vim’.

Vim is a text editor. It enables you to run shell commands as well. 
It is possible to use vim to break out of a restricted environment and spawn a shell. 
To spawn the user’s default shell, the command :shell is used. To change the shell to ‘/bin/bash’ the command is :set shell=/bin/sh.

cat /etc/passwd | grep bandit26

cat /usr/bin/showtext

- como nao tinhamos a senha foi necessario fazer o login em bandit26 com o sshkey dentro do bandit25 

chmod 700 bandit26.sshkey -- esse comando nao foi necessario, na verdade nao consegui executar pois dava problema de permissao 
                          -- se nao conseguisse fazer o login com ssh , teria que criar uma pasta temporaria, copiar pra la, alterar a permissao e logar novamente 

ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220

Não vai dar certo pq o texto que é mostrado no /usr/bin/showtext é muito pequeno para o comando more 
então devemos dimiuir o terminal a ponto que o more seja executado
dentro do more teclamos v - para entrar no modo vim 

entao trocamos o shell 
:set shell=/bin/bash

e executamos de dentro do vim o shell 
:shell

agora temos uma seção logada no bandit26 entao pegamos o password
$ cat /etc/bandit_pass/bandit26 
c7GvcKlw9mC7aUQaPx7nwFstuAIBw1o1

level 26


Good job getting a shell! Now hurry and grab the password for bandit27!

1. precisamos usar a técnica do level 26 e entrar num shell via vim

ssh bandit26@bandit.labs.overthewire.org -p 2220
c7GvcKlw9mC7aUQaPx7nwFstuAIBw1o1

vai dar aquele problema do texto pequeno para o comando more e o exit 0 logo em sequida

a. entao diminuimos o terminal
b. tentamos o logon novamente 
c. teclamos v para o modo vim 
d. corrigimos o shell 
e. e entramos no shell de dentro do vim 


2. usa vez la dentro executamos o executavel de setuid para executar um comando com outro usuario
./bandit27-do cat /etc/bandit_pass/bandit27
YnQpBuifNMas1hcUFk70ZmqkhUU2EuaS

level 27

There is a git repository at ssh://bandit27-git@localhost/home/bandit27-git/repo. The password for the user bandit27-git is the same as for the user bandit27.

Clone the repository and find the password for the next level.


ssh bandit27@bandit.labs.overthewire.org -p 2220

mktemp -d

git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo

cat repo/README

The password to the next level is: AVanL161y9rsbcJIsFHuw35rjaOM19nR

level 28

There is a git repository at ssh://bandit28-git@localhost/home/bandit28-git/repo. The password for the user bandit28-git is the same as for the user bandit28.

Clone the repository and find the password for the next level.

ssh bandit28@bandit.labs.overthewire.org -p 2220
AVanL161y9rsbcJIsFHuw35rjaOM19nR

 git clone ssh://bandit28-git@localhost:2220/home/bandit28-git/repo

cd repo 

git log 

git show 2c1f82f75ab09c891 

password: tQKvmcwNYcFS6vmPHIUSI3ShmsrQZK8S

level 29 

There is a git repository at ssh://bandit29-git@localhost/home/bandit29-git/repo. The password for the user bandit29-git is the same as for the user bandit29.

Clone the repository and find the password for the next level.

ssh bandit29@bandit.labs.overthewire.org -p 2220
tQKvmcwNYcFS6vmPHIUSI3ShmsrQZK8S

mktemp -d 

git clone ssh://bandit29-git@localhost:2220/home/bandit29-git/repo

cd repo

cat README 
# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: <no passwords in production!>

Será q há mais branchs?

git branch -a  
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
  
como ele diz que em produção não ha passwords, vamos tentar ver em desenvolvimento:

git checkout dev 

cat README 

ou

git log 

git show be91af8ed9847de549 

 username: bandit30
-- password: <no passwords in production!>
+- password: xbhV3HpNGlTIdnjUrdAlPzc2L6y9EOnS

level 30 

There is a git repository at ssh://bandit30-git@localhost/home/bandit30-git/repo. The password for the user bandit30-git is the same as for the user bandit30.

Clone the repository and find the password for the next level.

$ ssh bandit30@bandit.labs.overthewire.org -p 2220

$ xbhV3HpNGlTIdnjUrdAlPzc2L6y9EOnS

$ mktemp -d 

$ git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo

$ cd repo 

$ cat README

$ git tag 

$ git show secret
OoffzGDlzhAlerFJ2cAiz1D41JW1Mhmt

level 31 


$ ssh bandit31@bandit.labs.overthewire.org -p 2220

$ mktemp -d

$ git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo

$ cd repo 

$ cat README

$ touch key.txt

$ nano key.txt
May I come in?

$ git add key.txt -f

$ git commit -a 'bandit31' --pode ser qualquer coisa no comentario

$ git push

Well done! Here is the password for the next level:
remote: rmCBvG56y58BXzv98yZGdO7ATVL5dW8y

level 32 

ssh bandit32@bandit.labs.overthewire.org -p 2220

rmCBvG56y58BXzv98yZGdO7ATVL5dW8y

A little bit of Theory
Linux has Variables called local variables (valid in current shell), shell variables (set up by shell) 
and environment variables (valid systemwide). These variables have their names in uppercase only. 
They are defined by writing VAR_NAME=var_value in the command line. To see the content of a variable, you can write echo $VAR_NAME.

To print all environment variables, you can use printenv.

Some common that are good to know are:

TERM -  current terminal emulation
HOME - the path to home directory of currently logged in user
LANG - current locales settings
PATH - directory list to be searched when executing commands
PWD - pathname of the current working directory
SHELL/0 - the path of the current user’s shell
USER - currently logged-in user

$ $0

$ ls -a

$ whoami

$ cat etc/bandit\_pass/bandit33

odHo63fHiFqcWWJG9rLiLDtPm45KzUKy

level 33

ssh bandit32@bandit.labs.overthewire.org -p 2220

odHo63fHiFqcWWJG9rLiLDtPm45KzUKy

cat README

Congratulations on solving the last level of this game!

At this moment, there are no more levels to play in this game. However, we are constantly working
on new levels and will most likely expand this game with more levels soon.
Keep an eye out for an announcement on our usual communication channels!
In the meantime, you could play some of our other wargames.

If you have an idea for an awesome new level, please let us know!