Google Chromeをインストール

Google ChromeはAURにあるので、yayを使ってインストール。
まだyayをインストールしてない方は [こちら](https://b.fugenjikko.com/archlinux/arch-linux-yay-install)
Google Chrome

$ yay -S google-chrome

Using Yay


BRAVE Install
Step 1: Install required dependencies/packages on the system.
$ sudo pacman -S --needed base-devel git

Step 2: Install yay by running the following set of commands.
$ git clone https://aur.archlinux.org/yay-git.git
$ cd yay-git
$ makepkg -sri

Step 3: Verify if Yay has been installed correctly by performing a version check.
$ yay --version

Step 4: Install the latest version of the brave by executing the following command:
$ yay -S brave-bin

Step 5: Verify the installation by performing a version check
$ brave --version