# Sprite Operator

Edit pixels, resize sprites, reduce palettes, and prepare game images in a Windows desktop app or from a Codex chat.

## Install on Windows

Download the Windows x64 **Setup.exe** from the [latest release](../../releases/latest). Run Setup and choose the components you want.

| Setup option | What you get |
| --- | --- |
| Desktop App Only | The desktop editor and the Sprite Operator command-line tool. |
| Codex Plugin Only | The Codex plugin and the Sprite Operator command-line tool. |
| Desktop App and Codex Plugin | The desktop editor, the Codex plugin, and the shared command-line tool. |

For the desktop app, open **Sprite Operator** from the Start menu, then open an existing PNG or choose **Open Sample Images**.

## Use it in Codex

1. Install Codex before running Setup and select a setup option that includes the plugin.
2. Open a new Codex chat and select **Sprite Operator**.
3. Try “Resize this PNG to 32 × 32 and save it as a separate file.”

Pixel edits, resizing, palette reduction, and sprite-sheet splitting run locally through Sprite Operator. You can use those tools without configuring an image generation provider. To generate a new image or use AI selection editing, configure the required provider. AI selection editing in this version uses a signed-in Codex CLI.

If you installed Codex after Setup, run this from PowerShell to register the plugin with the default install location:

```powershell
& "$env:LOCALAPPDATA\Programs\Sprite Operator\sprite-operator.exe" plugin install
```

## Update and get help

Download the new Windows installer from [Releases](../../releases) and run it over your current installation. Pick the components you want to use after the update. The app and plugin use the same default workspace under `%LOCALAPPDATA%\SpriteOperator\workspace`.

Report issues under [Issues](../../issues). Include your Sprite Operator version, which setup option you used, and steps to reproduce the problem.
