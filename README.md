# USB HID System Controller

\<p align="center">
&#x20; \<strong>Projeto de controle HID com Arduino e display OLED\</strong>
\</p>

## Sobre o projeto

O **USB HID System Controller** é um projeto desenvolvido em C++ utilizando uma placa compatível com Raspberry Pi Pico (RP2040), com o objetivo de criar uma interface física de interação com computadores por meio de USB HID (Human Interface Device).

O dispositivo possui um display OLED de 128x64 pixels, três botões físicos e um sistema de navegação por menus e submenus.

Através da interface, é possível selecionar diferentes funcionalidades direcionadas aos sistemas Linux e Windows, além de executar comandos e enviar entradas de teclado ao computador conectado.

## Funcionalidades

- Interface gráfica utilizando display OLED.
- Menu principal com seleção de sistemas operacionais.
- Submenu específico para Linux.
- Submenu específico para Windows.
- Navegação utilizando três botões físicos.
- Emulação de teclado USB HID.
- Exibição de imagens bitmap no display.
- Execução de funções específicas conforme a opção selecionada.
- Estrutura modular para adicionar novas funcionalidades.

## Hardware utilizado

| Componente                  | Função                          |
| --------------------------- | ------------------------------- |
| Raspberry Pi Pico (RP2040)  | Processamento e comunicação USB |
| Display OLED SSD1306 128x64 | Interface gráfica               |
| Botão 1                     | Navegação entre opções          |
| Botão 2                     | Seleção de opções               |
| Botão 3                     | Confirmação e execução          |
| Cabos jumper                | Conexões elétricas              |

## Bibliotecas utilizadas

```cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include "PluggableUSBHID.h"
#include "USBKeyboard.h"
```

### Descrição das bibliotecas

- **Wire.h:** comunicação I2C com o display.
- **Adafruit_GFX.h:** recursos gráficos para desenhar elementos na tela.
- **Adafruit_SSD1306.h:** controle do display OLED SSD1306.
- **PluggableUSBHID.h:** suporte à estrutura USB HID.
- **USBKeyboard.h:** permite enviar entradas de teclado ao computador conectado.

## Ligações dos componentes

### Display OLED

| Display | Raspberry Pi Pico        |
| ------- | ------------------------ |
| SDA     | SDA configurado na placa |
| SCL     | SCL configurado na placa |
| VCC     | 3.3V                     |
| GND     | GND                      |

O endereço I2C utilizado no código é `0x3C`.

### Botões

| Botão | GPIO    |
| ----- | ------- |
| BTN_1 | GPIO 20 |
| BTN_2 | GPIO 21 |
| BTN_3 | GPIO 22 |

Os botões utilizam `INPUT_PULLUP`, portanto são considerados pressionados quando o pino recebe nível LOW.

## Como funciona o sistema

O funcionamento está dividido em quatro partes principais:

### 1. Inicialização

A função `setup()` é responsável por preparar o dispositivo.

Durante a inicialização, o sistema:

1. Inicializa a comunicação I2C.
2. Inicializa o display OLED.
3. Configura os três botões.
4. Inicializa a comunicação serial.
5. Exibe a imagem de inicialização.
6. Desenha o menu principal.

### 2. Menu principal

O menu principal é controlado pela função:

```cpp
void drawMenu()
```

Ela limpa o display, apresenta o título e desenha as opções disponíveis.

Atualmente, existem duas opções:

- Linux
- Windows

A navegação é controlada pela variável `menuIndex`, que identifica a opção atualmente selecionada.

### 3. Sistema de navegação

O projeto utiliza três botões físicos:

| Botão | Ação                        |
| ----- | --------------------------- |
| BTN_1 | Avança para a próxima opção |
| BTN_2 | Marca a opção selecionada   |
| BTN_3 | Confirma e abre o submenu   |

A função `aguardarSoltar()` evita que uma única pressão seja interpretada várias vezes.

### 4. Submenus

O sistema utiliza uma estrutura chamada `ItemMenu`:

```cpp
struct ItemMenu {
    const char* nome;
    void (*acao)();
};
```

Essa estrutura permite associar um nome a uma função.

Assim, cada opção do submenu pode executar uma funcionalidade diferente.

O projeto possui dois submenus:

**Menu Linux**

- DDoS Linux
- Test
- Exit

**Menu Windows**

- DDoS Win
- DelWin
- Test
- Exit

A opção `Exit` utiliza um ponteiro nulo (`nullptr`) para indicar que o usuário deseja sair do submenu e retornar ao menu principal.

## Organização das funções

| Função             | Responsabilidade                                       |
| ------------------ | ------------------------------------------------------ |
| `setup()`          | Inicialização do hardware                              |
| `loop()`           | Controle principal do sistema                          |
| `drawMenu()`       | Desenha o menu principal                               |
| `Linux()`          | Abre o submenu Linux                                   |
| `WIN()`            | Abre o submenu Windows                                 |
| `executarMenu()`   | Executa a opção selecionada                            |
| `aguardarSoltar()` | Controla a leitura dos botões                          |
| `mostrarSistema()` | Exibe uma identificação na tela                        |
| `carregando()`     | Exibe a imagem inicial                                 |
| `exibir()`         | Exibe a imagem bitmap                                  |
| `DDoS_Linux()`     | Implementação de envio repetitivo de teclas            |
| `DDoS_Win()`       | Envia o atalho Windows + R                             |
| `teste()`          | Realiza um teste de envio de texto                     |
| `WinDel()`         | Contém uma sequência destrutiva direcionada ao Windows |

## Comunicação USB HID

Uma das principais características do projeto é a utilização de USB HID.

Essa tecnologia permite que o microcontrolador seja reconhecido pelo computador como um dispositivo de entrada, semelhante a um teclado convencional.

O objeto utilizado é:

```cpp
USBKeyboard Keyboard;
```

Alguns métodos utilizados:

```cpp
Keyboard.key_code('r', KEY_LOGO);
```

Envia uma combinação de tecla com a tecla Windows.

```cpp
Keyboard.printf("texto");
```

Envia caracteres como se fossem digitados pelo teclado.

```cpp
Keyboard.key_code('\n');
```

Envia uma tecla Enter.

Isso permite desenvolver funcionalidades que interagem diretamente com o sistema operacional.

## Imagens no display

O projeto utiliza uma imagem bitmap armazenada na memória flash do microcontrolador.

A imagem é declarada utilizando `PROGMEM`, evitando ocupar desnecessariamente a memória RAM.

A função `carregando()` realiza a inversão dos bits da imagem e apresenta o resultado no display.

A função `exibir()` utiliza o mesmo processo para apresentar novamente a imagem durante a execução das funcionalidades.

## Segurança e cuidados

Este projeto utiliza emulação de teclado USB, portanto suas funções podem interagir diretamente com o computador conectado.

**Atenção:** a função `WinDel()` contém uma sequência de comandos administrativos que tenta remover componentes essenciais do Windows, incluindo a pasta System32. Sua execução pode tornar o sistema operacional inutilizável e causar perda de dados.

A função `DDoS_Linux()` também possui um loop de envio repetitivo de entradas de teclado. Ela não implementa, por si só, um ataque DDoS de rede.

Não execute essas funcionalidades em computadores de terceiros ou em sistemas que contenham dados importantes.

Utilize o dispositivo somente em equipamentos próprios e em ambientes controlados.

## Possibilidades de expansão

A arquitetura modular permite adicionar novas opções e funcionalidades.

Algumas possibilidades:

- Novos menus e submenus.
- Interface gráfica personalizada.
- Novas imagens bitmap.
- Ferramentas de diagnóstico.
- Atalhos de teclado.
- Informações sobre o dispositivo.
- Funcionalidades de automação autorizada.
- Melhorias na navegação e experiência do usuário.

## Tecnologias

- C++
- Arduino IDE
- Raspberry Pi Pico (RP2040)
- USB HID
- I2C
- OLED SSD1306
- Adafruit GFX

## Autor

**Daniel Kennedy**

Cybersecurity | Software Development | Embedded Systems

GitHub: [@kennedy-0](https://github.com/kennedy-0)

---

\<p align="center">   Desenvolvido para estudos de programação embarcada, comunicação USB HID e interação entre microcontroladores e computadores. \</p>
