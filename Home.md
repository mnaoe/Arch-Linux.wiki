Welcome to the Arch-Linux wiki!


AURヘルパー「yay」のインストール

cd ~/
pacman -S git
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd ../
rm -r yay


GUI環境の構築
Xorgのインストール

yay -S xorg-server  xorg-xinit

LightDMのインストール

yay -S lightdm lightdm-gtk-greeter
sudo systemctl enable graphical.target
sudo systemctl enable lightdm



デスクトップ環境のインストール

Xfce4本体やメニュー、通知プラグインなどがインストールされます。
Bluetooth関連は後ほどインストールします。

yay -S xfce4  xfce4-whiskermenu-plugin xfce4-notifyd

ここで一回再起動してGUIで起動してください。
テーマ、アイコン、カーソルのインストール

みんな大好きNumixセットをインストールします。

yay -S numix-cursor-theme numix-circle-icon-theme-git numix-themes-blue-git
xfconf-query -c xfwm4 -p /general/theme -s "Numix-Blue"
xfconf-query -c xsettings -p /Net/ThemeName -s "Numix-Blue"
xfconf-query -c xsettings -p /Net/IconThemeName -s "Numix-Circle"


日本語化

UIを日本語化しないと日本語入力できません。なぜでしょうかね。謎です。

echo "LANG=ja_JP.UTF-8" > /etc/locale.conf

日本語入力

yay -S fcitx-im fcitx-configtool fcitx-mozc
echo -e "export GTK_IM_MODULE=fcitx\nexport QT_IM_MODULE=fcitx\nexport XMODIFIERS=@im=fcitx" >> ~/.xprofile

設定をGUIで開いて英語キーボードを削除し日本語キーボードを追加してください。

fcitx-configtool

その後、再起動すれば設定完了です。