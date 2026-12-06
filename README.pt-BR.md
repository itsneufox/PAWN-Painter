# PAWN Painter

[English](README.md) | Português (Brasil)

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/itsneufox.pawn-painter)](https://marketplace.visualstudio.com/items?itemName=itsneufox.pawn-painter)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Build](https://github.com/itsneufox/PAWN-Painter/actions/workflows/node.js.yml/badge.svg)](https://github.com/itsneufox/PAWN-Painter/actions/workflows/node.js.yml)

Uma extensão do VS Code que mostra, escolhe e converte cores em código PAWN, para quem faz scripts de servidores SA-MP ou open.mp.

## Funcionalidades

- Reconhece todos os formatos de cor do PAWN:
  - Hex: `0xFF0000FF`, `0xFF0000` (com ou sem alpha)
  - Entre chaves: `{FF0000}`, `{00FF00}`, `{0000FF}`
  - Arrays RGB: `{255, 0, 0}`, `{0, 255, 0}`
  - Códigos de GameText: `~r~`, `~g~`, `~b~`, `~y~`, `~p~`, `~l~`, `~w~`, `~s~`
- Colore o texto depois dos códigos de GameText, incluindo os níveis de clareza (`~r~~h~`, `~g~~h~~h~`)
- Colore o texto depois de códigos `{RRGGBB}` dentro de strings
- Colore argumentos de string pela cor hex passada antes deles
- Clique no quadradinho de cor para abrir o seletor de cores do VS Code
- Clique com o botão direito para converter entre formatos de cor do PAWN
- Avisa sobre cores invisíveis (alpha `00`)
- Avisa sobre número ímpar de tils em strings de GameText, que pode crashar os jogadores
- Permite ignorar cores em linhas específicas ou em arquivos inteiros
- Cada recurso pode ser ligado ou desligado e mostrado como texto colorido, sublinhado ou fundo
- Interface em inglês, alemão, espanhol, francês, italiano, português e russo

## Requisitos

- VS Code 1.74 ou mais recente

## Instalação

1. Abra o VS Code
2. Vá em Extensões (`Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Procure por "PAWN Painter"
4. Clique em Instalar

Ou instale pelo [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=itsneufox.pawn-painter).

## Uso

O PAWN Painter funciona em arquivos `.pwn`, `.inc`, `.p` e `.pawno`. É só abrir um que as cores aparecem sozinhas.

### Detecção de cores

```pawn
// Hex colours - show colour picker squares
new red = 0xFF0000FF;
new green = 0x00FF00;

// Braced colours - show colour picker squares
new color1 = {FF0000};
new color2 = {00FF00};

// RGB arrays - show colour picker squares
new rgbRed[3] = {255, 0, 0};
```

### Cores de GameText

O texto depois de um código de GameText fica com aquela cor:

```pawn
// GameText codes colour the following text
SendClientMessage(playerid, -1, "~r~This text is red ~g~This text is green");

// Light levels make colours progressively lighter
SendClientMessage(playerid, -1, "~r~~h~Light red ~g~~h~~h~Very light green");
```

### Aviso de crash no GameText

Um número ímpar de tils numa string de GameText pode crashar os jogadores, então o PAWN Painter marca isso:

```pawn
// WARNING: Uneven tildes may crash players
GameTextForAll("~r~Hello, ~g~world~", 5000, 3);  // 5 tildes (odd number)
GameTextForPlayer(playerid, "~", 3000, 1);       // 1 tilde (odd number)

// SAFE: Even number of tildes
GameTextForAll("~r~Hello, ~g~world!", 5000, 3);  // 4 tildes (even number)
GameTextForPlayer(playerid, "~w~Safe message", 3000, 1); // 2 tildes (even)
```

Isso só vale para `GameTextForAll` e `GameTextForPlayer`. Outras funções, como `SendClientMessage`, não têm esse problema.

### Cores inline

Cores entre chaves dentro de uma string colorem o texto que vem depois:

```pawn
SendClientMessage(playerid, -1, "Normal text {FF0000}red text {00FF00}green text");
```

### Cores por parâmetro hex

Argumentos de string ficam com a cor do valor hex que vem antes deles:

```pawn
// String gets coloured based on the hex parameter
SendClientMessage(playerid, 0xFF0000FF, "This message appears red");
SendClientMessage(playerid, 0x00FF00FF, "This message appears green");
```

### Convertendo cores

Selecione uma cor, clique com o botão direito e escolha um formato em "Converter Cor Para" (`0xRRGGBBAA`, `0xRRGGBB`, `{RRGGBB}` ou RGB):

```pawn
// Select and right-click any of these to convert
0xFF0000FF  →  Convert to braced, RGB, etc.
{FF0000}    →  Convert to hex, RGB, etc.
255, 0, 0   →  Convert to hex, braced, etc.
```

### Ignorando linhas e arquivos

Para parar a detecção de cores em algumas linhas ou num arquivo inteiro, clique com o botão direito e abra "Ignorar/Restaurar Cores":

- Ignorar Linhas Selecionadas / Restaurar Linhas Selecionadas
- Ignorar Todas as Cores Neste Arquivo / Restaurar Todas as Cores Neste Arquivo

Para ver ou limpar o que você ignorou, use "Mostrar Histórico de Linhas Ignoradas" ou "Limpar Todas as Linhas Ignoradas" na Paleta de Comandos.

### Configurações

Abra as configurações (`Ctrl+,` / `Cmd+,`) e procure por `pawn-painter`.

Geral:

| Configuração | Descrição | Padrão |
|--------------|-----------|--------|
| `pawn-painter.disable` | Desativa a extensão inteira | `false` |
| `pawn-painter.general.enableColorPicker` | Mostra os quadradinhos do seletor de cores do VS Code | `true` |
| `pawn-painter.performance.colorDecoratorLimit` | Número máximo de quadradinhos de cor que o VS Code mostra (de 100 a 10000). Também atualiza o `editor.colorDecoratorsLimit` do VS Code. Valores altos podem deixar tudo mais lento, e talvez seja preciso reiniciar o VS Code | `500` |

GameText:

| Configuração | Descrição | Padrão |
|--------------|-----------|--------|
| `pawn-painter.gameText.textEnabled` | Colore o texto depois dos códigos de GameText | `true` |
| `pawn-painter.gameText.textStyle` | Estilo do texto de GameText | `"text"` |

Texto inline:

| Configuração | Descrição | Padrão |
|--------------|-----------|--------|
| `pawn-painter.inlineText.textEnabled` | Colore o texto depois de cores entre chaves | `true` |
| `pawn-painter.inlineText.textStyle` | Estilo do texto inline | `"text"` |

Parâmetros hex:

| Configuração | Descrição | Padrão |
|--------------|-----------|--------|
| `pawn-painter.hexParameter.textEnabled` | Colore strings pelo parâmetro hex | `true` |
| `pawn-painter.hexParameter.textStyle` | Estilo do texto de parâmetro hex | `"text"` |

Avisos de alpha:

| Configuração | Descrição | Padrão |
|--------------|-----------|--------|
| `pawn-painter.hex.showAlphaWarnings` | Avisa sobre cores com alpha `00` | `true` |
| `pawn-painter.alphaWarnings.highlightCode` | Destaca o próprio código da cor | `true` |
| `pawn-painter.alphaWarnings.highlightStyle` | Como destacar o código da cor | `"underline"` |

As configurações de estilo aceitam:

- `text`: colore o próprio texto
- `underline`: adiciona um sublinhado colorido
- `background`: adiciona um fundo colorido

### Comandos

Abra a Paleta de Comandos (`Ctrl+Shift+P` / `Cmd+Shift+P`) e digite "PAWN Painter". Com o VS Code em português, os comandos aparecem assim (em inglês, com os nomes do [README em inglês](README.md#commands)):

| Comando | Descrição |
|---------|-----------|
| `PAWN Painter: Converter para 0xRRGGBBAA` | Converte a cor selecionada para hex com alpha |
| `PAWN Painter: Converter para 0xRRGGBB` | Converte a cor selecionada para hex sem alpha |
| `PAWN Painter: Converter para {RRGGBB}` | Converte a cor selecionada para o formato entre chaves |
| `PAWN Painter: Converter para RGB` | Converte a cor selecionada para RGB |
| `PAWN Painter: Alternar Destaque de Cor Hexadecimal` | Liga/desliga o destaque de cores hex |
| `PAWN Painter: Alternar Pré-visualização de Cor GameText` | Liga/desliga a prévia de cores de GameText |
| `PAWN Painter: Alternar Seletor de Cor Normal` | Liga/desliga os quadradinhos do seletor de cores |
| `PAWN Painter: Ignorar Cor na(s) Linha(s) Selecionada(s)` | Ignora as cores nas linhas selecionadas |
| `PAWN Painter: Restaurar Cor na(s) Linha(s) Selecionada(s)` | Restaura as cores nas linhas selecionadas |
| `PAWN Painter: Ignorar Todas as Cores Neste Arquivo` | Ignora o arquivo inteiro |
| `PAWN Painter: Restaurar Todas as Cores Neste Arquivo` | Restaura o arquivo inteiro |
| `PAWN Painter: Mostrar Histórico de Linhas Ignoradas` | Lista as linhas ignoradas |
| `PAWN Painter: Limpar Todas as Linhas Ignoradas` | Limpa todas as linhas ignoradas |
| `PAWN Painter: Atualizar Cores e Texto` | Redesenha as cores e decorações de texto |
| `PAWN Painter: Redefinir Estado do Guia (Mostrar Guia na Próxima Inicialização)` | Mostra o guia de novo na próxima vez que o VS Code abrir |

### Solução de problemas

Lento com arquivos grandes:

- Diminua o `pawn-painter.performance.colorDecoratorLimit` ou desligue os recursos de texto que você não usa
- Ignore arquivos que não precisam de detecção de cores

Cores sobrepostas: quando mais de uma regra pode colorir o mesmo texto, o PAWN Painter segue esta ordem:

1. Cores de GameText (maior prioridade)
2. Cores inline entre chaves
3. Cores por parâmetro hex (menor prioridade)

Avisos de alpha: cores com alpha `00` são invisíveis. O PAWN Painter avisa sobre elas e desenha o texto com pelo menos 30% de opacidade para continuar legível.

## Compilação

Você precisa do Node.js (o CI roda no 20 e no 22).

```bash
npm install
npm run compile
npm run package
```

O `npm run compile` roda o lint e os testes antes de empacotar. O `npm run package` gera o `pawn-painter.vsix`.

Para rodar só os testes:

```bash
npm test
```

## Contribuindo

1. Faça um fork do repositório
2. Crie uma branch para a sua feature
3. Faça suas alterações
4. Adicione testes, se fizer sentido
5. Abra um pull request

## Créditos

- Comunidades SA-MP e open.mp pelo desenvolvimento em PAWN
- Comunidade da linguagem PAWN

## Licença

Este projeto está licenciado sob a MIT License. Veja [LICENSE](LICENSE).
