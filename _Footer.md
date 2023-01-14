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
megasync-x86_64.pkg.tar.zst

MEGAsyncをDownloadして、解凍しInstallする。
megasync-x86_64.pkg.tar.zst
archlinuxのpacmanでダウンロードしたローカルパッケージファイルpkg.tar.zstファイルをインストールする際のpacmanコマンドの備忘録。

方法
圧縮形式が異なるだけのため、インストールのコマンドはpkg.tar.xzと同様。
sudo pacman -U xxxx.pkg.tar.zst
COPY
但し、システムが長らくアップデートされていない場合など、ツールやライブラリ、pacmanのキーリングが古くなっていることによりインストールできない場合もあります。



DropBox Install　　　　：DropBox　AURのクローン作成
  $ sudo pacman -Sy
　$ sudo pacman -S git
  $ cd ダウンロード
  $ ls
  $ git clone https://aur.archlinux.org/dropbox.git 
  $ ls　　：Dropbox　ホルダーの確認
  $ cd dropbox
  $ makepkg -s　　　:make不可の場合
  $ ls     :pkg ファイルの確認　　　以下のように鍵をインポートすることで解消した。
　　　　　　　　　　　　　　　　　　　　$ gpg --keyserver keys.gnupg.net --recv-key FC918B335044912E
  $ sudo pacman -U dropbox-163.4.5456-1-x86_64.pkg.tar.zst


  $ makepkg -s
  $ makepkg --syncdeps   :   makepkgを利用できるようinstall
   $  makepkg -c
    $ makepkg --syncdeps

再度次を入力実行
  $ makepkg -s


　

