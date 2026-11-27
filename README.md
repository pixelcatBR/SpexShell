SPEX Shell

A standalone shell for Linux.

SPEX Shell is an independent shell environment designed to work alongside different Linux desktop environments and window managers.

The goal is to provide its own shell experience without forcing users to adopt a specific desktop environment, compositor or Linux distribution.

Features

- Standalone: SPEX Shell operates independently of the desktop environment.
- Desktop independent: Designed to coexist with Hyprland, Openbox and other window managers.
- CLI-oriented: Native system tools prioritize command-line interfaces.
- External applications: Graphical applications can be used independently of SPEX Shell.
- Theme configuration: Themes can be managed using the separate "spex-theme" utility.

Installation

SPEX Shell is designed to be installed as a system-level program.

The planned installation directory is:

/Bin

After installation, SPEX Shell can be launched using:

spexshell

Installation instructions and dependencies will be documented as the project develops.

Theme Configuration

SPEX Shell has a separate theme configuration utility:

spex-theme

This allows theme configuration without making the shell itself responsible for managing every graphical setting.

Compatibility

SPEX Shell is not tied to a particular Linux distribution or window manager.

It is designed to coexist with environments such as:

- Hyprland
- Openbox
- Other X11-based environments

The current implementation uses PyQt5 and Xorg.

Philosophy

SPEX Shell follows a simple idea:

Your desktop, your environment, your choice.

Rather than replacing the user's entire desktop setup, SPEX Shell aims to provide an independent environment that can integrate into different Linux configurations.

Project Status

SPEX Shell is currently under development.

Features, compatibility and installation procedures may change as development progresses.

License

[Add license information here.]
