# **GetArch - Autoinstall Bash script for Arch Linux**
###    GetArch is an autoinstallation script built in bash. It format and partition the selected disk
###    and installs the operating system

# ATTENTION - SWAP DOESN'T WORK WELL WITH EFI, I'M TRYING TO RESOLVE IT, WHEN YOU CHOOSE EFI AND SWAP, THE EFI EATS ~513 MiB OF SWAP. IF YOU'RE READING THIS, THE PROBLEM PERSISTS.

# ATTENTION - SWAP DOESN'T WORK WELL WITH EFI, I'M TRYING TO RESOLVE IT, WHEN YOU CHOOSE EFI AND SWAP, THE EFI EATS ~513 MiB OF SWAP. IF YOU'RE READING THIS, THE PROBLEM PERSISTS.

## Features:
    EFI
    SWAP

## Future Features:
	Disk Encryption
    Separate Home partition

## Installation:
    Install git inside the live environment of arch and
    clone the repository with: git clone https://github.com/lawlietazucar-dev/GetArch.git

## Usage and Examples (you also can see it executing: ./getarch --help):
    -d --device <device> || example: --device sda
    -e --efi || for efi installation
    -s --swap <number (MiB)> || example: --swap 1024

## Requirements:
    Operating System

## License:
    GNU Public License - 3.0 (GPL-3.0)

## Credits or contact:
    Me - lawlietazucar@gmail.com
