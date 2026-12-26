# GRUB2 Display

![bash](https://img.shields.io/badge/Bash_Shell-Chartreuse?logo=gnubash&logoColor=white)
![fedora](https://img.shields.io/badge/Fedora-43%2B-dodgerblue)
![grub](https://img.shields.io/badge/GRUB-2.12-mintcream)
![gpl](https://img.shields.io/badge/License-GPLv3-crimson)

This script customizes and updates some GRUB2 boot menu display options.

## Tested distros

| Distro | GRUB | Test |
| :---: | :---: | :---: |
| Fedora 45 | 2.12 | :white_check_mark: |
| Fedora 44 | 2.12 | :white_check_mark: |
| Fedora 43 | 2.12 | :white_check_mark: |
| Debian 13 | 2.9 | ❎ |

### Notes
 
- **Debian 13**: Incompatibility with *menu_auto_hide* option because it doesn't exits.

## Configurations

### Screen resolution

Sometimes GRUB2 don't detects automatically the screen resolution, so everytime the system gets wiped out, this options has to be added and changed into the GRUB2 file configuration.

This script adds and changes these parts.

| Option | Description |
| :---: | :---: |
| GRUB_TERMINAL_OUTPUT="gfxterm" | Changes the option from **console** to **gfxterm** |
| GRUB_GFXMODE=auto | Adds this option to detect automatically screen resolution |

### os-prober

If there are other OS in another hard drive, GRUB2 automatically detects it and adds it into the menu, but selecting them sometimes doesn't work, so this script adds the option to disable it, so makes the menu more cleaner.

This script adds and changes this part.

| Option | Description |
| :---: | :---: |
| GRUB_DISABLE_OS_PROBER=true | Disables os-prober completely |

### menu_auto_hide

This GRUB enviromental variable causes GRUB to don't appear when rebooting, it directly boots the most recent kernel normally. This option unsets the variable, so GRUB always shows up when booting in every case.

> [!WARNING]
> This is a command and doesn't exits in some distributions like **Debian**.
> 
> This option never executes when selecting all options, it has to be selected with others in [Options](#options) section.

| Option | Description |
| :---: | :---: |
| grub2-editenv - unset menu_auto_hide | Unsets menu_auto_hide variable |

## Usage

To run the Bash script, simply run the following command.

> [!CAUTION]
> This script must run with **sudo**, check the script before doing anything.
>
> **I'm not responsible if your PC doesn't boot never again** 😥😥😖😖

```bash
bash display.sh
```

### Options

You can use the script with this command structure.

```bash
bash display.sh [options...] [value]
```

Here is the list of options you can use, for more detail, you can read the [Overview](#overview) section.

#### List of options

| Simple | Complete | Description |
| :---: | :---: | :---: |
| `-c` | `--configuration-file` | Input a custom path for GRUB2 configuration file |
| `-t` | `--terminal-output` | Changes *GRUB_TERMINAL_OUTPUT* option from **console** to **gfxterm** |
| `-g` | `--gfxmode` | Adds the *GRUB_GFXMODE* option with **auto** value |
| `-o` | `--os-prober` | Adds the *GRUB_DISABLE_OS_PROBER* option with **true** value |
| `-m` | `--menu-auto-hide` | Unsets the *menu_auto_hide* |

## License

This project is licensed under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for details.
