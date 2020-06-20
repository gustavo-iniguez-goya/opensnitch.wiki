### Installation using DEB packages

**tl;dr**

> $ sudo dpkg -i opensnitch*.deb python-opensnitch-ui*.deb; sudo apt -f install

* On Ubuntu you may need to add _universe_ repositories.


Deb packages will be generated and uploaded with almost each release, to ease the installation process.

You can download them from the [release](https://github.com/gustavo-iniguez-goya/opensnitch/releases) section.

**These packages have been (briefly) tested on:**
 * Daemon (v1.0.0-rc5):
   - Debian >= 8
   - LinuxMint >= 18
   - Ubuntu >= 16 (works also on 14.04, but it lacks upstart service file. **dpkg must be at least .1.17.x**)
 * UI (v1.0.0-rc4):
   - Debian >= 9
   - Ubuntu >= 16.x
   - LinuxMint >= 18 (If you have troubles installing it on LinuxMint, see: [#16](https://github.com/gustavo-iniguez-goya/opensnitch/issues/16) or `apt-get install g++ python3-dev python3-wheel`)

 * Window Managers:
   - Cinnamon
   - KDE
   - gnome-shell (NOTE: on >= 3.30 [and maybe others] there's no systray icon)

Note: You can install the UI from the sources, using pip3, and it'll work in some more distributions. Not in Fedora <= 29 due to lack of PyQt5 libraries.


***