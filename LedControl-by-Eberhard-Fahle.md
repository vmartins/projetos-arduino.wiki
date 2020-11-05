# LedControl
LedControl é uma biblioteca para os drivers de display LED MAX7221 e MAX7219. Apenas alguns componentes são necessários para controlar 64 Leds ou um display de 7 segmentos.

## Funções
### Inicialização
Os 3 primeiros parâmetros representam os números dos pinos conectados no Arduino. O quarto parâmetro é o número de dispositivos em cascata que você está usando. A biblioteca pode endereçar até 8 dispositivos de uma única variável LedControl. Há uma pequena penalidade de desempenho implícita em cada dispositivo que você adiciona à cadeia, mas a quantidade de memória usada pelo código da biblioteca permanecerá a mesma, não importa quantos dispositivos você defina. Uma vez que um LedControl não pode endereçar mais de 8 dispositivos, apenas valores entre 1..8 são permitidos.

```
LedControl lc1 = LedControl(DIN, CLK, CS, 1); 
```

### Modo de economia de energia
Os leds consomem muita energia quando estão acesos. Dispositivos operados por bateria precisam de uma maneira de economizar energia desligando toda a tela, quando o usuário não precisa. O MAX72XX suporta um modo de desligamento de energia.

No modo desligamento o módulo desliga todos os Led's do display, mas os dados são mantidos. Quando o dispositivo sai do modo de desligamento, os mesmos Leds ficam acesos como antes de entrar no modo de espera. É ainda possível enviar novos dados durante o modo de desligamento. Quando o dispositivo for reativado, os novos dados irão aparecer no display.
O primeiro parâmetro ```endereco``` representa o endereço do display para controlar e o ```status``` indica se o display entrará no modo de desligamento (```true```) ou não  (```false```).

```
void shutdown(int endereco, bool status);
```

### Brilho da tela
Com a função ```setIntensity```, o brilho dos Leds pode ser definido em 16 passos discretos (0 até 15). Valores mais altos tornam o visor mais claro. Valores maiores que 15 serão descartados sem alterar o brilho. Mesmo o valor mais baixo 0 não desligará completamente o display.
O primeiro parâmetro ```endereco``` representa o endereço do display para controlar e o ```intensidade``` define o nível de brilho.
```
void setIntensity(int endereco, int intensidade); 
```

### Controle de um único segmento
O primeiro parâmetro ```endereco``` representa o endereço do display para controlar. O segundo parâmetro ```posicao``` é a posição de um dos 8 dígitos (0..7). O ```segmento``` é o número do segmento do dígito que se deseja controlar (veja imagem abaixo para identificar o número de cada segmento). O ```status``` indica se o led será ligado (```true```) ou não (```false```).

![Coordenadas](./img/segmentos.png)

```
void setLed(int endereco, int posicao, int segmento, boolean estado); 
```

### Controle todos segmentos de uma posição
Permite controlar o conjunto de segmentos de uma posição que serão acesos.
O primeiro parâmetro ```endereco``` representa o endereço do display para controlar. O segundo parâmetro ```posicao``` é a posição de um dos 8 dígitos (0..7). O terceiro parâmetro ```valor``` é a representação binária (8 bits) de todos os segmentos que se deseja ligar. Por exemplo, se deseja formar a letra ```A```, então os segmentos ```0```, ```1```, ```2```, ```4```, ```5``` e ```6``` devem estar acesos e o segmento ```3``` deve ficar desligado, logo a representação binária seria ```1110111``` e convertendo para hexadecimal o valor seria ```0x77```.

![Coordenadas](./img/segmento-a.png)

```
void setRow(int endereco, int posicao, byte valor); 
```

Consulte a tabela do site [WikiChip](https://en.wikichip.org/wiki/seven-segment_display/representing_letters) para obter o valor de cada letra.

## Caracteres
Há um conjunto limitado de caracteres que fazem sentido (visual) em uma tela de 7 segmentos. Um uso comum seria o caractere - para preceder valores negativos e os 6 caracteres para valores hexadecimais inteiros.

A função ```setChar``` aceita um valor do tipo char no intervalo de uma codificação ASCII de 7 bits. Existem alguns caracteres que fazem sentido em uma tela de 7 segmentos.

Aqui está o conjunto de caracteres:
- ```0``` ```1``` ```2``` ```3``` ```4``` ```5``` ```6``` ```7``` ```8``` ```9```
- ```A``` ```a``` (imprime maiúsculas)
- ```B``` ```b``` (imprime minúsculas)
- ```C``` ```c``` (imprime minúsculas)
- ```D``` ```d``` (imprime minúsculas)
- ```E``` ```e``` (imprime maiúsculas)
- ```F``` ```f``` (imprime maiúsculas)
- ```H``` ```h``` (imprime maiúsculas)
- ```L``` ```l``` (imprime maiúsculas)
- ```P``` ```p``` (imprime maiúsculas)
- ```-``` (o sinal de menos)
- ```.``` ```,``` (acende o ponto decimal)
- ```_``` (o sublinhado)
- <ESPAÇO> (o caractere em branco ou espaço)

O primeiro parâmetro ```endereco``` representa o endereço do display para controlar. O segundo parâmetro ```posicao``` é a posição de um dos 8 dígitos (0..7). O terceiro parâmetro ```caractere``` é o caractere a ser exibido e o último parâmetro indica se o led do ponto decimal será aceso ou não.

```
void setChar(int endereco, int posicao, char caractere, boolean ponto_decimal);
```