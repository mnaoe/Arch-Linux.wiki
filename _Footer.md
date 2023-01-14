Google Chromeをインストール

Google ChromeはAURにあるので、yayを使ってインストール。

まだyayをインストールしてない方は [こちら](https://b.fugenjikko.com/archlinux/arch-linux-yay-install)
Google Chrome

$ yay -S google-chrome

[archlinuxで、braveのインストール（覚え書き）。](http://fedoranize.seesaa.net/article/483987945.html)
$ git clone https://aur.archlinux.org/snapd.git
$ cd snapd
$ makepkg -si
$ sudo systemctl enable --now snapd.socket
$ sudo ln -s /var/lib/snapd/snap /snap
$ sudo snap install brave

上記がいちばん手っ取り早い方法と思います、
つまり、snapdを使って、braveを
インストールするのが、です。
flatpakにbraveは、ありませんでした。
ソフトの質から云えば、
pacmanで入れられて然るべきと思います。

frefoxで音が出ているのに、braveで音が出ませんでした。
$ sudo pacman -S pulseaudio pavucontrol
$ sudo reboot
で、音が出ました。

yayは、大物インストールには向かないのかも。
ホストがarchbangの、仮想環境：
qemu-kvm / virt-manager上に
ある、ゲストのarchbangで、
braveを試しました。問題ないです。
qemu-kvm / virt-managerの場合、
動画再生の質は、ホストでの再生と同等です。