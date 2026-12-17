# Text Helper

Correct, rewrite, translate and dictate text in any Mac app · Text in jedem Mac-Programm korrigieren, umformulieren, übersetzen und diktieren

[English](#english) · [Deutsch](#deutsch)

## English

**Text Helper** is a macOS app that edits selected text and turns speech into finished text. All of it runs on your Mac.

### What it does

- **Edit selected text** – correct it, make it more formal or translate it, in almost any app.
- **Dictate** – hold fn and speak. Filler words and slips of the tongue are cleaned up.
- **Your own skills** – write instructions that can also run automatically.
- **Choose the model** – Apple's built-in model or a small language model that you download in the app.

![Sidebar, recording and menu for selected text](shots/overview-en.png)

| Your own skills | Choose a model | Dictation history |
| --- | --- | --- |
| ![Your own skills](shots/skills-en.png) | ![Choose a model](shots/model-en.png) | ![Dictation history](shots/history-en.png) |

### Privacy

Your texts and recordings never leave your Mac. The app blocks its own internet access. Two separate helpers go online: one downloads models from Hugging Face, the other checks GitHub for updates. Both see your IP address, but never your texts. The update check can be turned off. On first start the app may download a recommended model (1.3 GB).

### Install

Requires macOS 26 and a Mac with Apple silicon. Download the ZIP from the [latest release](../../releases/latest), unzip it and move the app to your Applications folder. The app is not notarized by Apple: if macOS blocks the first start, allow it under System Settings → Privacy & Security. Then allow Accessibility and Microphone.

The app checks for new versions on its own. Updates are signed.

The source code is not hosted here. Licenses of the software used are listed in the app's settings.

## Deutsch

**Text Helper** ist eine macOS-App, die markierten Text bearbeitet und Gesprochenes in fertigen Text verwandelt. Alles läuft auf deinem Mac.

### Was sie kann

- **Markierten Text bearbeiten** – korrigieren, förmlicher machen oder übersetzen, in fast jedem Programm.
- **Diktieren** – fn halten und sprechen. Füllwörter und Versprecher werden geglättet.
- **Eigene Skills** – Anweisungen, die auf Wunsch auch von selbst laufen.
- **Modell wählen** – Apples eingebautes Modell oder ein kleines Sprachmodell, das du in der App lädst.

![Seitenleiste, Aufnahme und Menü für markierten Text](shots/overview-de.png)

| Eigene Skills | Modell wählen | Verlauf der Diktate |
| --- | --- | --- |
| ![Eigene Skills](shots/skills-de.png) | ![Modell wählen](shots/model-de.png) | ![Verlauf der Diktate](shots/history-de.png) |

### Datenschutz

Deine Texte und Aufnahmen verlassen den Mac nie. Die App sperrt sich selbst vom Internet aus. Zwei getrennte Helfer gehen online: Einer lädt Modelle von Hugging Face, der andere sucht auf GitHub nach Updates. Beide sehen deine IP-Adresse, aber nie deine Texte. Die Suche nach Updates lässt sich abschalten. Beim ersten Start lädt die App unter Umständen ein empfohlenes Modell (1,3 GB).

### Installation

Voraussetzung sind macOS 26 und ein Mac mit Apple-Chip. Lade das ZIP aus dem [neuesten Release](../../releases/latest), entpacke es und schiebe die App in den Programme-Ordner. Die App ist nicht von Apple notarisiert: Blockiert macOS den ersten Start, erlaube ihn unter Systemeinstellungen → Datenschutz & Sicherheit. Gib danach Bedienungshilfen und Mikrofon frei.

Die App sucht selbst nach neuen Versionen. Updates sind signiert.

Der Quellcode liegt nicht hier. Die Lizenzen der benutzten Software stehen in den Einstellungen der App.
