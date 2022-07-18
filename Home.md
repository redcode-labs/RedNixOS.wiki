<h1 align="center"> RedNixOS </h1> <div align="center"> 
<br>

![screenshot](https://user-images.githubusercontent.com/30440603/179606723-7b25d136-8bf9-4726-88ad-3410c7f7702c.png)
<br>NixOS 'distro' for security enthusiasts</a><br> </div>

## What is this project?
RedNixOS aims to be a Kali-like Linux distribution built around NixOS, tailored for security researchers, pen-testers, red teamers and infosec enthusiasts.

## Features
Simply put, this project is a pre-made NixOS config. Therefore, it's merely required to build the `.iso` file yourself. Furthermore, RedNixOS includes large amounts preinstalled software, as defined in `packages.nix` file, which you can accommodate to your needs.

By default, RedNixOS uses the Zen kernel, which might achieve better performance. Additionally, certain networking and security features are enabled, such as:
- `sudo` only for the `wheel` group
- AppArmor
- `lockKernelModules`
- a firewall with straightforward default configuration
