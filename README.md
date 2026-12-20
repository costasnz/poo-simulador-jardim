# Simulador de Jardim

Trabalho prático de Programação Orientada a Objetos (ISEC). É um simulador em consola, escrito em C++17, de um jardim com plantas, ferramentas e um jardineiro. O tempo avança por instantes: em cada um, as plantas tiram água e nutrientes do solo, crescem, multiplicam-se ou morrem, e as ferramentas atuam onde estão.

## Compilar e correr

Precisa de CMake 3.20 ou mais recente e de um compilador com suporte para C++17.

```bash
cmake -S . -B build
cmake --build build
./build/PraticalWork_POO
```

## Como se usa

O programa lê comandos da linha de comandos. O primeiro tem de ser `jardim`, que cria o jardim (até 26x26). As coordenadas escrevem-se com duas letras, linha e coluna, por exemplo `ab`.

```
jardim 8 10
entra ac
planta ad r
avanca 5
lplantas
fim
```

| Comando | O que faz |
|---|---|
| `jardim <lin> <col>` | cria o jardim |
| `executa <ficheiro>` | corre os comandos de um ficheiro de texto |
| `avanca [n]` | avança n instantes |
| `entra <coord>` / `sai` | o jardineiro entra ou sai do jardim |
| `w` `a` `s` `d` | move o jardineiro |
| `planta <coord> <c\|r\|e\|x>` | planta um cacto, roseira, erva daninha ou planta exótica |
| `colhe <coord>` | colhe a planta dessa posição |
| `compra <g\|a\|z\|t>` | compra um regador, adubo, ferramenta Z ou tesoura |
| `pega <n.º série>` / `larga` | pega numa ferramenta da mochila ou larga a da mão |
| `lplantas`, `lplanta <coord>`, `larea`, `lsolo <coord>`, `lferr` | listagens |
| `grava <nome>`, `recupera <nome>`, `apaga <nome>` | guarda e repõe o estado do jardim em memória |
| `fim` | termina |

O jardineiro tem limites por instante: movimentos, entradas e saídas, plantações e colheitas. Os valores estão em `Settings.h`.

## Organização do código

- `Simulador` lê e valida os comandos e faz passar o tempo.
- `Jardim` é a grelha de `Posicao`. Cada posição tem água, nutrientes e, no máximo, uma planta e uma ferramenta.
- `Planta` é uma classe abstrata. `Cacto`, `Roseira`, `Ervadaninha` e `PlantaExotica` implementam `passarInstante()` com regras diferentes de absorção, multiplicação e morte.
- `Ferramenta` também é abstrata. `Regador`, `Adubo`, `Tesoura` e `FerramentaZ` implementam `aplicar()` e `estaGasta()`.
- `Jardineiro` guarda a posição, a ferramenta na mão e a mochila.
- `Settings` junta todas as constantes da simulação num só sítio.

As plantas e as ferramentas são guardadas por ponteiros para a classe base. O comportamento de cada uma é decidido por polimorfismo, através dos métodos virtuais, e os destrutores virtuais garantem que cada objeto é libertado corretamente.
