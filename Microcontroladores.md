# Microcontroladores C

Microcontroladores (MCUs) são pequenos computadores programáveis que podem
interagir com o mundo físico. São usados em todos os tipos de sistemas embarcados, de
foguetes a eletrodomésticos e dão infinitas possibilidades para nossos projetos.
Você deve estar familiarizado com a plataforma Arduíno, que nos poupa de todo o
trabalho sujo da programação em baixo nível e permite prototipar rapidamente. Mas por
que abandonar a simplicidade do Arduíno e se dar ao trabalho de programar o MCU
diretamente?

## Microcontroladores AVR

Neste artigo vamos trabalhar com microcontroladores 8 bits da família AVR (os
mesmos dos arduínos!). Se você já teve experiência com arduíno já sabe das
possibilidades que eles nos dão, mas não custa lembrar. Aqui usaremos o ATTiny85, mas 
tudo é análogo para outros MCUs da mesma família, qualquer dúvida consulte o datasheet.

Arquitetura de MCUs


Os microcontroladores AVR de 8 bits são baseados na arquitetura RISC, mas não
precisamos dar muito a importância a isso, vamos focar nas partes mais importantes,
comuns a todos os microcontroladores.

* CPU: Responsável pelas operações lógicas e matemáticas.

* Memória: Temos dois tipos:

* ROM(Flash): Memória permanente, onde nosso código ficará guardado.

* RAM: Memória temporária, armazena valores necessários a execução do código como variáveis 
e resultados.

* Periféricos: São módulos independentes dentro do MCU que desempenham funções específicas, 
os mais úteis são:

* I/O: Através da portas de entrada e saída podemos interagir com o mundo exterior usando 
sinais elétricos.

* USART, I2C e SPI: São protocolos de comunicação serial, podemos comunicar MCU com um 
computador, sensores e até outro MCU.

* ADC: O famoso "analogRead()" nos arduínos, os sensores normalmente nos dão dados 
analógicos (ou seja, uma grande gama de valores, e não o 0 ou 1 digital com o qual 
trabalhamos no MCU), e usando esse periférico nós podemos manipular os valores digitalmente.

Agora vamos conhecer o nosso microcontrolador! O ATTINY85 tem 8kb de memória
Flash e 512 bytes de RAM, pode parecer pouco, mas o computador que levou o homem à
Lua tinha 4kb de RAM e 32 kb de ROM. Temos 6 entradas/saídas digitais, 4 entradas
analógicas (4 canais ADC) e até 2 saídas PWM. O ATTINY85 é conhecido pelo seu
consumo baixíssimo, podendo ser alimentado por uma bateria de relógio por anos.

## Lógica Digital

Antes de mais nada vamos esclarecer alguns conceitos de lógica digital:
Bit: Representa um valor lógico. Verdadeiro ou falso, High ou Low, 1 ou 0, 
e no mundo físico: 5 Volts ou 0 Volts.
Byte: Conjunto de 8 bits(8 pode parecer um valor arbitrário, mas não se preocupe com isso).

## Operadores

Operadores binários em linguagem C
A linguagem C apresenta uma grande variedade de operadores. A seguir são apresentados os operadores para operações binarias, bit a bit:


`&`	
E (AND)

`|`	
OU (OR)

`^`	
OU-EXCLUSIVO (XOR)

`~`	
NOT ou Complemento de 1

`<<`	
Deslocamento à esquerda

`>>`	
Deslocamento à direita

Os operadores &, |, ^ e ~ funcionam como apresentado anteriormente e têm as 
saidas conforme exibidos em suas tabelas verdades. Os operadores de deslocamento 
fazem o shift de bits para esquerda ou direita.

## Usando operadores

Vamos assumir que x incialmente tenha o valor 0b00000001, valor 1 em decimal.

```c
x = (x<<2);
```

Após a operação acima,  será atribuido a x o valor 0b000000100, valor 4 em decimal.

Se em seguida realizarmos uma operação de deslocamento à direita:

```c
x = (x>>1);
```

Após essa operação será atribuído à variável x o valor 0b00000010, valor 2 em decimal.

## Ativando um bit

Desejamos colocar em nivel 1 o bit 5 do PORTB, no ATmega328. 
Para isso fazemos a seguinte operação:

```c
PORTB = PORTB|0b00100000;
```

Para facilidade na criação da máscara, utiliza-se o operador de deslocamento à esquerda, 
ficando da seguinte forma:

```c
PORTB = PORTB | (1<<5);
```

Será feita a lógica OU com o byte criado na operação (1<<5), 
que deslocou o valor ‘1’ 5 vezes para a esquerda.

A operação pode ser simplificada, ficando da seguinte forma:

```c
PORTB |= (1<<5);
```

## Limpando um bit

Para limpar um bit específico de uma variável ou registrador, ou seja, 
colocar nível lógico 0, utiliza-se o operador & (AND). 
Vamos utilizar o mesmo registrador e bit utilizado no exemplo anterior como exemplo:

```c
PORTB = PORTB & 0b11011111;
```
Usando o operador de deslocamento ficará da seguinte forma:

```c
PORTB = PORTB & (~(1<<5);
```
Note que é necessário inverter os valores para a máscara ficar da forma desejada.

A operação pode ser simplificada, ficando da seguinte forma:

```c
PORTB &= ~(1<<5);
```
## Invertendo o estado de um bit

Para inverter o estado lógico de um bit utiliza-se o operador ^ (OU-Exclusivo). 
Continuamos com o mesmo bit e registrador dos exemplos anteriores:

```c
PORTB = PORTB^0b00100000;
```

Usando o operador de deslocamento ficará da seguinte forma:

```c
PORTB = PORTB ^ (1<<5);
```

A operação pode ser simplificada, ficando da seguinte forma:

```c
PORTB ^= (1<<5);
```

## Testando valor de um bit

Para teste de um bit também utilizaremos a lógica & (AND) para operação com a máscara 
de bits. Por exemplo, temos uma tecla ligada ao pino 2 do PORTD do Atmega328. 
Para leitura desse pino utilizamos o registrador PIND. 
A operação ficará da seguinte forma:

```c
PIND & (1<<2)
```

Caso o bit de teste tenha o valor 1, o resultado conterá o valor 1 somente na posição do bit, caso contrário o resultado será 0.

Esta operação pode ser usada em uma estrutura de descição if, por exemplo:

```c
if (PIND & (1 << 2)) {
 
  //executa comandos dentro do if se o pino testado estiver com o valor lógico 1
 
}
```

## Alguns macros do pre-processador 

set bit
```c
#define setBit(valor,bit) (valor |= (1<<bit))
```

clear bit
```c
#define clearBit(valor,bit) (valor &= ~(1<<bit))
```

toogle bit
```c
#define toogleBit(valor,bit) (valor ^= (1<<bit))
```

teste bit
```c
#define testBit(valor,bit)    (valor & (1<<bit))
```
## Hardware Registers


São lugares especiais na memória, bytes, cujos valores afetam o hardware do MCU,
vamos entender melhor agora.


DDRx: Data Direction Register, indica se o pino é entrada ou saída. No código
usamos DDRB, o B indica que estamos trabalhando com os pinos da porta B. Os pinos nos
AVRs são divididos em portas, repare no pinout do Atmega 328P abaixo, temos PB, PC e
PD. No ATiny85 como existem poucos pinos temos apenas o PB.

Existem duas maneiras de alterar os valores nos registers:

1. Essa é a forma mais intuitiva

Associamos 0 (Input) ou 1 (Output) a cada bit,
lembrando que cada bit representa um pino a partir do pino 0, da direita para a esquerda.

```c
DDRB = 0b00010000;
```

Apenas o pino 4 será um output, repare que é o bit na posição 4 (contando a partir de
0 da direita para a esquerda).

	

2. Essa é a forma mais elegante.

```c
DDRB |= (1 << DDB4);
```

Tornamos o bit na posição 4 um 1. Não podemos trocar o 1 por 0 e esperar que o bit
se torne 0, deveríamos fazer a seguinte operação para zerar o bit 4.

```c
DDRB &= ~(1 << DDB4);
```

PORTx: Port Data Register, define se o pino está HIGH ou LOW.

Agora que sabemos o que fazem os hardware registers é fácil entender o código
acima. Primeiro definimos o pino 4 da porta B como saída, dentro do loop mudamos o
estado do pino com intervalos de 1s usando a função `_delay_ms()`.

## Observação Prática

Colocar 1 no bit x:

```c
BYTE |= (1 << x);
```

Colocar 0 no bit x:

```c
BYTE &= ~(1 << x);
```


Alternar o valor no bit x:

```c
BYTE ^= (1 << i);
```

Testar par ou impar

```c
if (num & 1)
   cout << "impar";
else
   cout << "par";
```

Multiplar e Dividir N por 2

```c
// Multiply n with 2
n = n << 1;

// Divide n by 2
n = n >> 1;
```

A quick way to swap a and b

```c
a ^= b;
b ^= a;
a ^= b;
```

Contar caracteres de uma string

```c
//  Use of strlen() can be avoided by:
for (i=0; s[i]; i++) 
{ 
}
// loop breaks when the character array ends.
```

Para calcular o numero de digitos de um numero 

```c
int n_digitos=floor(log10(N)) + 1;
```

saber se um numero é potência de 2:
```c
return x && (!(x&(x-1)));
```


## Código 1 - Blink

```c
#define F_CPU 1000000UL
#include <avr/io.h>
#include <util/delay.h>

int main(void)
{
	//Define pino 4 como saída
	DDRB |= (1 << DDB4);

while (1)
{
	//Pino 4 HIGH
	PORTB |= (1 << PB4);
	//Delay(espera) de 1 segundo
	_delay_ms(1000);
	PORTB &= ~(1 << PB4);
	//Pino 4 LOW
	_delay_ms(1000);
    }
}
```

## Código 1a - blink estilo AVR

```c
#include <avr/io.h>
#include <util/delay.h>

#define LED      PB0
#define LED_DDR  DDRB
#define LED_PORT PORTB

#define DELAYTIME 200

#define setBit(sfr, bit)     (_SFR_BYTE(sfr) |= (1 << bit))
#define clearBit(sfr, bit)   (_SFR_BYTE(sfr) &= ~(1 << bit))
#define toggleBit(sfr, bit)  (_SFR_BYTE(sfr) ^= (1 << bit))

int main(void) {

  // Init
  setBit(LED_DDR, LED);                      /* set LED pin for output */

  // Mainloop
  while (1) {

    setBit(LED_PORT, LED);
    _delay_ms(DELAYTIME);

    clearBit(LED_PORT, LED);
    _delay_ms(DELAYTIME);

  }
  return 0;                                          /* end mainloop */
}
```

## Código 2 - usando um botão

```c
#define F_CPU 1000000UL
#include <avr/io.h>
#include <util/delay.h>

int main(void)
{
    //Pino 4 como output
    DDRB |= (1 << DDB4);
    //Pino 0 com input
    DDRB &= ~(1<<DDB0);
    //Ativa o resistor Pull-up no pino 0
    PORTB |= (1<<PB0);
    //Pino 4 LOW
    PORTB &= ~(1<<PB4);
 
    while (1) 
    {
 	   //Botão pressionado ? (0V no pino 0 ?)
 	   if((PINB & (1 << PINB0)) == 0)
 	   {
 	       //LED ligado
 	       PORTB|= (1<<PB4);
 	   }
 	   else
 	   {
 	       //LED desligado
 	       PORTB &= ~(1<<PB4);
 	   }
    }
}
```

## Pov toy

```c
// POV toy demo framework //

// ------- Preamble -------- //
#include <avr/io.h>
#include <util/delay.h>

// -------- Functions --------- //
void POVDisplay(uint8_t oneByte) {
  PORTB = oneByte;
  _delay_ms(2);
}

int main(void) {
  // -------- Inits --------- //
  DDRB = 0xff;                    /* Set up all of LED pins for output */
  // ------ Event loop ------ //
  while (1) {                                              /* mainloop */
    POVDisplay(0b00001110);
    POVDisplay(0b00011000);
    POVDisplay(0b10111101);
    POVDisplay(0b01110110);
    POVDisplay(0b00111100);
    POVDisplay(0b00111100);
    POVDisplay(0b00111100);
    POVDisplay(0b01110110);
    POVDisplay(0b10111101);
    POVDisplay(0b00011000);
    POVDisplay(0b00001110);

    PORTB = 0;
    _delay_ms(10);
  }                                                    /* end mainloop */
  return 0;
}
```


Os exemplos podem ser testados com a plataforma [tinkercad](https://www.tinkercad.com/)

## Baixando o AVR-GCC no Ubuntu

Para compilar os programas localmente no Ubuntu, utilize o avr-gcc.

Os passos a seguir baixam e instalam o avr-gcc na estação. 

```shell
sudo apt-get update
```

```shell
sudo apt-get install gcc build-essential
```

Para configurar o conjunto de ferramentas de software para o ambiente de 
desenvolvimento avr, instale gcc-avr (compilador avr gcc), binutils-avr 
(utilitários binários para avr), avr-libc (biblioteca C para microcontroladores avr) 
e gbd-avr (depurador gnu para avr)

```shell
sudo apt-get install gcc-avr binutils-avr avr-libc gdb-avr
```

Instalar software de programação no sistema avrdude. AVRDUDE é um utilitário de 
código aberto para baixar/carregar/manipular o conteúdo ROM e EEPROM de 
microcontroladores AVR usando a técnica de programação no sistema (ISP).

```shell
sudo apt-get install avrdude
```

Se você estiver usando programadores USB como atmel “avrisp mk2” ou 
“usbtiny” para programar seu microcontrolador, você também precisará instalar 
libusb e libusb-dev


```shell
sudo apt-get install libusb-dev
```

Conecte o AVR ISP mkII ao PC. Use o seguinte comando

```shell
lsusb
```

Você deve ter atmel avrisp mkii listado na saída.

Conecte o cabeçalho de programação de 6 pinos AVR ISP mkII à placa

Verifique a assinatura do dispositivo de leitura. Use o seguinte comando

```shell
$sudo avrdude -c avrisp2 -p t44
```

Se tudo correr bem, você deve conseguir ler a assinatura do dispositivo com sucesso. 
Isso confirma que você tem o toolchain de software funcionando e pode falar com seu 
microcontrolador por meio do programador.



