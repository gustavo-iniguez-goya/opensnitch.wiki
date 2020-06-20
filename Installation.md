### Installation using DEB packages

**Note:**
This packages are provided to you in the aim of being useful and ease the installation. They have some no-no's (like calling pip on post install scripts), so don't expect it to be bug free or lintian errors/warnings free.

**tl;dr**

> $ sudo dpkg -i opensnitch*.deb python-opensnitch-ui*.deb; sudo apt -f install

* On Ubuntu you may need to add _universe_ repositories.


You can download them from the [release](https://github.com/gustavo-iniguez-goya/opensnitch/releases) section.

**These packages have been (briefly) tested on:**
 * Daemon (v1.0.0-rc5):
   - RedHat Enterprise >= 7.0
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
   - Gnome-Shell (NOTE: on >= 3.30 [and maybe others] there's no systray icon)
   - Xfce

Note: You can install the UI from the sources, using pip3, and it'll work in some more distributions. Not in Fedora <= 29 due to lack of PyQt5 libraries.


***