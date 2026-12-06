# PAWN Painter

English | [Português (Brasil)](README.pt-BR.md)

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/itsneufox.pawn-painter)](https://marketplace.visualstudio.com/items?itemName=itsneufox.pawn-painter)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Build](https://github.com/itsneufox/PAWN-Painter/actions/workflows/node.js.yml/badge.svg)](https://github.com/itsneufox/PAWN-Painter/actions/workflows/node.js.yml)

A VS Code extension that shows, picks and converts colours in PAWN code, for anyone scripting SA-MP or open.mp servers.

## Features

- Detects every PAWN colour format:
  - Hex: `0xFF0000FF`, `0xFF0000` (with or without alpha)
  - Braced: `{FF0000}`, `{00FF00}`, `{0000FF}`
  - RGB arrays: `{255, 0, 0}`, `{0, 255, 0}`
  - GameText codes: `~r~`, `~g~`, `~b~`, `~y~`, `~p~`, `~l~`, `~w~`, `~s~`
- Colours the text that follows GameText codes, including light levels (`~r~~h~`, `~g~~h~~h~`)
- Colours the text after `{RRGGBB}` codes inside strings
- Colours string arguments by the hex colour passed before them
- Click a colour square to open VS Code's colour picker
- Right-click to convert between PAWN colour formats
- Warns about invisible colours (alpha `00`)
- Warns about uneven tildes in GameText strings, which can crash players
- Lets you ignore colours on specific lines or whole files
- Each feature can be turned on or off, and shown as coloured text, underline or background
- UI in English, German, Spanish, French, Italian, Portuguese and Russian

## Requirements

- VS Code 1.74 or newer

## Installation

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Search for "PAWN Painter"
4. Click Install

Or install it from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=itsneufox.pawn-painter).

## Usage

PAWN Painter works on `.pwn`, `.inc`, `.p` and `.pawno` files. Open one and the colours show up on their own.

### Colour detection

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

### GameText colours

Text after a GameText code gets that colour:

```pawn
// GameText codes colour the following text
SendClientMessage(playerid, -1, "~r~This text is red ~g~This text is green");

// Light levels make colours progressively lighter
SendClientMessage(playerid, -1, "~r~~h~Light red ~g~~h~~h~Very light green");
```

### GameText crash warning

An odd number of tildes in a GameText string can crash players, so PAWN Painter flags it:

```pawn
// WARNING: Uneven tildes may crash players
GameTextForAll("~r~Hello, ~g~world~", 5000, 3);  // 5 tildes (odd number)
GameTextForPlayer(playerid, "~", 3000, 1);       // 1 tilde (odd number)

// SAFE: Even number of tildes
GameTextForAll("~r~Hello, ~g~world!", 5000, 3);  // 4 tildes (even number)
GameTextForPlayer(playerid, "~w~Safe message", 3000, 1); // 2 tildes (even)
```

This only applies to `GameTextForAll` and `GameTextForPlayer`. Other functions like `SendClientMessage` don't have this problem.

### Inline colours

Braced colours inside a string colour the text after them:

```pawn
SendClientMessage(playerid, -1, "Normal text {FF0000}red text {00FF00}green text");
```

### Hex parameter colours

String arguments take the colour of the hex value before them:

```pawn
// String gets coloured based on the hex parameter
SendClientMessage(playerid, 0xFF0000FF, "This message appears red");
SendClientMessage(playerid, 0x00FF00FF, "This message appears green");
```

### Converting colours

Select a colour, right-click and pick a format under "Convert Color To" (`0xRRGGBBAA`, `0xRRGGBB`, `{RRGGBB}` or RGB):

```pawn
// Select and right-click any of these to convert
0xFF0000FF  →  Convert to braced, RGB, etc.
{FF0000}    →  Convert to hex, RGB, etc.
255, 0, 0   →  Convert to hex, braced, etc.
```

### Ignoring lines and files

To stop colour detection on some lines or a whole file, right-click and open "Ignore/Restore Colors":

- Ignore Selected Lines / Restore Selected Lines
- Ignore All Colors In This File / Restore All Colors In This File

To see or clear what you've ignored, use "Show Ignored Lines History" or "Clear All Ignored Lines" from the Command Palette.

### Settings

Open settings (`Ctrl+,` / `Cmd+,`) and search for `pawn-painter`.

General:

| Setting | Description | Default |
|---------|-------------|---------|
| `pawn-painter.disable` | Disable the whole extension | `false` |
| `pawn-painter.general.enableColorPicker` | Show VS Code colour picker squares | `true` |
| `pawn-painter.performance.colorDecoratorLimit` | Maximum number of colour squares VS Code shows (100 to 10000). Also updates VS Code's `editor.colorDecoratorsLimit`. Higher values can slow things down, and you may need to restart VS Code | `500` |

GameText:

| Setting | Description | Default |
|---------|-------------|---------|
| `pawn-painter.gameText.textEnabled` | Colour the text after GameText codes | `true` |
| `pawn-painter.gameText.textStyle` | Style for GameText text | `"text"` |

Inline text:

| Setting | Description | Default |
|---------|-------------|---------|
| `pawn-painter.inlineText.textEnabled` | Colour the text after braced colours | `true` |
| `pawn-painter.inlineText.textStyle` | Style for inline text | `"text"` |

Hex parameters:

| Setting | Description | Default |
|---------|-------------|---------|
| `pawn-painter.hexParameter.textEnabled` | Colour strings by their hex parameter | `true` |
| `pawn-painter.hexParameter.textStyle` | Style for hex parameter text | `"text"` |

Alpha warnings:

| Setting | Description | Default |
|---------|-------------|---------|
| `pawn-painter.hex.showAlphaWarnings` | Warn about colours with alpha `00` | `true` |
| `pawn-painter.alphaWarnings.highlightCode` | Highlight the colour code itself | `true` |
| `pawn-painter.alphaWarnings.highlightStyle` | How to highlight the colour code | `"underline"` |

The style settings take one of:

- `text`: colours the text itself
- `underline`: adds a coloured underline
- `background`: adds a coloured background

### Commands

Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and type "PAWN Painter":

| Command | Description |
|---------|-------------|
| `PAWN Painter: Convert to 0xRRGGBBAA` | Convert the selected colour to hex with alpha |
| `PAWN Painter: Convert to 0xRRGGBB` | Convert the selected colour to hex without alpha |
| `PAWN Painter: Convert to {RRGGBB}` | Convert the selected colour to braced |
| `PAWN Painter: Convert to RGB` | Convert the selected colour to RGB |
| `PAWN Painter: Toggle Hex Colour Highlighting` | Toggle hex colour highlighting |
| `PAWN Painter: Toggle GameText Colour Preview` | Toggle GameText colour preview |
| `PAWN Painter: Toggle Normal Colour Picker` | Toggle the colour picker squares |
| `PAWN Painter: Ignore Colour On Selected Line(s)` | Ignore colours on the selected lines |
| `PAWN Painter: Restore Colour To Selected Line(s)` | Restore colours on the selected lines |
| `PAWN Painter: Ignore All Colors In This File` | Ignore the whole file |
| `PAWN Painter: Restore All Colors In This File` | Restore the whole file |
| `PAWN Painter: Show Ignored Lines History` | List ignored lines |
| `PAWN Painter: Clear All Ignored Lines` | Clear all ignored lines |
| `PAWN Painter: Refresh Colors & Text` | Redraw colours and text decorations |
| `PAWN Painter: Reset Guide State (Show Guide on Next Restart)` | Show the guide again next time VS Code starts |

### Troubleshooting

Slow with large files:

- Lower `pawn-painter.performance.colorDecoratorLimit`, or turn off the text features you don't need
- Ignore files that don't need colour detection

Overlapping colours: when more than one rule could colour the same text, PAWN Painter uses this order:

1. GameText colours (highest priority)
2. Inline braced colours
3. Hex parameter colours (lowest priority)

Alpha warnings: colours with alpha `00` are invisible. PAWN Painter warns about them and draws text at 30% opacity or more so it stays readable.

## Building

You need Node.js (CI runs on 20 and 22).

```bash
npm install
npm run compile
npm run package
```

`npm run compile` runs lint and tests before bundling. `npm run package` writes `pawn-painter.vsix`.

To run the tests on their own:

```bash
npm test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## Credits

- SA-MP and open.mp communities for PAWN development
- PAWN scripting language community

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
