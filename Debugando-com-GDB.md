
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