# DDEV Actions

Get access to DDEV controls via the gui of your IDE. Select `Tools > DDEV`.

<img width="1510" alt="CleanShot 2022-04-23 at 09 27 30@2x" src="https://user-images.githubusercontent.com/14262622/164884888-7f3c94cb-4eef-4e24-b481-d1d29947caff.png">


# Quick access to DDEV Services

Use the quick access to frequently used DDEV services. Besides the website, there is access to Mailhog and the database administration. Therefore click on the button that shows the DDEV state.

The DDEV state is continously watched in background and updates if you change it via another terminal. You can disable that behaviour in the plugin settings.

<img width="2208" alt="ddev-services zoom" src="https://user-images.githubusercontent.com/14262622/164774561-8e234f24-a9cb-45aa-b7d9-b89e5ef11da2.png">

# Check for DDEV Updates

You will be notified by your IDE if a new version of DDEV is available to download. This check happens after opening your IDE. You can disable that behaviour in the plugin settings.

# Assistance and Completion for the DDEV Configuration

The schema of the DDEV `config.yaml` is automatically detected by your IDE. You can get smart autocompletion and automatic suggestions. You will receive suggestions when typing in the file. You can explicitly trigger suggestions by using the keyboard shortcut `ctrl + space` or via the menu `Code > Code Completion > Basic`.

<img width="2208" alt="ddev-autocompletion zoom" src="https://user-images.githubusercontent.com/14262622/164779650-f62946e0-3440-4c7b-b19a-b0e98a8653fb.png">


# Auto Configured PHP Remote Interpreter

The DDEV container and its PHP Version is auto discovered and configured as PHP remote interpreter. This will allow you to run and debug tests from your IDE in the DDEV container with zero configuration.

## Prerequisites

* IDE with PHP language support (PHPStorm)
* Enabled `org.jetbrains.plugins.phpstorm-remote-interpreter` plugin
* Enabled `org.jetbrains.plugins.phpstorm-docker` plugin
* Enabled `Docker` plugin

# Auto Configured Data Source

When starting your IDE, a connection to the database is automatically established. the `db` user is used. The connection will appear in the database window. You can open it via `View > Tool Windows > Database`.

_Please note that this feature is only available in supporting IDEs, such as PhpStorm, DataGrip or IntelliJ IDEA Ultimate._

<img width="2208" alt="ddev-database zoom" src="https://user-images.githubusercontent.com/14262622/164884823-fe28999a-24e3-4c31-9471-a12d82e7f9f7.png">

# Integrated DDEV Terminal

First open the terminal view. Click on `View > Tool Windows` in the menu bar and select `Terminal`. Now a list of available terminals can be displayed via the chevron button. Select `DDEV Web Container` here.

This will give you a shell in the DDEV web container. The command `ddev ssh` is executed in the background.

_Please note that this feature is only available in supporting IDEs, such as PhpStorm or IntelliJ IDEA Ultimate._

<img width="2208" alt="ddev-terminal zoom" src="https://user-images.githubusercontent.com/14262622/164778168-235d21ef-03e0-4d8f-8cf1-d17337e29c02.png">



***
Back to [Configuration](../wiki/Configuration) - Next [FAQ](../wiki/FAQ)
