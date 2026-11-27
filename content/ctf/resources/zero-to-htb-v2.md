+++
title = "Zero to HTB v2: Kali in a Container on Hyprland"
date = "2026-11-27T00:00:00-05:00"
tags = ["htb", "setup", "kali", "docker", "hyprland", "arch", "workflow", "tools"]
description = "I stopped booting a Kali VM. Kali now runs in a Docker container on my Arch and Hyprland desktop, and its apps open as normal windows with a red border."
draft = false
+++

In [Zero to HTB](/ctf/resources/zero-to-htb/) I ran Kali as a VM. It worked, but every session started the same way: boot the VM, log in, go fullscreen, fix the resolution, and juggle windows between two systems. I got tired of it.

Now Kali runs in a container on my Arch desktop. Kali apps open as normal windows next to my Arch apps. There is nothing to boot.

![Kali and Arch side by side on the same Hyprland desktop](/images/posts/zero-to-htb-v2/kali-and-arch-desktop.png)

Top left is a Kali terminal. Top right is Arch. Same desktop, same keyboard, same monitors. The windows with the red border are Kali. The purple ones are Arch.

## How It Works

Kali runs as a Docker container. A container shares the host kernel, so it starts in about a second and uses almost no memory when idle. Run `fastfetch` in the Kali terminal and you can see it: the OS says Kali, but the kernel says `arch`.

The container gets access to my Wayland, audio, and GPU sockets. That is what lets Kali apps like Burp, Wireshark, and Firefox draw straight onto my Hyprland desktop at full resolution, on either monitor.

It does not get access to the rest of my system. Kali only sees its own home folder, has its own network, and its root is not root on Arch.

## Red Means Kali

The same tool can exist on both systems. Burp on Arch and Burp on Kali look identical, and so does Wireshark. I needed a way to tell them apart at a glance.

Hyprland checks every new window. If the process behind it lives inside the Kali container, the window gets tagged and drawn with a red border. Everything else stays purple.

![Kali Wireshark and Arch Wireshark in the app launcher](/images/posts/zero-to-htb-v2/wireshark-kali-vs-arch.png)

The app launcher does the same thing. Kali apps are labeled "(Kali)" so I always know which one I am opening.

## Daily Use

- `Super+X` opens a Kali terminal.
- `Super+Shift+X` opens Kali Firefox.
- `kali` gives me a Kali shell in any terminal.
- `kali run <app>` opens any Kali app as a window.
- `kali status` shows if the container is running.

The container does not start at boot. It starts the first time I press `Super+X` and stays out of the way until then.

## HTB VPN

The VPN runs inside Kali only. My Arch network never touches the lab.

I drop my `.ovpn` file in the `htb` folder and run one command in the Kali terminal:

```bash
htb-vpn
```

`htb-vpn status` shows my lab IP and `htb-vpn down` disconnects. It never connects on its own, not even after a reboot. I connect when I need it.

Kali Firefox goes through the same VPN, so lab web apps load right in the browser with no extra setup.

## A Home Folder I Can See From Arch

Kali's home folder lives inside my Arch home folder as `~/kali-home`. Anything I save in Kali shows up on Arch, and anything I drop there from Arch shows up in Kali.

This was the part I cared about most. My notes, loot, and scan output are never trapped inside a VM disk. I can rebuild or even delete the container and my work stays put. Backups are just a normal folder copy.

## Tools and Wordlists

It is a full Kali install, so everything is where it always is:

- Wordlists are in `/usr/share/wordlists/`. `rockyou.txt` comes already unzipped, and SecLists is linked there too.
- nmap, ffuf, gobuster, feroxbuster, Burp, Metasploit, impacket, netexec, evil-winrm, hashcat, john, and the rest are all on the path.
- linPEAS and winPEAS are in `/usr/share/peass/`.

`sudo` asks for a password, same as Arch. It was passwordless at first, but I wanted it to feel like a normal system.

## What Did Not Change

The workflow from the [first post](/ctf/resources/zero-to-htb/) is the same: the folder structure, the notes, CherryTree, and the methodology. The only thing that changed is where Kali lives.

## The Tradeoff

A container is not as isolated as a VM. It shares the kernel with my host, so a kernel bug could let something break out. For HTB boxes and normal CTF work that is fine. For real malware samples, I still keep my Kali VM around.

Container for daily work, VM for anything I do not trust. Best of both.
