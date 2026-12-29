![Sprite Operator](media/sprite-operator-banner.png)

# Get a whole sprite set ready for your game

Sprite Operator is a free Windows app for resizing sprites and backgrounds in batches. Keep thin lines intact, give a set of icons the same palette, and compare each result with its original before exporting.

**[Download for Windows x64](https://github.com/ripepixel1214/SpriteOperator/releases/download/v1.0.0/SpriteOperator-1.0.0-win-x64-Setup.exe)** · [Release notes](https://github.com/ripepixel1214/SpriteOperator/releases/latest) · [Explore interactive examples](https://ripepixel.dev/sprite-operator/) · [Get it on itch.io](https://ripepixel.itch.io/sprite-operator)

Editing and batch conversion run locally. You can use both without an AI account.

![Sprite Operator comparing a portrait with its resized, 32-color preview](media/convert-workflow.gif)

Here the portrait is resized to **384 × 512**. Nine handpicked colors stay in the **32-color palette** while the edges are cleaned up.

## Keep thin lines when you resize

At **120 × 80**, the bowstring disappears. Turn on **Line Preservation** with the Area filter to keep it connected. Both previews below are enlarged from the same output size.

![The bowstring disappears on the left and stays connected on the right](media/lines.png)

## Keep the red needle in an eight-color compass

Both versions use eight colors. **Favor Hues** makes room for colors that only appear in a few pixels. If you need an exact shade, use [Lock Colors](https://ripepixel.dev/sprite-operator/#lock-colors).

![The compass needle blends into the brass on the left and stays red on the right](media/compass.png)

## Give a set of icons one palette

These three items started with different shades of gold. With a **36-color shared palette**, they all use `#F0BC59` for the highlight. The potion stays pink and the spellbook stays green.

![A potion, key and spellbook with matching gold highlights](media/inventory.png)

[Compare the original icons and the shared palette](https://ripepixel.dev/sprite-operator/#shared-palette)

## Prepare files for your game

- Remove a flat background or trim transparent margins.
- Split a grid-based sprite sheet into individual frames.
- Save converted copies as PNGs or pack sprites into an atlas with JSON metadata.

## Edit a selection with AI (optional)

Select the visor and ask for cracked amber glass. **Repaint Selection** changes the glass while keeping the copper rim intact. Review the preview before applying the edit.

![The same diving helmet with teal glass before editing and cracked amber glass afterward](media/helmet.png)

AI selection editing requires a signed-in Codex CLI. Image generation requires a configured provider.

## Install on Windows

[Download the Windows x64 installer](https://github.com/ripepixel1214/SpriteOperator/releases/download/v1.0.0/SpriteOperator-1.0.0-win-x64-Setup.exe). The installer is unsigned. See the [release notes](https://github.com/ripepixel1214/SpriteOperator/releases/latest) for the SHA-256 checksum. Run Setup and choose the components you want.

| Setup option | What you get |
| --- | --- |
| Desktop App Only | The desktop editor and the Sprite Operator command-line tool. |
| Codex Plugin Only | The Codex plugin and the Sprite Operator command-line tool. |
| Desktop App and Codex Plugin | The desktop editor, the Codex plugin, and the shared command-line tool. |

For the desktop app, open **Sprite Operator** from the Start menu, then open an existing PNG or choose **Open Sample Images**.

## Convert a folder from PowerShell

With the default installation, run this from a project folder containing an `items` directory. It writes copies to `items-64` and fits each image to 64 pixels on its longest side.

```powershell
& "$env:LOCALAPPDATA\Programs\Sprite Operator\sprite-operator.exe" convert .\items --project . --size 64 --aspect-axis longest --out .\items-64
```

## Use it in Codex

1. Install Codex before running Setup and select a setup option that includes the plugin.
2. Open a new Codex chat and select **Sprite Operator**.
3. Try “Resize this PNG to 32 × 32 and save it as a separate file.”

The plugin uses the same local tools as the desktop app for resizing, palette reduction and sprite-sheet splitting.

If you installed Codex after Setup, run this from PowerShell to register the plugin with the default install location:

```powershell
& "$env:LOCALAPPDATA\Programs\Sprite Operator\sprite-operator.exe" plugin install
```

## Update and get help

Download the Windows installer from the [latest release](https://github.com/ripepixel1214/SpriteOperator/releases/latest) and run it over your current installation. Pick the components you want to use after the update. The app and plugin use the same default workspace under `%LOCALAPPDATA%\SpriteOperator\workspace`.

Report issues under [Issues](https://github.com/ripepixel1214/SpriteOperator/issues). Include your Sprite Operator version, which setup option you used, and steps to reproduce the problem.

Sprite Operator is free to download. You can support development with an optional tip on [itch.io](https://ripepixel.itch.io/sprite-operator).
