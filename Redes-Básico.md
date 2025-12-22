### TCPDUMP

Capturar todo tráfego DNS:

```bash
sudo tcpdump -nvv port 53
```

Capturar TODO tráfego da interface eth0:

```bash
sudo tcpdump -i eth0
```

Salvar captura para arquivo .pcap:

```bash
sudo tcpdump -i eth0 -w captura.pcap
```

Listar interfaces:

```bash
tcpdump -D
```

Para capturar o tráfego de ou para um host específico, use a hostpalavra-chave seguida do nome do host ou do endereço IP:

```bash
tcpdump host 192.168.1.100
```

Para capturar o tráfego em uma porta específica, use a portpalavra-chave seguida do número da porta:

```
tcpdump port 80
```

Você pode combinar filtros usando os operadores and`& or`, `&` e `&` not. 
Por exemplo, para capturar todo o tráfego de entrada ou saída do host 192.168.1.100na porta 80, use:

```
tcpdump host 192.168.1.100 and port 80
```

Para capturar o tráfego da 192.168.1.100porta 80 ou 443, utilize:

```bash
tcpdump src host 192.168.1.100 and \( port 80 or port 443 \)
```

Para filtrar por protocolo, use as palavras-chave `protocol` ip, ` protocol-name` 
tcp, udp`protocol-name` ou outras palavras-chave de protocolo. 
Por exemplo, para capturar apenas o tráfego TCP:

```bash
tcpdump tcp
```

para capturar apenas o trafego UDP

```bash
tcpdump udp
```

Para filtrar por host ou porta de origem ou destino, use as palavras-chave src`or` dst:

Isso capturará todo o tráfego do host 192.168.1.100.

```
tcpdump src host 192.168.1.100
```

Para capturar o tráfego dentro de uma rede específica, use a netpalavra-chave:

```
tcpdump net 192.168.1.0/24
```

Para salvar o tráfego capturado em um arquivo, use a -wflag seguida do nome do arquivo:

```
tcpdump -w capture.pcap -i eth0
```

Isso salvará todo o tráfego capturado na eth0interface no arquivo capture.pcap.

Para ler o tráfego capturado de um arquivo, use a -rflag seguida do nome do arquivo:

```
tcpdump -r capture.pcap
```

Verbosidade
Você pode controlar o nível de detalhamento da tcpdumpsaída usando as opções -v, -vv, ou -vvv.

-vSaída detalhada.
-vvSaída mais detalhada.
-vvvSaída mais detalhada.

```
tcpdump -vv -i eth0
```

Capturar tráfego para o host 192.168.1.100 na porta 80:

```
tcpdump dst host 192.168.1.100 and dst port 80
```

Capturar tráfego do host 192.168.1.100 na porta 443:

```
tcpdump src host 192.168.1.100 and src port 443
```

Capturar tráfego de ou para o host 192.168.1.100 na porta 80 ou 443:

```
tcpdump host 192.168.1.100 and \( port 80 or port 443 \)
```

Capturar todo o tráfego, exceto ICMP:

```
tcpdump not icmp
```
Capturar todo o tráfego, exceto o da porta 80:

```
tcpdump not port 80
```

Capturar tráfego com um sinalizador TCP específico (SYN):

```
tcpdump 'tcp[tcpflags] & tcp-syn != 0'
```

Capturar tráfego com um sinalizador TCP específico (ACK):

```
tcpdump 'tcp[tcpflags] & tcp-ack != 0'
```

Capturar tráfego com um sinalizador TCP específico (RST):

```
tcpdump 'tcp[tcpflags] & tcp-rst != 0'
```

Capturar tráfego com um sinalizador TCP específico (FIN):

```
tcpdump 'tcp[tcpflags] & tcp-fin != 0'
```

Capturar tráfego com um sinalizador TCP específico (URG):

```
tcpdump 'tcp[tcpflags] & tcp-urg != 0'
```

Capturar tráfego com um sinalizador TCP específico (PSH):

```
tcpdump 'tcp[tcpflags] & tcp-push != 0'
```

Capturar tráfego com um sinalizador TCP específico (ALL):

```
tcpdump 'tcp[tcpflags] = 0x01'
```

Capturar tráfego com um sinalizador TCP específico (NENHUM):

```
tcpdump 'tcp[tcpflags] = 0x00'
```

Capturar tráfego com um sinalizador TCP específico (SYN/ACK):

```
tcpdump 'tcp[tcpflags] = 0x12'
```

Capturar tráfego com um sinalizador TCP específico (SYN/RST):

```
tcpdump 'tcp[tcpflags] = 0x14'
```

Capturar tráfego com um sinalizador TCP específico (SYN/FIN):

```
tcpdump 'tcp[tcpflags] = 0x11'
```

Capturar tráfego com um sinalizador TCP específico (PSH/ACK):

```
tcpdump 'tcp[tcpflags] = 0x18'
```

Capturar tráfego com um deslocamento de fragmento IP específico:

```
tcpdump 'ip[6:2] & 0x1fff != 0'
```

Capturar tráfego com um TTL IP específico:

```
tcpdump 'ip[8] = 128'
```

Capturar tráfego com um DSCP IP específico:

```
tcpdump 'ip[1] & 0xfc >> 2 = 46'
```

Capturar tráfego com um ECN de IP específico:

```
tcpdump 'ip[1] & 0x03 = 3'
```

Capturar tráfego com um número de sequência TCP específico:

```
tcpdump 'tcp[4:4] = 12345678'
```

Capturar tráfego com um número de confirmação TCP específico:

```
tcpdump 'tcp[8:4] = 87654321'
```

Capturar tráfego com um intervalo de portas TCP de origem específico:

```
tcpdump 'tcp[0:2] > 1023 and tcp[0:2] < 65536'
```

Capturar tráfego com um intervalo de portas TCP de destino específico:

```
tcpdump 'tcp[2:2] > 1023 and tcp[2:2] < 65536'
```

To limit the number of packets captured and stop tcpdump, use the -c (for count) option:
```
tcpdump -i any -c 5
```

By default, tcpdump resolves IP addresses and ports into names, as shown in the previous example. 
When troubleshooting network issues, it is often easier to use the IP addresses and port numbers; 
disable name resolution by using the option -n and port resolution with -nn:

```
tcpdump -i any -c5 -nn
```

Entendendo a saída do comando tcpdump

```
08:41:13.729687 IP 192.168.64.28.22 > 
192.168.64.1.41916: Flags [P.], seq 196:568, 
ack 1, win 309, options [nop,nop,TS val
 117964079 ecr 816509256], length 372
```

O tcpdump é capaz de capturar e decodificar diversos protocolos, como TCP, UDP, ICMP e muitos outros. 
Embora não possamos abordar todos aqui, para ajudar você a começar, vamos explorar o pacote TCP. 
Você pode encontrar mais detalhes sobre os diferentes formatos de protocolo nas  páginas do manual do tcpdump . 
Um pacote TCP típico capturado pelo tcpdump se parece com isto:

Os campos podem variar dependendo do tipo de pacote enviado, mas este é o formato geral.

O primeiro campo,  08:41:13.729687, representa o carimbo de data/hora do pacote recebido, de acordo com o relógio local.

Em seguida,  IPrepresenta o protocolo da camada de rede — neste caso,  IPv4. Para  IPv6pacotes, o valor é  IP6.

O próximo campo,  192.168.64.28.22, é o endereço IP de origem e a porta. 
Em seguida, vem o endereço IP de destino e a porta, representados por  192.168.64.1.41916.

Após a origem e o destino, você encontrará os sinalizadores TCP  Flags [P.]. Os valores típicos para este campo incluem:

Valor | Tipo de bandeira | Descrição

S     | SINÔNIMO         | Início da conexão
F     | FIM              | Conexão concluída
P     | EMPURRAR         | Envio de dados
R     | RST              | Conexão redefinida
.     | ACK              | Reconhecimento 
 
Este campo também pode ser uma combinação desses valores, como  [S.] no caso de um  SYN-ACK pacote.

Em seguida, temos o número de sequência dos dados contidos no pacote. 
Para o primeiro pacote capturado, este é um número absoluto. 
Os pacotes subsequentes usam um número relativo para facilitar o acompanhamento. 
Neste exemplo, a sequência é  seq 196:568, o que significa que este pacote contém os bytes 196 a 568 deste fluxo.

Em seguida, vem o  acknúmero:  ack 1. Neste caso, é 1 porque este é o lado que envia os dados. 
Para o lado que recebe os dados, este campo representa o próximo byte (dados) esperado neste fluxo. 
Por exemplo, o número de ACK para o próximo pacote neste fluxo seria 568.

O próximo campo é o tamanho da janela  win 309, que representa o número de bytes 
disponíveis no buffer de recebimento, seguido por opções TCP como o tamanho máximo 
do segmento (MSS) ou a escala da janela. Para obter detalhes sobre as opções do x
protocolo TCP, consulte  Parâmetros do Protocolo de Controle de Transmissão (TCP) .

Por fim, temos o comprimento do pacote,  length 372, que representa o comprimento 
(em bytes) dos dados da carga útil. O comprimento é a diferença entre o último e 
o primeiro byte no número de sequência.

Como mencionado acima, o tcpdump pode capturar muitos pacotes, alguns 
dos quais nem sequer estão relacionados ao problema que você está solucionando. 
Por exemplo, se você estiver solucionando um problema de conectividade com um 
servidor web, não estará interessado no tráfego SSH; portanto, remover os 
pacotes SSH da saída facilita o trabalho no problema real.

Um dos recursos mais poderosos do tcpdump é sua capacidade de filtrar os 
pacotes capturados usando uma variedade de parâmetros, como endereços IP de 
origem e destino, portas, protocolos, etc. Vamos analisar alguns dos mais comuns.

Protocol

To filter packets based on protocol, specifying the protocol in the command line. 
For example, capture ICMP packets only by using this command:

```
$ sudo tcpdump -i any -c5 icmp

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
```

In a different terminal, try to ping another machine:

```
$ ping opensource.com

PING opensource.com (54.204.39.132) 56(84) bytes of data.
64 bytes from ec2-54-204-39-132.compute-1.amazonaws.com (54.204.39.132): icmp_seq=1 ttl=47 time=39.6 ms
```

Back in the tcpdump capture, notice that tcpdump captures and displays only the ICMP-related packets. 
In this case, tcpdump is not displaying name resolution packets that were generated when resolving the name opensource.com:

```
09:34:20.136766 IP rhel75 > ec2-54-204-39-132.compute-1.amazonaws.com: ICMP echo request, id 20361, seq 1, length 64
09:34:20.176402 IP ec2-54-204-39-132.compute-1.amazonaws.com > rhel75: ICMP echo reply, id 20361, seq 1, length 64
09:34:21.140230 IP rhel75 > ec2-54-204-39-132.compute-1.amazonaws.com: ICMP echo request, id 20361, seq 2, length 64
09:34:21.180020 IP ec2-54-204-39-132.compute-1.amazonaws.com > rhel75: ICMP echo reply, id 20361, seq 2, length 64
09:34:22.141777 IP rhel75 > ec2-54-204-39-132.compute-1.amazonaws.com: ICMP echo request, id 20361, seq 3, length 64
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

Host

Limit capture to only packets related to a specific host by using the hostfilter:

```
$ sudo tcpdump -i any -c5 -nn host 54.204.39.132

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
09:54:20.042023 IP 192.168.122.98.39326 > 54.204.39.132.80: Flags [S], seq 1375157070, win 29200, options [mss 1460,sackOK,TS val 122350391 ecr 0,nop,wscale 7], length 0
09:54:20.088127 IP 54.204.39.132.80 > 192.168.122.98.39326: Flags [S.], seq 1935542841, ack 1375157071, win 28960, options [mss 1460,sackOK,TS val 522713542 ecr 122350391,nop,wscale 9], length 0
09:54:20.088204 IP 192.168.122.98.39326 > 54.204.39.132.80: Flags [.], ack 1, win 229, options [nop,nop,TS val 122350437 ecr 522713542], length 0
09:54:20.088734 IP 192.168.122.98.39326 > 54.204.39.132.80: Flags [P.], seq 1:113, ack 1, win 229, options [nop,nop,TS val 122350438 ecr 522713542], length 112: HTTP: GET / HTTP/1.1
09:54:20.129733 IP 54.204.39.132.80 > 192.168.122.98.39326: Flags [.], ack 113, win 57, options [nop,nop,TS val 522713552 ecr 122350438], length 0
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

In this example, tcpdump captures and displays only packets to and from host 54.204.39.132.

Port

To filter packets based on the desired service or port, use the portfilter. 
For example, capture packets related to a web (HTTP) service by using this command:

```
$ sudo tcpdump -i any -c5 -nn port 80

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
09:58:28.790548 IP 192.168.122.98.39330 > 54.204.39.132.80: Flags [S], seq 1745665159, win 29200, options [mss 1460,sackOK,TS val 122599140 ecr 0,nop,wscale 7], length 0
09:58:28.834026 IP 54.204.39.132.80 > 192.168.122.98.39330: Flags [S.], seq 4063583040, ack 1745665160, win 28960, options [mss 1460,sackOK,TS val 522775728 ecr 122599140,nop,wscale 9], length 0
09:58:28.834093 IP 192.168.122.98.39330 > 54.204.39.132.80: Flags [.], ack 1, win 229, options [nop,nop,TS val 122599183 ecr 522775728], length 0
09:58:28.834588 IP 192.168.122.98.39330 > 54.204.39.132.80: Flags [P.], seq 1:113, ack 1, win 229, options [nop,nop,TS val 122599184 ecr 522775728], length 112: HTTP: GET / HTTP/1.1
09:58:28.878445 IP 54.204.39.132.80 > 192.168.122.98.39330: Flags [.], ack 113, win 57, options [nop,nop,TS val 522775739 ecr 122599184], length 0
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```
Source IP/hostname

You can also filter packets based on the source or destination IP Address or hostname. 
For example, to capture packets from host 192.168.122.98:

```
$ sudo tcpdump -i any -c5 -nn src 192.168.122.98

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
10:02:15.220824 IP 192.168.122.98.39436 > 192.168.122.1.53: 59332+ A? opensource.com. (32)
10:02:15.220862 IP 192.168.122.98.39436 > 192.168.122.1.53: 20749+ AAAA? opensource.com. (32)
10:02:15.364062 IP 192.168.122.98.39334 > 54.204.39.132.80: Flags [S], seq 1108640533, win 29200, options [mss 1460,sackOK,TS val 122825713 ecr 0,nop,wscale 7], length 0
10:02:15.409229 IP 192.168.122.98.39334 > 54.204.39.132.80: Flags [.], ack 669337581, win 229, options [nop,nop,TS val 122825758 ecr 522832372], length 0
10:02:15.409667 IP 192.168.122.98.39334 > 54.204.39.132.80: Flags [P.], seq 0:112, ack 1, win 229, options [nop,nop,TS val 122825759 ecr 522832372], length 112: HTTP: GET / HTTP/1.1
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

Notice that tcpdumps captured packets with source IP address 192.168.122.98 
for multiple services such as name resolution (port 53) and HTTP (port 80). 
The response packets are not displayed because their source IP is different.

Conversely, you can use the dstfilter to filter by destination IP/hostname:

```
$ sudo tcpdump -i any -c5 -nn dst 192.168.122.98

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
10:05:03.572931 IP 192.168.122.1.53 > 192.168.122.98.47049: 2248 1/0/0 A 54.204.39.132 (48)
10:05:03.572944 IP 192.168.122.1.53 > 192.168.122.98.47049: 33770 0/0/0 (32)
10:05:03.621833 IP 54.204.39.132.80 > 192.168.122.98.39338: Flags [S.], seq 3474204576, ack 3256851264, win 28960, options [mss 1460,sackOK,TS val 522874425 ecr 122993922,nop,wscale 9], length 0
10:05:03.667767 IP 54.204.39.132.80 > 192.168.122.98.39338: Flags [.], ack 113, win 57, options [nop,nop,TS val 522874436 ecr 122993972], length 0
10:05:03.672221 IP 54.204.39.132.80 > 192.168.122.98.39338: Flags [P.], seq 1:643, ack 113, win 57, options [nop,nop,TS val 522874437 ecr 122993972], length 642: HTTP: HTTP/1.1 302 Found
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

Complex expressions

You can also combine filters by using the logical operators andand orto create more complex expressions. 
For example, to filter packets from source IP address 192.168.122.98 and service HTTP only, use this command:

```
$ sudo tcpdump -i any -c5 -nn src 192.168.122.98 and port 80

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
10:08:00.472696 IP 192.168.122.98.39342 > 54.204.39.132.80: Flags [S], seq 2712685325, win 29200, options [mss 1460,sackOK,TS val 123170822 ecr 0,nop,wscale 7], length 0
10:08:00.516118 IP 192.168.122.98.39342 > 54.204.39.132.80: Flags [.], ack 268723504, win 229, options [nop,nop,TS val 123170865 ecr 522918648], length 0
10:08:00.516583 IP 192.168.122.98.39342 > 54.204.39.132.80: Flags [P.], seq 0:112, ack 1, win 229, options [nop,nop,TS val 123170866 ecr 522918648], length 112: HTTP: GET / HTTP/1.1
10:08:00.567044 IP 192.168.122.98.39342 > 54.204.39.132.80: Flags [.], ack 643, win 239, options [nop,nop,TS val 123170916 ecr 522918661], length 0
10:08:00.788153 IP 192.168.122.98.39342 > 54.204.39.132.80: Flags [F.], seq 112, ack 643, win 239, options [nop,nop,TS val 123171137 ecr 522918661], length 0
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

You can create more complex expressions by grouping filter with parentheses. 
In this case, enclose the entire filter expression with quotation marks to prevent the shell 
from confusing them with shell expressions:

```
$ sudo tcpdump -i any -c5 -nn "port 80 and (src 192.168.122.98 or src 54.204.39.132)"

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
10:10:37.602214 IP 192.168.122.98.39346 > 54.204.39.132.80: Flags [S], seq 871108679, win 29200, options [mss 1460,sackOK,TS val 123327951 ecr 0,nop,wscale 7], length 0
10:10:37.650651 IP 54.204.39.132.80 > 192.168.122.98.39346: Flags [S.], seq 854753193, ack 871108680, win 28960, options [mss 1460,sackOK,TS val 522957932 ecr 123327951,nop,wscale 9], length 0
10:10:37.650708 IP 192.168.122.98.39346 > 54.204.39.132.80: Flags [.], ack 1, win 229, options [nop,nop,TS val 123328000 ecr 522957932], length 0
10:10:37.651097 IP 192.168.122.98.39346 > 54.204.39.132.80: Flags [P.], seq 1:113, ack 1, win 229, options [nop,nop,TS val 123328000 ecr 522957932], length 112: HTTP: GET / HTTP/1.1
10:10:37.692900 IP 54.204.39.132.80 > 192.168.122.98.39346: Flags [.], ack 113, win 57, options [nop,nop,TS val 522957942 ecr 123328000], length 0
5 packets captured
5 packets received by filter
0 packets dropped by kernel
```

In this example, we're filtering packets for HTTP service only (port 80) and source 

IP addresses 192.168.122.98 or 54.204.39.132. This is a quick way of examining both sides of the same flow.

Checking packet content

In the previous examples, we're checking only the packets' headers for information such as source, 
destinations, ports, etc. Sometimes this is all we need to troubleshoot network connectivity issues. 

Sometimes, however, we need to inspect the content of the packet to ensure that the message 
we're sending contains what we need or that we received the expected response. To see the 
packet content, tcpdump provides two additional flags: -X to print content in hex, and ASCII or -A to print the content in ASCII.

For example, inspect the HTTP content of a web request like this:

```
$ sudo tcpdump -i any -c10 -nn -A port 80

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
13:02:14.871803 IP 192.168.122.98.39366 > 54.204.39.132.80: Flags [S], seq 2546602048, win 29200, options [mss 1460,sackOK,TS val 133625221 ecr 0,nop,wscale 7], length 0
E..<..@.@.....zb6.'....P...@......r............
............................
13:02:14.910734 IP 54.204.39.132.80 > 192.168.122.98.39366: Flags [S.], seq 1877348646, ack 2546602049, win 28960, options [mss 1460,sackOK,TS val 525532247 ecr 133625221,nop,wscale 9], length 0
E..<..@./..a6.'...zb.P..o..&...A..q a..........
.R.W....... ................
13:02:14.910832 IP 192.168.122.98.39366 > 54.204.39.132.80: Flags [.], ack 1, win 229, options [nop,nop,TS val 133625260 ecr 525532247], length 0
E..4..@.@.....zb6.'....P...Ao..'...........
.....R.W................
13:02:14.911808 IP 192.168.122.98.39366 > 54.204.39.132.80: Flags [P.], seq 1:113, ack 1, win 229, options [nop,nop,TS val 133625261 ecr 525532247], length 112: HTTP: GET / HTTP/1.1
E.....@.@..1..zb6.'....P...Ao..'...........
.....R.WGET / HTTP/1.1
User-Agent: Wget/1.14 (linux-gnu)
Accept: */*
Host: opensource.com
Connection: Keep-Alive
................
13:02:14.951199 IP 54.204.39.132.80 > 192.168.122.98.39366: Flags [.], ack 113, win 57, options [nop,nop,TS val 525532257 ecr 133625261], length 0
E..4.F@./.."6.'...zb.P..o..'.......9.2.....
.R.a....................
13:02:14.955030 IP 54.204.39.132.80 > 192.168.122.98.39366: Flags [P.], seq 1:643, ack 113, win 57, options [nop,nop,TS val 525532258 ecr 133625261], length 642: HTTP: HTTP/1.1 302 Found
E....G@./...6.'...zb.P..o..'.......9.......
.R.b....HTTP/1.1 302 Found
Server: nginx
Date: Sun, 23 Sep 2018 17:02:14 GMT
Content-Type: text/html; charset=iso-8859-1
Content-Length: 207
X-Content-Type-Options: nosniff
Location: https://opensource.com/
Cache-Control: max-age=1209600
Expires: Sun, 07 Oct 2018 17:02:14 GMT
X-Request-ID: v-6baa3acc-bf52-11e8-9195-22000ab8cf2d
X-Varnish: 632951979
Age: 0
Via: 1.1 varnish (Varnish/5.2)
X-Cache: MISS
Connection: keep-alive
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>302 Found</title>
</head><body>
<h1>Found</h1>
<p>The document has moved <a href="https://opensource.com/">here</a>.</p>
</body></html>
................
13:02:14.955083 IP 192.168.122.98.39366 > 54.204.39.132.80: Flags [.], ack 643, win 239, options [nop,nop,TS val 133625304 ecr 525532258], length 0
E..4..@.@.....zb6.'....P....o..............
.....R.b................
13:02:15.195524 IP 192.168.122.98.39366 > 54.204.39.132.80: Flags [F.], seq 113, ack 643, win 239, options [nop,nop,TS val 133625545 ecr 525532258], length 0
E..4..@.@.....zb6.'....P....o..............
.....R.b................
13:02:15.236592 IP 54.204.39.132.80 > 192.168.122.98.39366: Flags [F.], seq 643, ack 114, win 57, options [nop,nop,TS val 525532329 ecr 133625545], length 0
E..4.H@./.. 6.'...zb.P..o..........9.I.....
.R......................
13:02:15.236656 IP 192.168.122.98.39366 > 54.204.39.132.80: Flags [.], ack 644, win 239, options [nop,nop,TS val 133625586 ecr 525532329], length 0
E..4..@.@.....zb6.'....P....o..............
.....R..................
10 packets captured
10 packets received by filter
0 packets dropped by kernel
```

This is helpful for troubleshooting issues with API calls, assuming the calls are using plain HTTP. 

For encrypted connections, this output is less useful.

Saving captures to a file

Another useful feature provided by tcpdump is the ability to save the capture to a file so you can 
analyze the results later. This allows you to capture packets in batch mode overnight, for example, 
and verify the results in the morning. It also helps when there are too many packets to analyze, 
because real-time capture can occur too fast.

To save packets to a file instead of displaying them on screen, use the option -w(for write):

```
$ sudo tcpdump -i any -c10 -nn -w webserver.pcap port 80

[sudo] password for ricardo:
tcpdump: listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes
10 packets captured
10 packets received by filter
0 packets dropped by kernel
```
This command saves the output in a file named webserver.pcap. The .pcap extension stands for 
packet capture and is the convention for this file format.

As shown in this example, nothing gets displayed on-screen, and the capture finishes after 
capturing 10 packets, as per the option -c10. If you want some feedback to ensure packets are being captured, use the option -v.

Tcpdump creates a file in binary format so you cannot simply open it with a text editor. 
To read the contents of the file, execute tcpdump with the -r (for read) option:

```
$ tcpdump -nn -r webserver.pcap
reading from file webserver.pcap, link-type LINUX_SLL (Linux cooked)
13:36:57.679494 IP 192.168.122.98.39378 > 54.204.39.132.80: Flags [S], seq 3709732619, win 29200, options [mss 1460,sackOK,TS val 135708029 ecr 0,nop,wscale 7], length 0
13:36:57.718932 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [S.], seq 1999298316, ack 3709732620, win 28960, options [mss 1460,sackOK,TS val 526052949 ecr 135708029,nop,wscale 9], length 0
13:36:57.719005 IP 192.168.122.98.39378 > 54.204.39.132.80: Flags [.], ack 1, win 229, options [nop,nop,TS val 135708068 ecr 526052949], length 0
13:36:57.719186 IP 192.168.122.98.39378 > 54.204.39.132.80: Flags [P.], seq 1:113, ack 1, win 229, options [nop,nop,TS val 135708068 ecr 526052949], length 112: HTTP: GET / HTTP/1.1
13:36:57.756979 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [.], ack 113, win 57, options [nop,nop,TS val 526052959 ecr 135708068], length 0
13:36:57.760122 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [P.], seq 1:643, ack 113, win 57, options [nop,nop,TS val 526052959 ecr 135708068], length 642: HTTP: HTTP/1.1 302 Found
13:36:57.760182 IP 192.168.122.98.39378 > 54.204.39.132.80: Flags [.], ack 643, win 239, options [nop,nop,TS val 135708109 ecr 526052959], length 0
13:36:57.977602 IP 192.168.122.98.39378 > 54.204.39.132.80: Flags [F.], seq 113, ack 643, win 239, options [nop,nop,TS val 135708327 ecr 526052959], length 0
13:36:58.022089 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [F.], seq 643, ack 114, win 57, options [nop,nop,TS val 526053025 ecr 135708327], length 0
13:36:58.022132 IP 192.168.122.98.39378 > 54.204.39.132.80: Flags [.], ack 644, win 239, options [nop,nop,TS val 135708371 ecr 526053025], length 0
$
```

You're no longer capturing the packets directly from the network interface, so sudois not required to read the file.

You can also use any of the filters we've discussed to filter the content from the file, 
just as you would with real-time data. For example, inspect the packets in the capture file 
from source IP address 54.204.39.132 by executing this command:

```
$ tcpdump -nn -r webserver.pcap src 54.204.39.132

reading from file webserver.pcap, link-type LINUX_SLL (Linux cooked)
13:36:57.718932 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [S.], seq 1999298316, ack 3709732620, win 28960, options [mss 1460,sackOK,TS val 526052949 ecr 135708029,nop,wscale 9], length 0
13:36:57.756979 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [.], ack 113, win 57, options [nop,nop,TS val 526052959 ecr 135708068], length 0
13:36:57.760122 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [P.], seq 1:643, ack 113, win 57, options [nop,nop,TS val 526052959 ecr 135708068], length 642: HTTP: HTTP/1.1 302 Found
13:36:58.022089 IP 54.204.39.132.80 > 192.168.122.98.39378: Flags [F.], seq 643, ack 114, win 57, options [nop,nop,TS val 526053025 ecr 135708327], length 0
```

### TSHARK

Se rodar sem parametros o `tshark` 
captura o trafego da primeira interface de rede disponivel

```bash
tshark
```

Mas desejo vasculhar uma interface de rede para capturar o trafego
então posso usar um dos 2 comandos:

```bash
sudo ip a

#ou

sudo tshark -D
```

Capturar o tráfego de rede especificando uma interface - aqui escolhi a enp0s3:

```bash
tshark -i enp0s3
```

Exportar a saída do sniffer para o formato .pcap:

```bash
tshark -i enp0s3 -w teste.pcap
```

Para efetuar uma análise dos arquivos .pcap via CLI no Tshark:

```bash
tshark -i enp0s3 -r teste.pcap
```

Especificar um tempo em segundos (1s) para o total de captura:

```bash
tshark -i enp0s3 -a diration:1
```

Capturar um certo total de pacotes:

```bash
tshark -c 2 -i enp0s3
```

Listar interfaces:

```bash
tshark -D
```

Capture apenas pacotes de um determinado IP:

```bash
tshark -i enp0s3 -f "host 192.168.1.4"
```

Filtrar o sniffer por determinado pacote de rede (tcp, udp, dns, icmp)

```bash
tshark -i enp0s3 -f "icmp"
```

Capturar pacotes HTTP na porta 80:

```bash
sudo -i enp0s3 tshark -f "tcp port 80"
```

---

Para analisar ataques TCP usando o tshark (ferramenta de linha de comando do Wireshark), 
você pode usar filtros de captura e exibição específicos para identificar padrões anômalos, 
como alta frequência de pacotes SYN, combinações incomuns de flags ou conexões incompletas. 

1. Capturando o Tráfego

Primeiro, você precisa capturar o tráfego da interface de rede relevante. 

### Captura o tráfego TCP na interface eth0 e salva em um arquivo .pcap

```
$ tshark -i eth0 -f "tcp" -w tcp_capture.pcap
```

-i eth0: Especifica a interface de rede (substitua eth0 pelo nome da sua interface, que você pode listar com tshark -D).
-f "tcp": Aplica um filtro de captura para incluir apenas tráfego TCP.
-w tcp_capture.pcap: Salva os pacotes capturados em um arquivo para análise posterior. 

2. Analisando Ataques Comuns

A análise envolve o uso de filtros de exibição (-R no tshark ou na interface gráfica do Wireshark) no arquivo .pcap gerado. 

A. Detecção de SYN Flood

Um ataque de SYN flood ocorre quando um invasor envia um grande número de pacotes SYN, 
mas não responde aos pacotes SYN-ACK, deixando as conexões meio abertas e esgotando os recursos do servidor. 

Filtro para SYN sem ACK correspondente:

```
$ tshark -r tcp_capture.pcap -R "tcp.flags.syn==1 and tcp.flags.ack==0"
```

Análise: Um número excepcionalmente alto desses pacotes de um único IP de origem 
(ou IPs de origem diferentes, se for um ataque distribuído) para uma porta de destino específica é um forte indicador de ataque. 

B. Detecção de Port Scanning (Varredura de Portas)

Scanners de porta tentam descobrir quais portas estão abertas. 

Filtro para SYN Scan (Half-open scan):

Este é semelhante ao filtro SYN Flood, pois a conexão não é totalmente estabelecida. 

```
$ tshark -r tcp_capture.pcap -R "tcp.flags.syn==1 and tcp.flags.ack==0"
```

Análise: Procure por vários pacotes SYN do mesmo endereço IP de origem direcionados a várias 
portas de destino diferentes em um curto período de tempo. 

Filtro para TCP Connect Scan (Full connect scan):

```
$ tshark -r tcp_capture.pcap -R "tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size > 1024"
```

Análise: O window_size > 1024 é um heurística comum para diferenciar scanners Nmap de tráfego 
normal, embora não seja infalível. 

C. Detecção de Scans Anômalos (Xmas, Null Scans)

Esses ataques usam combinações de flags incomuns para tentar passar despercebidos por firewalls 
e sistemas de detecção de intrusão mais antigos. 

Filtro para Xmas Scan (FIN, PSH, URG flags ativadas):

```
$ tshark -r tcp_capture.pcap -R "tcp.flags.fin==1 and tcp.flags.psh==1 and tcp.flags.urg==1"
```

Filtro para Null Scan (Nenhuma flag ativada):

```
$ tshark -r tcp_capture.pcap -R "tcp.flags==0x00"
```

Análise: Em uma rede normal, pacotes com essas combinações de flags são muito raros. 
Uma ocorrência frequente indica atividade maliciosa. 

D. Visualização Estatística

O tshark também pode fornecer estatísticas que ajudam a identificar anomalias sem analisar pacotes individualmente. 

Estatísticas de Conversas TCP (para identificar fontes de alto tráfego):

```
$ tshark -r tcp_capture.pcap -q -z conv,tcp
```

Gráfico de E/S (para visualizar picos de tráfego ao longo do tempo):
Embora os gráficos sejam melhores no Wireshark GUI, o tshark pode exportar dados estatísticos que podem ser analisados

---

Mostrar conexões abertas:

```bash
netstat -tulnp
```

Mostrar portas TCP abertas:

```bash
ss -tln
```

Mostrar conexões estabelecidas:

```bash
ss -t state established
```

mostrar conexões tcp na porta 22:

```bash
ss -t sport = :22
```

mostrar UDP ouvindo portas

```bash
ss -ul
```

mostrar resumo estatistico para UDP e TCP

```bash
ss -s -t -u
```

mostrar conexões estabelecidades

```bash
ss -e
```

mostrar sockets ouvindo:

```bash
ss -l
```



Mostra tráfego por protocolo, conexões ativas etc.


```bash
sudo iptraf-ng
```

Exibe tráfego por conexão, semelhante ao “top”, mas para rede.

Monitorar interface:

```bash
sudo iftop -i eth0
```

Diz qual processo está usando a rede (útil para detectar apps consumindo banda).

Rodar:

```bash
sudo nethogs
```

Ou para interface específica:

```bash
sudo nethogs eth0
```

Mostra erros, pacotes recebidos/enviados, drops, etc. - Estatísticas de interfaces

```bash
ip -s link
```

Mostra em tempo real o tráfego de entrada e saída de uma interface.

```bash
sudo nload
```

Para interface específica:

```bash
sudo nload eth0
```

Monitor de banda com gráficos

```bash
bmon
```

# 📌 **Resumo rápido**

| Comando        | Função                              |
| -------------- | ----------------------------------- |
| **tcpdump**    | Captura pacotes                     |
| **tshark**     | Captura/análise avançada de pacotes |
| **netstat**    | Conexões e portas (antigo)          |
| **ss**         | Conexões e portas (novo)            |
| **iptraf-ng**  | Monitor de tráfego em tex'xmpo real    |
| **iftop**      | Top de conexões consumindo banda    |
| **nethogs**    | Tráfego por processo                |
| **ip -s link** | Estatísticas de interface           |
| **nload**      | Gráfico de upload/download          |
| **bmon**       | Monitoração gráfica de interfaces   |

# 🏆 **Resumo geral: qual usar e quando**

| Situação                        | Ferramenta recomendada  |
| ------------------------------- | ----------------------- |
| Tráfego por processo            | **nethogs**             |
| Conexões e portas abertas       | **ss**                  |
| Capturar pacotes                | **tcpdump**             |
| Análise profunda de pacotes     | **tshark**              |
| Ver consumo por conexão         | **iftop**               |
| Ver upload/download em gráfico  | **nload**               |
| Erros físicos da interface      | **ip -s link**          |
| Monitor geral em tempo real     | **iptraf-ng**, **bmon** |
| Ver tráfego DNS                 | **tcpdump port 53**     |
| Ver tráfego geral por interface | **nload** / **bmon**    |


### GAWK

There are several ways to run awk. If the program is short, it is easiest to run it on the command line:

```
awk PROGRAM inputfile(s)
```

If multiple changes have to be made, possibly regularly and on multiple files, 
it is easier to put the awk commands in a script. This is read like this:

```
awk -f PROGRAM-FILE inputfile(s)
```

exemplos 

```
ls -l | awk '{ print $5 $9 }'
```

formatando campos

```
ls -ldh * | grep -v total | awk '{ print "Size is " $5 " bytes for " $9 }'
```

```
df -h | sort -rnk 5 | head -3 | awk '{ print "Partition " $6 "\t: " $5 " full!" }'
```

Sequence	Meaning
\a	Bell character
\n	Newline character
\t	Tab

Special patterns

In order to precede output with comments, use the BEGIN statement:



```
ls -l | \
awk 'BEGIN { print "Files found:\n" } /\<[a|x].*\.conf$/ { print $9 }'
```

The END statement can be added for inserting text after the entire input is processed:


```
ls -l | \
awk '/\<[a|x].*\.conf$/ { print $9 } END { print \
"Can I do anything else for you, mistress?" }'
```

Gawk scripts

arquivo.awk

```
BEGIN { print "*** WARNING WARNING WARNING ***" }
/\<[8|9][0-9]%/ { print "Partition " $6 "\t: " $5 " full!" }
END { print "*** Give money for new disks URGENTLY! ***" }
```

```
 awk -f diskrep.awk
```
 
The input field separator

```
awk 'BEGIN { FS=":" } { print $1 "\t" $5 }' /etc/passwd
```

You write a command line or a script, which prints out the name of the person in that record:

```
awk 'BEGIN { FS="," } { print $1, $2, $3 }' inputfile
```

The output field separator

```
cat test

record1         data1
record2         data2

awk '{ print $1 $2}' test

awk '{ print $1,  $2}' test
```

The output record separator

```
awk 'BEGIN { OFS=";" ; ORS="\n-->\n" } { print $1,$2}' test
```

The number of records

```
BEGIN { OFS="-" ; ORS="\n--> done\n" }
{ print "Record number " NR ":\t" $1,$2 }
END { print "Number of records processed: " NR }
```

```
awk -f processed.awk test <OUTPUT>
```

```
Record number 1:        record1-data1
--> done
Record number 2:        record2-data2
--> done
Number of records processed: 2
--> done
```

User defined variables

```
cat revenues
20021009        20021013        consultancy     BigComp         2500
20021015        20021020        training        EduComp         2000
20021112        20021123        appdev          SmartComp       10000
20021204        20021215        training        EduComp         5000
```

```
cat total.awk
{ total=total + $5 }
{ print "Send bill for " $5 " dollar to " $4 }
END { print "---------------------------------\nTotal revenue: " total }
```

```
awk -f total.awk test
Send bill for 2500 dollar to BigComp
Send bill for 2000 dollar to EduComp
Send bill for 10000 dollar to SmartComp
Send bill for 5000 dollar to EduComp
---------------------------------
Total revenue: 19500
```


---Exercicios---

For the first exercise, your input is lines in the following form:

```
Username:Firstname:Lastname:Telephone number
```

Make an awk script that will convert such a line to an LDAP record in this format:

```
dn: uid=Username, dc=example, dc=com
cn: Firstname Lastname
sn: Lastname
telephoneNumber: Telephone number
```

Create a file containing a couple of test records and check.

Create a Bash script using awk and standard UNIX commands that will show the 
top three users of disk space in the /home file system (if you don't have the 
directory holding the homes on a separate partition, make the script for the / partition; 
this is present on every UNIX system). First, execute the commands from the command line. 
Then put them in a script. The script should create sensible output (sensible as 
in readable by the boss). If everything proves to work, have the script email 
its results to you (use for instance mail -s Disk space usage <you@your_comp> < result).

If the quota daemon is running, use that information; if not, use find.
Create XML-style output from a Tab-separated list in the following form:


Meaning very long line with a lot of description 
meaning another long line
othermeaning    more longline

``` 
testmeaning     looooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooong line, but i mean really looooooooooooooooooooooooooooooooooooooooooooooooooong.
```
 
The output should read:

```
<row>
<entry>Meaning</entry>
<entry>
very long line
</entry>
</row>
<row>
<entry>meaning</entry>
<entry>
long line
</entry>
</row>
<row>
<entryothermeaning</entry>
<entry>
more longline
</entry>
</row>
<row>
<entrytestmeaning</entry>
<entry>
looooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooong line, but i mean really looooooooooooooooooooooooooooooooooooooooooooooooooong.
</entry>
</row>
```

Additionally, if you know anything about XML, write a BEGIN and END script to complete the table. Or do it in HTML.

### CUT

Primeiro a lista/arquivo de exemplo:

```
$ cat nomes.txt

1 Paulo Cesar Silva Junior
2 Lourdezelia Pinheiro de Aquino Silva
3 Francisco Michelin Fernandes
4 Paraguai Castro Lima
5 Fernanda Montenegro Alves
```

Iniciando a brincadeira

```
$ cut -d " " -f 1,3 nomes.txt

1 Cesar
2 Pinheiro
3 Michelin
4 Castro
5 Montenegro

$ cut -d " " -f 1,3 nomes.txt

Paulo Cesar
Lourdezelia Pinheiro
Francisco Michelin
Paraguai Castro
Fernanda Montenegro

$ cut -b 1,3,5 nomes.txt

1Pu
2Lu
3Fa
4Pr
5Fr

$ cut -c 3,4,5 nomes.txt

Pau
Lou
Fra
Par
Fer

$ cut -c 1-6 nomes.txt

1 Paul
2 Lour
3 Fran
4 Para
5 Fern

# cut -d " " -f 2-4 nomes.txt

Paulo Cesar Silva
Lourdezelia Pinheiro de
Francisco Michelin Fernandes
Paraguai Castro Lima
Fernanda Montenegro Alves


$ cut --complement -d " " -f 1 nomes.txt
# essa saida eh o complemento da coluna 1, ou seja: as demais colunas

Paulo Cesar Silva Junior
Lourdezelia Pinheiro de Aquino Silva
Francisco Michelin Fernandes
Paraguai Castro Lima
Fernanda Montenegro Alves

$ cut --complement -c 5-9,15-20 nome

1 Paesar Junior
2 Loelia ro de Aquino Silva
3 Frco Mi Fernandes
4 Pai Casma
5 Fea Mono Alves

$ cut -d " " -f 2,3 --output-delimiter=% nomes.txt

Paulo%Cesar
Lourdezelia%Pinheiro
Francisco%Michelin
Paraguai%Castro
Fernanda%Montenegro

$ cat nomes.txt | cut -d " " -f 2,3 | sort

Fernanda Montenegro
Francisco Michelin
Lourdezelia Pinheiro
Paraguai Castro
Paulo Cesar

```

### COLUMN

pega um arquivo e tenta separar os campos por colunas

```
cat tabela.txt

No|Item|Qtd|Valor
1|Canivete|10|5.99
2|Faca|100|2.99
3|Vestido Branco|40|211.90
4|Vestido Azul|40|303.45
5|Camisa Vermelha|120|100.50
6|Camisa Gola Polo|100|75
7|Sapato Social|50|453.74

column -t -s "|" tabela.txt 

No  Item              Qtd  Valor
1   Canivete          10   5.99
2   Faca              100  2.99
3   Vestido Branco    40   211.90
4   Vestido Azul      40   303.45
5   Camisa Vermelha   120  100.50
6   Camisa Gola Polo  100  75
7   Sapato Social     50   453.74



```

### COLCRT

Remove sublinhados, tachados e sublinhados, que não podem ser exibidos em monitores CRT, 
já que apenas um caractere pode ser produzido em uma determinada posição na tela. 
Também coloca todos os sublinhados em uma nova linha, logo abaixo da linha original.

```
cat exemplo1.txt

veio_a_chu_va_for_te_e_a_derru_bou

colcrt - exemplo1.txt

veio a chu va for te e a derru bou
```

### COLRM


```
echo "abcdefg" | colrm 4 6
abcg

echo "abcdefg" | colrm 4 4
abcefg
```

### NETCAT

O Netcat é uma das ferramentas de rede, segurança e monitoramento de rede mais poderosas. 
É até considerado um canivete suíço das ferramentas de rede. 
Ele funciona como um comando "cat" em uma rede. 
Geralmente é usado pelos seguintes motivos:

* Operação relacionada a sockets TCP, UDP ou de domínio UNIX.
* Varredura portuária
* Escuta do porto
* Redirecionamento de porta
* Conexões remotas abertas
* Ler/escrever dados na rede.
* Depuração de rede
* Teste do daemon de rede
* Proxies TCP simples
* Um comando Socks ou proxy HTTP para ssh

Foi projetado levando em consideração que deveria ser uma ferramenta "de back-end" flexível, 
que pode ser usada diretamente ou controlada por qualquer outro programa.

**opções mais usadas do comando netcat**

Opções	Descrição
-l	O modo de escuta é usado para criar um servidor que fica aguardando conexões de entrada.
-p	Especifica o número da porta de origem.
-v	O modo detalhado fornece uma saída mais precisa.
-z	Verifica se há portas abertas.
-c	Define um tempo limite para as conexões.
-q	Especifica o atraso antes de fechar a conexão.

se quisermos estabelecer uma conexão com o serviço HTTP (web) em execução 
no nome de domínio (example.com) ou endereço IP (ex.: 192.168.0.1) na porta 80, 
usamos o seguinte comando.

`nc exemplo.com 80`

Modo de escuta : o Netcat funciona como um servidor. 
Isso significa que ele aguarda e escuta conexões de entrada de clientes. 
Para funcionar nesse modo, precisamos usar o Netcat no modo Listen 
e fornecer os parâmetros `<host>` (opcional) e `<port>`.

se quisermos escutar o endereço IP (por exemplo, 192.168.0.1) na porta 8080, usamos o seguinte comando.

`nc -l 192.168.0.1 8080`

[Implementação prática da ferramenta de segurança Netcat no Linux](https://www.geeksforgeeks.org/linux-unix/practical-uses-of-ncnetcat-command-in-linux/)

Temos dois sistemas rodando na mesma rede. Para saber seus endereços IP:
- Endereço IP do Sistema 1 (Localhost) (10.143.90.24) 
- Endereço IP do Sistema 2 (gfgubun1) (10.143.90.106) 

1. Conexão cliente-servidor com Netcat (nc) no Linux
Neste caso, o sistema 1 atuará como servidor (escuta) e o sistema 2 atuará como cliente (conecta-se).

a. Sistema 1

Estamos executando o comando `nc` no modo de escuta e fornecendo um número de porta.

`nc -lv 1111`

Você pode substituir o número da porta `1111` pelo número da porta desejada.

Aqui usamos `-l` para transformar nosso sistema 1 em um servidor e `-v` 
para exibir informações detalhadas e verificar se a operação foi bem-sucedida.

b. Sistema 2

Estamos executando o comando `nc` com o endereço IP do Sistema 1 e o número 
da porta na qual o Sistema 1 está escutando.

`nc -v 10.143.90.24 1111`

Usei o parâmetro `-v` para obter o modo detalhado e verificar se a operação foi bem-sucedida ou não. 
Também mencionei o endereço IP do System1.

Se enviarmos uma mensagem de qualquer sistema, veremos essa mensagem em ambos os sistemas.

2. Escaneando portas com netcat (nc) no Linux
a. Configurar o Sistema 2 para escutar na porta 1111.

`nc -lvk 1111`

Usei `-v` para obter um modo detalhado e verificar se a conexão foi bem-sucedida 
ou não, e `-k` para que nossa conexão não seja interrompida em caso de desconexão.

b. Verificando se a porta está aberta a partir do Sistema 1.
Aqui, verificaremos a porta número 1111. Se essa porta estiver aberta, 
veremos que a conexão foi bem-sucedida. (Usamos `-v` para exibir as informações 
detalhadas e verificar se a conexão foi bem-sucedida.)

`nc -zv 10.143.90.106 1111`

Aqui usamos a opção `-z` para procurar portas abertas.

c. Encontrando portas abertas em uma variedade de portas
Se quisermos pesquisar dentro do intervalo de portas que estão abertas,
 podemos escrever um pequeno script como o seguinte.

`vim port_scan.sh`

Você pode substituir o nome do arquivo ' port_scan.sh' pelos seus requisitos. 
Aqui, você deve substituir "10.143.90.106" pelo endereço IP desejado, 
pois estamos recebendo as portas inicial e final como entrada do usuário.

```bash
#!/bin/bash
host="10.143.90.106"
read -p "Digite o número da porta inicial: " porta_inicial
read -p "Digite o número da porta final: " porta_final
for (( porta=porta_inicial; porta<=porta_final; porta++ ))
do
 nc -zv "$host" "$port"
done
```

Tornando nosso script executável.

`chmod +x port_scan.sh`

Executando script.

`./port_scan.sh`

Em seguida, insira a porta de partida e a porta de chegada.

```
Porta starting point  : 1109
Porta ending point    : 1113
```

Se esta porta estiver aberta, veremos que a conexão foi bem-sucedida. 
Aqui podemos ver que a porta `1111` está aberta.

3. Transferir arquivos usando o Netcat (nc) no Linux.

Se tivermos um arquivo chamado "file_1.txt" em nosso sistema 2 e 
quisermos transferir esse arquivo para o sistema 1, usamos o seguinte comando.

a. No sistema 2

`nc -lv 10.143.90.106 1111 < arquivo_1.txt`

b. No sistema 1

`nc -zv 10.143.90.106 1111 > arquivo_1.txt`

Em seguida, usamos o comando `ls` para confirmar que recebemos o arquivo em nosso sistema 1.

`nc -lv 10.143.90.106 1111 < file_1.txt`

`nc -zv 10.143.90.106 1111 > file_1.txt`

4. Servidor de bate-papo usando Netcat (nc) no Linux.

No sistema 2:

`awk '$0="GeekforGekks: "$0' | nc -v 10.143.90.106 1111`

`awk -W interactive '$0="jayesh: "$0' | nc -lv 1111`

a. Para iniciar a escuta em uma porta.

Primeiro, abra duas janelas de terminal.

Terminal 1 para escuta 

`nc -l -p 1234`

Terminal 2 enviando solicitação

`nc 127.0.0.1 1234`

Observação: Aqui, o número da porta é 1234 e, por padrão, o host é o localhost.

Nada será exibido, mas o terminal 1 começará a escutar na porta 1234 no localhost. 
Tudo o que for digitado no terminal 2 será refletido no terminal 1, confirmando 
que a conexão foi estabelecida com sucesso.

b. Para transferir dados.

Abra 2 janelas de terminal.

Terminal 1 para escuta


`nc -l -p 1234 >output.txt`
Terminal 2 para envio de solicitações

`echo "GeeksforGeeks" > input.txt`

`nc 127.0.0.1 1234 < input.txt`

Observação: Aqui, o número da porta é 1234 e, por padrão, o host é localhost. 
Os dados do arquivo input.txt serão enviados do terminal 2 para o arquivo 
output.txt no terminal 1.


c. Para realizar a varredura de portas.

Digite o seguinte comando no terminal.

Analisando uma única porta

`netcat -z -v 127.0.0.1 1234`

Analisando várias portas

`nc -z -v 127.0.0.1 1234 1235`

Analisando uma variedade de portas

`nc -z -v 127.0.0.1 1233-1240`

Observação: Os números das portas são 1234, 1235, 1233 e 1240. 
Você pode alterá-los conforme sua necessidade. 
O sistema exibirá o número da porta com o status (aberta ou não).

d. Para enviar uma solicitação HTTP

`printf "GET /nc.1 HTTPS/1.1\r\nHost: www.geeksforgeeks.org\r\n\r\n" | nc www.geeksforgeeks.org 80`

Observação: Aqui, o site é www.geeksforgeeks.org , você pode escolher qualquer um. Isso enviará uma solicitação HTTP para www.geeksforgeeks.org .

e. Para atrasar o intervalo de envio de linhas.

Abra 2 terminais conforme mostrado abaixo:

Terminal 1 para escuta 

`nc -l -p 1234`

Terminal 2 enviando solicitação

`nc -i 5 127.0.0.1 1234`

Observação: Aqui, o número da porta é 1234 e, por padrão, o host é localhost. 
O tempo decorrido é de 5 segundos. Cada mensagem será enviada após 5 segundos.

### GDB

Using GDB to develop exploits - A basic run through

**by c0ntex | c0ntexb[at]gmail.com**
**www.open-security.org**


This document provides some useful basic commands to use with GDB during debug of applications for vulnerability
development and troubleshooting.

From the GDB man page:
"The  purpose  of  a debugger such as GDB is to allow you to see what is going on â..â..insideâ..â.. another
program while it executes â.. or what another program was doing at the moment it crashed."


Launch GDB against either a binary, a core file or a Process ID

```
$ gdb ./vuln
$ gdb ./vuln ./core
$ gdb -c ./core
$ gdb -silent `pidof vuln`
```

Set arguments for the application to execute with

```
(gdb) set args `perl -e 'print "A" x 50000'`
```

Set environment variables
```
(gdb) set env PATH=`perl -e 'print "A" x 50000'`
```

Set breakpoints
```
(gdb) b main				// Breaks at main()
Breakpoint 1 at 0x8048fd9: file vuln.c, line 627.

(gdb) break strcpy			// Breaks at strcpy()
Breakpoint 2 at 0x42079dd4

(gdb) break vuln.c:vuln_func

(gdb) rbreak ^vuln[_]func$
```

List defined breakpoints

```
(gdb) info b
Num Type           Disp Enb Address    What
1   breakpoint     keep y   0x08048fd9 in main at vuln.c:627
```

Run the binary

```
(gdb) run
Starting program: /vuln/vuln `perl -e 'print "A" x 1000'`
 
Breakpoint 3, main (argc=2, argv=0xbfffee54) at vuln.c:627
627         CONSTRUCTGLOBALS();
(gdb)
```


Follow process forking
```
(gdb) set follow-fork-mode {parent, child, ask}
```

Show register addresses
```
(gdb) i r					
eax            0x49488fa8       1229492136
ecx            0x8074e68        134696552
edx            0x42131300       1108546304
ebx            0x42130a14       1108544020
esp            0xbfffc190       0xbfffc190
ebp            0xbfffc1f8       0xbfffc1f8
esi            0x41414140       1094795584
edi            0x8074e70        134696560
eip            0x420744b0       0x420744b0
```

Show function dissasembly
```
(gdb) disas
Dump of assembler code for function main:
0x08048715 <main+0>:    push   %ebp
0x08048716 <main+1>:    mov    %esp,%ebp
0x08048718 <main+3>:    sub    $0x68,%esp
0x0804871b <main+6>:    and    $0xfffffff0,%esp
```

Show stored values on the stack 
```
(gdb) print $esp
$1 = (void *) 0xbfffc190

(gdb) x/5x $esp-10 				// Hex
0xbfffedf6:     0xee084000      0x9442bfff      0x0a140805      0x53604213
0xbfffee06:     0xee284001

(gdb) x/5s $esp-10				//String
0xbfffedf6:      ""
0xbfffedf7:      "@\b???B\224\005\b\024\n\023B`S\001@(???tU\001B\002"
0xbfffee12:      ""
0xbfffee13:      ""
0xbfffee14:      "T???`???,X\001@\002"

(gdb) x/5d $esp-10				//Decimal
0xbfffedf6:     -301449216      -1807564801     169084933       1398817299
0xbfffee06:     -299352063

(gdb) x/5i $esp-10				//Instructions
0xbfffedf6:     add    %al,0x8(%eax)
0xbfffedf9:     out    %al,(%dx)
0xbfffedfa:     (bad)
0xbfffedfb:     mov    $0x8059442,%edi
0xbfffee00:     adc    $0xa,%al

(gdb) set $esp = 0
(gdb) print $esp
$3 = (void *) 0x0
```

Show where in the source file we are
```
(gdb) list
622         int argc;
623         char *argv[];
624     {
625         int r;
626
627         CONSTRUCTGLOBALS();
628         p = checkid(argc, argv);
629         DESTROYGLOBALS();
630         strcpy(id_d, p);
631      while(1) {
```

Show where execution is
```
(gdb) where
#0  main (argc=2, argv=0xbfff2764) at vuln.c:627
#1  0x42015574 in __libc_start_main () from /lib/tls/libc.so.6
(gdb)
```

Continue executing

```
(gdb) c				//Resume code execution
```

Continuing.
 
```
Breakpoint 2, 0x42079dd4 in strcpy () from /lib/tls/libc.so.6
(gdb) s				//Step into next function
Single stepping until exit from function vuln1,
which has no line number information.
check_vuln () at vuln1.c:259
259         whoUID = (u_id ? sys_UID_secret :
(gdb) s
309        usrIDnum = numIDnum =  0;
(gdb) c				//Continue again
```

Continuing.
 
```
Breakpoint 2, 0x42079dd4 in strcpy () from /lib/tls/libc.so.6
(gdb) c				//Continue again
```

Continuing.
 
```
Program received signal SIGSEGV, Segmentation fault.
0x41414141 in ?? ()
```

Show last frame on the stack
```
(gdb) where 1
#0  0x41414141 in ?? ()
(More stack frames follow...)
```

Show failing frame info
```
(gdb) info frame 0
Stack frame at 0xbfff3588:
 eip = 0x41414141; saved eip 0x80530c2
 called by frame at 0xbfff35c8
 Arglist at 0xbfff3588, args:
 Locals at 0xbfff3588, Previous frame's sp in esp
 Saved registers:
  ebp at 0xbfff3588, eip at 0xbfff358c
```

Show values in some useful registers
```
(gdb) x/x $eip
0x41414141:     Cannot access memory at address 0x41414141
(gdb) x/x $ebp
0xbfff3588:     0xbfff35c8
(gdb) x/x $esp
0xbfff354c:     0x08053309
```

Disassemble strcpy function
```
(gdb) disas strcpy
Dump of assembler code for function strcpy:
0x42079dd0 <strcpy+0>:  push   %ebp
0x42079dd1 <strcpy+1>:  mov    %esp,%ebp
0x42079dd3 <strcpy+3>:  push   %esi
0x42079dd4 <strcpy+4>:  mov    0x8(%ebp),%esi
0x42079dd7 <strcpy+7>:  mov    0xc(%ebp),%edx
0x42079dda <strcpy+10>: mov    %esi,%eax
0x42079ddc <strcpy+12>: sub    %edx,%eax
0x42079dde <strcpy+14>: lea    0xffffffff(%eax),%ecx
0x42079de1 <strcpy+17>: jmp    0x42079df0 <strcpy+32>
0x42079de3 <strcpy+19>: nop
0x42079de4 <strcpy+20>: nop
0x42079dfb <strcpy+43>: mov    %esi,%eax
0x42079dfd <strcpy+45>: pop    %esi
0x42079dfe <strcpy+46>: pop    %ebp
0x42079dff <strcpy+47>: ret
End of assembler dump.
```

Show content pointed to by a pointer
```
0x08054e2c in blah (p=0x41414141 <Address 0x41414141 out of bounds>) at vuln.c:284
284         for (; *p; INCSTR(p))
(gdb) x/x p
0x41414141:     Cannot access memory at address 0x41414141
```

Display executable sections
```
(gdb) main info sec
Exec file:
    `/root/vuln', file type elf32-i386.
    0x080480f4->0x08048107 at 0x000000f4: .interp ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x08048108->0x08048128 at 0x00000108: .note.ABI-tag ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x08048128->0x080482c4 at 0x00000128: .hash ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x080482c4->0x080486c4 at 0x000002c4: .dynsym ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x080486c4->0x080488ce at 0x000006c4: .dynstr ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x080488ce->0x0804894e at 0x000008ce: .gnu.version ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x08048950->0x08048990 at 0x00000950: .gnu.version_r ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x08048990->0x080489b8 at 0x00000990: .rel.dyn ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x080489b8->0x08048b78 at 0x000009b8: .rel.plt ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x08048b78->0x08048b8f at 0x00000b78: .init ALLOC LOAD READONLY CODE HAS_CONTENTS
    0x08048b90->0x08048f20 at 0x00000b90: .plt ALLOC LOAD READONLY CODE HAS_CONTENTS
    0x08048f20->0x080594c0 at 0x00000f20: .text ALLOC LOAD READONLY CODE HAS_CONTENTS
    0x080594c0->0x080594db at 0x000114c0: .fini ALLOC LOAD READONLY CODE HAS_CONTENTS
    0x080594e0->0x0805f2e9 at 0x000114e0: .rodata ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x0805f2ec->0x0805f2f0 at 0x000172ec: .eh_frame ALLOC LOAD READONLY DATA HAS_CONTENTS
    0x08060000->0x0806015c at 0x00018000: .data ALLOC LOAD DATA HAS_CONTENTS
    0x0806015c->0x08060224 at 0x0001815c: .dynamic ALLOC LOAD DATA HAS_CONTENTS
    0x08060224->0x0806022c at 0x00018224: .ctors ALLOC LOAD DATA HAS_CONTENTS
    0x0806022c->0x08060234 at 0x0001822c: .dtors ALLOC LOAD DATA HAS_CONTENTS
    0x08060234->0x08060238 at 0x00018234: .jcr ALLOC LOAD DATA HAS_CONTENTS
    0x08060238->0x08060328 at 0x00018238: .got ALLOC LOAD DATA HAS_CONTENTS
    0x08060340->0x08072e18 at 0x00018340: .bss ALLOC
    0x00000000->0x00000462 at 0x00018340: .comment READONLY HAS_CONTENTS
    0x00000000->0x00000258 at 0x000187a8: .debug_aranges READONLY HAS_CONTENTS
    0x00000000->0x000006bf at 0x00018a00: .debug_pubnames READONLY HAS_CONTENTS
    0x00000000->0x000448b3 at 0x000190bf: .debug_info READONLY HAS_CONTENTS
    0x00000000->0x0000386e at 0x0005d972: .debug_abbrev READONLY HAS_CONTENTS
    0x00000000->0x000049d8 at 0x000611e0: .debug_line READONLY HAS_CONTENTS
    0x00000000->0x00001640 at 0x00065bb8: .debug_frame READONLY HAS_CONTENTS
    0x00000000->0x00004d32 at 0x000671f8: .debug_str READONLY HAS_CONTENTS
    0x00000000->0x000006a8 at 0x0006bf2a: .debug_ranges READONLY HAS_CONTENTS
```

Print data in the .plt section
```
(gdb) x/20x 0x08048b84
0x8048b84 <_init+24>:   0x423c35ff      0x25ff0806      0x08064240      0x00000000
0x8048b94 <mkdir>:      0x424425ff      0x00680806      0xe9000000      0xffffffe0
0x8048ba4 <chown>:      0x424825ff      0x08680806      0xe9000000      0xffffffd0
0x8048bb4 <strchr>:     0x424c25ff      0x10680806      0xe9000000      0xffffffc0
0x8048bc4 <write>:      0x425025ff      0x18680806      0xe9000000      0xffffffb0
```

Print string values in the .bbs section

```
(gdb) x/5s 0x08060340+11000
0x8062e38 <G+10968>:     'A' <repeats 200 times>...
0x8062f00 <G+11168>:     'A' <repeats 200 times>...
0x8062fc8 <G+11368>:     'A' <repeats 200 times>...
0x8063090 <G+11568>:     'A' <repeats 200 times>...
0x8063158 <G+11768>:     'A' <repeats 200 times>...
(gdb) x/5x 0x08072e18
0x8072e18:      0x41414141      0x41414141      0x41414141      0x41414141
0x8072e28:      0x41414141
```

Print the address for library system call

```
(gdb) x/x strcpy
0x42079da0 <strcpy>:    0x56e58955
(gdb) x/x system
0x42041e50 <system>:    0x83e58955
(gdb) x/x printf
0x42052390 <printf>:    0x83e58955
(gdb) x/x exit
0x4202b0f0 <exit>:      0x57e58955
```

Finding shellcode location at +600 from $esp

```
(gdb) x/100x $esp+600
0xbfff38c4:     0x00000000      0x00000000      0x00000000      0x00000000
0xbfff38d4:     0x00000000      0x36690000      0x2f003638      0x746f6f72
0xbfff38e4:     0x7a6e752f      0x352d7069      0x2f31352e      0x697a6e75
0xbfff38f4:     0x41410070      0x41414141      0x41414141      0x41414141
0xbfff3904:     0x41414141      0x41414141      0x41414141      0x41414141
0xbfff3914:     0x41414141      0x41414141      0x41414141      0x41414141
0xbfff3924:     0x41414141      0x41414141      0x41414141      0x41414141
```

Finding opcode values at -10 offset of $esp

```
(gdb) x/20bx $esp-10
0xbfff2fc2:     0x06    0x08    0xc0    0xc5    0x05    0x08    0xec    0xc5
0xbfff2fca:     0x05    0x08    0x09    0x33    0x05    0x08    0x60    0x03
0xbfff2fd2:     0x06    0x08    0x18    0x0c
```

Return address (0xbfffc12f) alignment is off

```
(gdb) x/100x $esp-600
0xbfff38c4:     0x00000000      0x00000000      0x00000000      0x00000000
0xbfff38d4:     0x90900070      0x90909090      0x90909090      0x90909090
0xbfff38e4:     0x90900090      0x90909090      0x90909090      0x90909090
0xbfff38f4:     0x90900090      0x90909090      0x90909090      0x90909090
0xbfff3904:     0x90909090      0x90909090      0x90909090      0x90909090
0xbfff3914:     0x90909090      0x90909090      0x90909090      0x90909090
0xbfff3924:     0x2fbfffc1      0x00000000      0x00000000      0x00000000
```

```
(gdb) info sources

Source files for which symbols have been read in:
a=blah.c

Source files for which symbols will be read in on demand:
```

```
(gdb) info functions
All defined functions:

File blah.c:
int attach_trc(int, pid_t);
void banner(void);
int detach_trc(int, pid_t);
int main(int, char **);
int show_trc(int, struct user_regs_struct);

Non-debugging symbols:
0x080483c0  _init
0x08048488  _start
0x080484ac  call_gmon_start
0x080484d0  __do_global_dtors_aux
0x08048504  frame_dummy
0x080488d0  __libc_csu_init
0x08048924  __libc_csu_fini
0x08048968  __do_global_ctors_aux
0x0804898c  _fini
```

```
(gdb) info file
Symbols from "/tmp/blah".
Local exec file:
        `/tmp/blah', file type elf32-i386.
        Entry point: 0x8048488
        0x08048114 - 0x08048127 is .interp
        0x08048128 - 0x08048148 is .note.ABI-tag
        0x08048148 - 0x08048198 is .hash
        0x08048198 - 0x08048288 is .dynsym
        0x08048288 - 0x08048322 is .dynstr
        0x08048322 - 0x08048340 is .gnu.version
        0x08048340 - 0x08048360 is .gnu.version_r
        0x08048360 - 0x08048370 is .rel.dyn
        0x08048370 - 0x080483c0 is .rel.plt
        0x080483c0 - 0x080483d7 is .init
        0x080483d8 - 0x08048488 is .plt
        0x08048488 - 0x0804898c is .text
        0x0804898c - 0x080489a6 is .fini
        0x080489a8 - 0x08048c36 is .rodata
        0x08048c38 - 0x08048c3c is .eh_frame
        0x08049c3c - 0x08049c44 is .ctors
        0x08049c44 - 0x08049c4c is .dtors
        0x08049c4c - 0x08049c50 is .jcr
        0x08049c50 - 0x08049d18 is .dynamic
        0x08049d18 - 0x08049d1c is .got
        0x08049d1c - 0x08049d50 is .got.plt
        0x08049d50 - 0x08049d5c is .data
        0x08049d5c - 0x08049d64 is .bss


EOF
```
### GDB com plugins

O erro mais comum que vejo é as pessoas perceberem o GDB como uma ferramenta de depuração independente. 
Sugiro que você pense no GDB como uma estrutura de depuração que permite criar suas próprias ferramentas. 
Ou você pode usar ferramentas pré-fabricadas. 
Minha ferramenta preferida baseada em GDB é o Peda. É bem fácil de instalar, basta seguir as 
instruções de instalação do repositório do Peda: https://github.com/longld/peda

```
git clone https://github.com/longld/peda.git ~/peda
echo "source ~/peda/peda.py" >> ~/.gdbinit
```

programa de exemplo

```c
#include <stdio.h>
int main() {
int x = 5;
printf("x = %d\n", x);
x = x + 5;
printf("x = %d", x);
return 0;
}
```

primeiro passo

```
gdb nomeexecutavel
```

rode com `run` ou `r`

E se iniciarmos o programa, ele será executado com sucesso. Isso ocorre porque ainda não 
definimos nenhum ponto de interrupção. Podemos definir um ponto de interrupção usando 
o nome do símbolo, por exemplo,
`break main`, or using address: `break *0x555555555149`. 
You can print a list of all your 
breakpoints with `info breakpoints` and delete them with `delete breakpoint_number`.

Agora, se eu executar o comando `run`, a execução para convenientemente 
no início da função `main`. E para economizar tempo, podemos usar o comando `start`, 
que vem do Peda, em vez de fazer tudo isso. Este comando fará todo o trabalho para nós.

Claro, como em qualquer outro depurador, podemos usar a execução passo a passo 
com os comandos `step` ou `stepi`.

E se você gosta de executar passo a passo com frequência, observe que pressionar 
`Enter` em uma linha vazia fará com que o GDB execute o comando anterior novamente. 
Além disso, você pode usar o comando `next` para executar passo a passo sem precisar 
inserir chamadas de função.

Para percorrer várias instruções de uma só vez, você pode usar o comando `next <número de instruções>`.

Se você deseja continuar a execução até um determinado ponto em um programa (por exemplo, 
para sair de um loop), você pode usar o comando `xuntil <endereço ou função>`.

**Modificando Registros**

Para modificar registros, use a seguinte construção: `set$<nome do registro> = 1234`. 
Por exemplo, se eu quiser pular o incremento de X, posso alterar o valor do registro 
RIP para 0x555555555176 com o comando `set $RIP = 0x555555555176`.

Como você deve ter percebido, é possível tratar os registradores como variáveis ​​no GDB. 
Portanto, posso atribuir o valor de RIP a EAX com o comando `set $rip = $eax`. 
Agora posso executar o comando de contexto para que o Peda reimprima sua bela "janela" de 
contexto, garantindo que RIP aponte para algo sem sentido.

E eu quero iniciar a execução a partir do início da função 'main'. 
Posso simplesmente escrever `set $rip = main`.

Aliás, com o Peda você tem uma maneira mais rápida de pular instruções 
sem executá-las, usando o comando `skipi`.

**Modificando a Memória**

Modificar a memória é semelhante a modificar registradores, no sentido de que qualquer 
endereço de memória pode ser uma variável no GDB. Então, no meu exemplo, quero alterar 
o conteúdo da string de formato "x = %d". Essa string está localizada em 0x555555556004 
no meu binário. Posso usar esse endereço como uma variável e digitar o mesmo comando que 
uso com registradores: `set 0x555555556004 = "AAAA%d"`. Mas, nesse caso, veremos uma 
mensagem de erro. Isso ocorre porque você sempre deve fornecer um tipo de variável 
ao modificar a memória no GDB. Então, deixe-me corrigir meu comando para 
`set {char[7]}0x555555556004 = "AAAA%d"`.

Pressione Enter ou clique para ver a imagem em tamanho real

**Imprimir xprint hexdump hexprint**

Você pode usar o comando x para examinar a memória. Por exemplo, se eu quiser 
imprimir 20 palavras de 8 bytes do ponteiro da pilha, usarei o comando `x/20xg $rsp: 20` — 
o número de palavras, x — formato hexadecimal, g — gigante (palavras de 8 bytes).

Pressione Enter ou clique para ver a imagem em tamanho real

Alterando o segundo x para i, você pode imprimir a memória como instruções.

Pressione Enter ou clique para ver a imagem em tamanho real

A lista completa de modificadores suportados pode ser encontrada na 
documentação:

De https://sourceware.org/gdb/current/onlinedocs/gdb/Memory.html

Você pode usar o comando x (de “examinar”) para examinar a memória em 
vários formatos, independentemente dos tipos de dados do seu programa.

`x/nfu addrx addrx`  Use o comando x para examinar a memória.

n, f e u são parâmetros opcionais que especificam a quantidade de memória a ser 
exibida e como formatá-la; addr é uma expressão que indica o endereço onde você 
deseja começar a exibir a memória. Se você usar os valores padrão para nfu, não 
precisa digitar a barra '/'. Vários comandos definem valores padrão convenientes 
para addr.

n, a contagem de repetições. A contagem de repetições é um inteiro decimal; 
o padrão é 1. Ela especifica a quantidade de memória (contando em unidades u) 
a ser exibida. Se um número negativo for especificado, a memória é examinada 
de trás para frente a partir de addr. f, o formato de exibição. O formato de 
exibição é um dos formatos usados ​​pelo comando print ('x', 'd', 'u', 'o', 't', 'a', 'c', 'f', 's'), 
além de 'i' (para instruções de máquina). O padrão inicial é 'x' (hexadecimal). 
O valor padrão muda a cada vez que você usa `x` ou `print.u`, sendo o tamanho da 
unidade qualquer um dos seguintes: `bBytes`, `hHalfwords` (dois bytes), `wWords` 
(quatro bytes). Este é o valor padrão inicial. `gGiantwords` (oito bytes).

Além disso, o Peda oferece um comando conveniente `hexdump address /count` 
(exibe "count" linhas, cada uma com 16 bytes) que você pode usar para exibir o conteúdo hexadecimal.

Pressione Enter ou clique para ver a imagem em tamanho real.

E se você quiser imprimir novamente tudo o que o Peda mostra 
(instruções, registradores, pilha, etc.), use o comando `context`.

### STRACE

O strace é uma ferramenta que monitora as chamadas de sistema (system calls) e os sinais recebidos pela aplicação. 

A maneira mais comum de executá-la é passando a aplicação a ser monitorada como parâmetro.

```
$ strace nc localhost 1234

execve("/bin/nc", ["nc", "localhost", "2000"], [/* 37 vars */]) = 0
brk(0)                                  = 0x9864000
access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
mmap2(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0xb7835000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
open("/etc/ld.so.cache", O_RDONLY)      = 3
fstat64(3, {st_mode=S_IFREG|0644, st_size=127096, ...}) = 0
mmap2(NULL, 127096, PROT_READ, MAP_PRIVATE, 3, 0) = 0xb7815000
close(3)                                = 0
access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
..........
socket(PF_INET, SOCK_STREAM, IPPROTO_TCP) = 3
fcntl64(3, F_GETFL)                     = 0x2 (flags O_RDWR)
fcntl64(3, F_SETFL, O_RDWR|O_NONBLOCK)  = 0
connect(3, {sa_family=AF_INET, sin_port=htons(2000), sin_addr=inet_addr("127.0.0.1")}, 16) = -1 EINPROGRESS (Operation now in progress)
select(4, NULL, [3], NULL, NULL)        = 1 (out [3])
getsockopt(3, SOL_SOCKET, SO_ERROR, [111], [4]) = 0
fcntl64(3, F_SETFL, O_RDWR)             = 0
close(3)                                = 0
close(-1)                               = -1 EBADF (Bad file descriptor)
exit_group(1)                           = ?
```

Cada linha é uma chamada de sistema com os parâmetros e o código de retorno. 
Foram 262 chamadas ao sistema no total, e por questões de espaço, estou 
exibindo apenas as 10 primeiras e as 10 últimas linhas. Mas estas linhas são 
suficientes para entender o que esta acontecendo ao executar o comando nc.

Você já instalou alguma aplicação mas não sabia onde ela buscava o arquivo de configuração? 
O comando abaixo pode te responder:

```
$ strace app_name 2>&1 | grep "open" | grep "\/etc"
```

com o strace podemos fazer análise de performance através do parâmetro "-c".

```
$ strace -c du /home/sprado
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 70.16    0.273238          12     23144           getdents64
 28.63    0.111506           1    104334           fstatat64
  0.43    0.001680           0     11559           write
  0.29    0.001130           0     23734           close
  0.24    0.000927           0     34716           fcntl64
  0.23    0.000881           0     12148           openat
  0.02    0.000096           0     12166           fstat64
  0.00    0.000000           0         3           read
  0.00    0.000000           0        30        13 open
  0.00    0.000000           0         1           execve
  0.00    0.000000           0         3         3 access
  0.00    0.000000           0        14           brk
  0.00    0.000000           0         2           munmap
  0.00    0.000000           0         4           mprotect
  0.00    0.000000           0        21           mmap2
  0.00    0.000000           0         1           set_thread_area
------ ----------- ----------- --------- --------- ----------------
100.00    0.389458                221880        16 total
```

### LTRACE

O ltrace tem as mesmas características do strace, mas ao invés de monitorar as 
chamadas do sistema, ele monitora as chamadas às funções das bibliotecas carregadas dinamicamente.

Veja como ficaria o nosso exemplo do "nc" com o ltrace:

```
$ ltrace nc localhost 1234
__libc_start_main(0x804a700, 3, 0xbf868d94, 0x804caa0, 0x804ca90 <unfinished ...="">
getopt(3, 0xbf868d94, "46Ddhi:jklnP:p:q:rSs:tT:Uuvw:X:x"...) = -1
getservbyname("1234", "tcp") = NULL
strchr("1234", &#39;-&#39;) = NULL
strtoul(0xbf86a695, 0xbf866b4c, 10, 0xbf868d94, 0x804d0f8) = 1234
calloc(1, 6) = 0x091c0520
getaddrinfo("localhost", "1234", 0xbf866b78, 0xbf866b4c) = 0
socket(2, 1, 6) = 3
fcntl(3, 3, 0, 0xbf866b4c, 0x8e49ae) = 2
fcntl(3, 4, 2050, 0xbf866b4c, 0x8e49ae) = 0
connect(3, 0x91c0cf0, 16, 0xbf866b4c, 0x8e49ae) = -1
__errno_location() = 0xb77eb688
select(4, 0, 0xbf866a98, 0, 0) = 1
getsockopt(3, 1, 4, 0xbf866b44, 0xbf866b40) = 0
fcntl(3, 4, 2, 0xbf866b44, 0xbf866b40) = 0
close(3) = 0
freeaddrinfo(0x091c0cd0) = <void>
close(-1) = -1
exit(1 <unfinished ...="">
+++ exited (status 1) +++
</unfinished></void></unfinished>
```
Veja que, da mesma forma, conseguimos identificar o problema na chamada a connect() na linha 12.

O detalhe aqui é que esta ferramenta monitora apenas a chamada às funções de 
biblioteca linkadas dinamicamente com a aplicação, e por isso você não conseguirá usá-la 
se a aplicação for linkada estaticamente com as bibliotecas do sistema.




### SCANMEM

Exemplos
```
$ scanmem 'pidof nethack'
info: conectando ao pid 13070.
info: arquivo de mapas localizado em /proc/13070/maps aberto.

info: 17 regiões adequadas encontradas.
Por favor, insira o valor atual ou "help" para outros comandos.
0>
```

O 0 no prompt do scanmem indica que atualmente não temos candidatos, 
então eu insiro a quantidade de ouro que tenho atualmente (91 peças) 
e deixo o scanmem encontrar os candidatos em potencial.

```
0> 91
info: procurando 0xbfffa000 - 0xc0000000...........ok
info: procurando 0x401c2000 - 0x401e3000...........ok
info: procurando 0x401c1000 - 0x401c2000...........ok
info: procurando 0x401b6000 - 0x401b8000...........ok
info: procurando 0x401b5000 - 0x401b6000...........ok
info: procurando 0x40189000 - 0x4018a000...........ok
info: procurando 0x40188000 - 0x40189000...........ok
info: procurando 0x40181000 - 0x40183000...........ok
info: pesquisando 0x4017f000 - 0x40181000...........ok
info: pesquisando 0x40070000 - 0x40071000...........ok
info: pesquisando 0x40068000 - 0x40070000...........ok
info: pesquisando 0x40030000 - 0x40031000...........ok
info: pesquisando 0x40029000 - 0x4002a000...........ok
info: pesquisando 0x4001f000 - 0x40020000...........ok
info: pesquisando 0x40016000 - 0x40017000...........ok
info: pesquisando 0x081d4000 - 0x0820a000...........ok
info: pesquisando 0x081b7000 - 0x081d4000...........ok
info: temos atualmente 16 resultados.
```

Listamos onde foi feito o hack

```
16> list
[ 0] 0x081c1f34 { 91} (/usr/share/games/nethack/nethack)
[ 1] 0x081c1780 { 91} (/usr/share/games/nethack/nethack)
[ 2] 0x081be436 { 91} (/usr/share/games/nethack/nethack)
[ 3] 0x081eeffc { 91} (não associado, tipicamente .bss)
[ 4] 0x081ee0c0 { 91} (não associado, tipicamente .bss)
[ 5] 0x081eddb8 { 91} (não associado, tipicamente .bss)
[ 6] 0x081d6d88 { 91} (não associado, tipicamente .bss)
[ 7] 0x4001fcd3 { 91} (/lib/libnss_compat-2.3.5.so)
[ 8] 0x40029fe3 { 91} (/lib/libnss_nis-2.3.5.so)
[ 9] 0x40029f8b { 91} (/lib/libnss_nis-2.3.5.so)
[10] 0x40029efb { 91} (/lib/libnss_nis-2.3.5.so)
[11] 0x40029bff { 91} (/lib/libnss_nis-2.3.5.so)
[12] 0x401d18d3 { 91} (não associado, tipicamente .bss)
[13] 0x401d156f { 91} (não associado, tipicamente .bss)
[14] 0x401d120b { 91} (não associado, tipicamente .bss)
[15] 0xbfffd76c { 91} (não associado, tipicamente .bss)
16>
```

Foram encontradas 16 correspondências potenciais, muitas delas claramente não relacionadas, 
pois fazem parte de bibliotecas não relacionadas (libnss_nis.so). 
Poderíamos fazer com que o scanmem as eliminasse manualmente usando o comando delete, 
porém, basta esperar até que a quantidade de ouro mude e informar ao scanmem o novo valor. 
Encontrei mais ouro e informei ao scanmem o novo valor, 112.

```
16> 112
info: atualmente temos 1 correspondência.

info: correspondência identificada, use "set" para modificar o valor.

info: digite "help" para outros comandos.
```

```
1> list
[ 0] 0x081d6d88 { 112} (não associado, normalmente .bss)
```

Apenas um dos 16 candidatos originais agora tem o valor 112, então este deve ser o local onde 
a quantidade de ouro está armazenada. Vou tentar definir para 10.000 peças.

```
1> definir 10000
info: definindo *0x081d6d88 para 10000...
1>
```

O status resultante do nethack:

```
Dlvl:1 $:10000 HP:15(15) Pw:2(2) AC:7 Exp:1
```