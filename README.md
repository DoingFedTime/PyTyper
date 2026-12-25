# Clipboard Typer

A customizable typing simulator that types out clipboard content with human-like delays.

![Clipboard Typer themes](ExamplePictures/changingtheme.gif)

## Overview

Clipboard Typer is a Python application that simulates human typing by reading text from your clipboard and typing it out character by character with customizable delays. This tool is useful for:

- Typing into remote consoles and virtual machines that do not accept pasted text
- Recording tutorials and demos with natural-looking typing
- Entering data into applications that block pasting
- Testing input fields with realistic typing patterns

## Changing Settings

![Saving settings](ExamplePictures/saving_settings.gif)

## Features

- **Human-like Typing Simulation**: Types text with random delays between keystrokes
- **Customizable Speeds**: Adjust minimum and maximum delays between characters
- **Configurable Start Delay**: Set how long to wait before typing begins
- **Global Hotkeys**: Assign custom keyboard shortcuts for starting/stopping typing
- **Emergency Stop**: Dedicated stop key to immediately halt typing
- **Multiple Themes**: Choose between light, dark, and hacker themes
- **Persistent Settings**: Your preferences are saved between sessions

## Requirements

- Python 3.6+
- Dependencies:
  - `keyboard`
  - `pyperclip`
  - `tkinter` (usually comes with Python)

On Debian and Ubuntu, install tkinter with `sudo apt install python3-tk`. On Linux, `pyperclip` also needs `xclip`, `xsel` or `wl-clipboard` installed.

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/DoingFedTime/PyTyper.git
   ```

2. Navigate to the project directory:
   ```
   cd PyTyper
   ```

3. Install required dependencies:
   ```
   pip install keyboard pyperclip
   ```

4. Run the application:
   ```
   python clipboard-typer.py
   ```

There is no prebuilt executable. To build a Windows one yourself, run `pip install pyinstaller` and then `pyinstaller --onefile --noconsole clipboard-typer.py`; the result is in the `dist` folder.

## Usage

1. **Copy text** to your clipboard that you want to type
2. **Configure typing speed**:
   - Set the minimum and maximum delay between keystrokes
   - Set the initial delay before typing starts
3. **Set your hotkeys**:
   - Default hotkey: `ctrl+shift+t` (toggles typing on/off)
   - Default emergency stop: `esc`
4. **Save your settings** by clicking the "Save Settings" button
5. **Position your cursor** where you want the text to be typed
6. **Press your hotkey** or click "Start Typing" to begin typing the clipboard content
7. Use the emergency stop key if you need to immediately stop typing

When the app starts, the hotkey and the emergency stop key are blocked in other programs. They stop being blocked after you click "Save Settings" or record a new key.

## Security & Permissions

On Linux the `keyboard` library needs root to register global hotkeys (run with `sudo`). On Windows it works for normal windows; run the app as administrator if you want it to type into windows that are running as administrator.

## Customization

### Themes

Clipboard Typer comes with three built-in themes:
- Light: Default clean interface
- Dark: Easier on the eyes in low-light environments
- Hacker: Matrix-inspired green on black theme

![Light theme](ExamplePictures/light_theme.png)
![Dark theme](ExamplePictures/dark_theme.png)
![Hacker theme](ExamplePictures/hacker_theme.png)

### Settings File

Your settings are saved in `clipboard_typer_settings.json` in the directory you start the application from, when you click "Save Settings" and when you close the window. You can edit this file by hand, but it is ignored unless it contains `hotkey`, `stop_key`, `min_delay` and `max_delay`.

## Troubleshooting

### Hotkeys Not Working

1. Ensure you've clicked "Save Settings" after changing hotkeys
2. Try using different key combinations if a particular hotkey doesn't work
3. Some applications may block global hotkeys
4. Run the application as root (Linux) or as administrator (Windows)

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Thanks to the creators of the `keyboard` and `pyperclip` libraries

---

Created by [DoingFedTime](https://github.com/DoingFedTime)
