## Themes

> WARNING: Be careful when using other people's themes as malware can be embedded into the ps1 scripts

There are a few dependencies to the themes, you can download the TerminalChad font library [here](https://github.com/ChobbyCode/TerminalChad/raw/main/src/TerminalChad/Fonts/TerminalChad-Fonts.zip)

### Using Themes

In TerminalChad you have themes, that is the main feature.

To view the themes on your system, you can type the following command in your terminal:
```
terminalchad theme
```
You can then type the name of the theme you like the most after the command, here is an example:
```
terminalchad theme retro-clean
```

### Creating your own theme

To create your own theme you can navigate to your 'appdata/roaming/TerminalChad/Themes' directory and copy the default theme.
You can modify the contents of the theme to get it change to what you want.

There are four parts in these files:

#### profile.ps1 

This is used as startup information, it does not need to be modified unless you want to change the startup behaviour of powershell.

#### config.json

This is the config file for oh-my-posh, replace the contents with your favourite [oh-my-posh theme](https://ohmyposh.dev/docs/themes), you can alternatively create your own similar to some of the themes.

#### settings.json 

This is the configuration file for Windows Terminal, this defines colours, keybinds etc... You can edit your settings file as normal in Windows Terminal but when you want to add it as a theme you can press shift on the settings button to open it in text view, copy that and replace contents in your theme.

#### startup-text.ps1

This is pretty self-explanatory, it's the startup text. Use some ascii text generator and then replace the contents to change your startup text 

