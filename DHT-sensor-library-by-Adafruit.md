# LedControl
LedControl é uma biblioteca para os drivers de display LED MAX7221 e MAX7219. Apenas alguns componentes são necessários para controlar 64 Leds ou um display de 7 segmentos.

## Funções
### Temperatura
Realiza a leitura da temperatura. O valor retornado será na unidade Celsius (°C), caso queira na unidade Fahrenheit, passe ```true``` no primeiro parâmetro.

```
float readTemperature(bool fahrenheit = false, bool force = false);
```

### Umidade
Realiza a leitura da umidade em percentural.

```
float readHumidity(bool force = false);
```

### Converter Celsius para Fahrenheit
Converte o valor fornecido em Celcius para Fahrenheit.

```
float convertCtoF(float valor);
```

### Converter Fahrenheit para Celsius
Converte o valor fornecido em Fahrenheit para Celcius.

```
float convertFtoC(float valor);
```

### Índice de calor
O índice de calor visa determinar o efeito da umidade relativa sobre a temperatura aparente do ar. Em outras palavras, é uma medida para definir qual a intensidade do calor que uma pessoa sente, variando em função da temperatura e da umidade do ar.

Versão simplificada que lê temperatura e umidade do sensor:

```
float computeHeatIndex(bool fahrenheit)
```

Usando as equações de [Rothfusz e Steadman](http://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml)

```
float computeHeatIndex(float temperatura, float umidade, bool fahrenheit)
```
