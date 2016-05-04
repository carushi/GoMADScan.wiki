##Macで0からGoMADScan

###必要なもの
* <b>Homebrew</b> パッケージ管理ソフトウェア
 * 今回はHomebrewを利用して以下のソフトウェアをダウンロードします。
 * <b>Go language</b>
 * プログラミング言語環境
 * <b>Git</b>
 * github（ここ）にあるライブラリを簡単にダウンロードするために必要
 * <b>Pkgconfig</b>
 * Mac OS Xでのライブラリ管理ソフトウェア（go-gtkに必要）
 * <b>gtk+</b>
 * GUI(Graphical User Interface)用ツールキット
* <b>go-gtk</b>
 * Go言語ベースのGUIライブラリ
* <b>GoMADScan</b>
 * このソフトウェア

#### <u>1 ターミナル起動</u>
* Application -> Utility -> Terminal
* もしくは右上の虫眼鏡マークをクリックして、Spotlightから「ターミナル」で検索して起動します。

#### <u>2 Homebrew インストール</u>
* ターミナルに以下のコマンドを <b>コピー＆ペースト</b>（一行ずつやると失敗しづらい）し<b>エンター</b>を押して実行していきます。
* Macportsという管理ソフトウェアもありそちらを使っても構いませんが、併用するのはあまり好ましくないのでどちらかに揃えてください。
* パスワードを求められた際にはアカウントのパスワードを入力してください。（ただし入力中のパスワードは画面には表示されません）

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  
brew doctor
brew update
```



* [もし一行目でエラーが発生したら](#Error1)
* 途中でXcodeのdeveloper toolのインストールが求められたら、OKしてインストールしてください
 * OS X v10.6 (Snow Leopard)以前の場合、App storeからXcodeをインストールが必要となることがあります。
 * サイズの大きい（数GB以上）アプリなのでご注意ください。
* [もしbrew doctorでWarningが出たら](#Error2)

#### <u>3-5 必要なソフトウェアをまとめてインストール</u>

```
curl -fsSL https://raw.githubusercontent.com/carushi/GoMADScan/master/install/install_mac.sh | sh
```
このプロセスが成功した場合には6に飛んで、GoMADScanを起動してください。
このプロセスでエラーが発生した場合には、以下の3,4,5を参考に進めてください。

#### <u>3 Homebrewを使って必要なソフトウェアのインストール</u>

```
brew install git
brew install go
brew install pkgconfig
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
brew install gtk+
brew install gtksourceview #go-gtkが完全にコンパイルされないだけなのでなくてもよい
```

* [もしエラーが発生したら](#Error3)

#### <u>4 Go言語の設定</u>　

* GOPATHという、go getコマンドによってダウンロードしたライブラリが入る先を設定します。
```
mkdir ~/go
export GOPATH=~/go
```

#### <u>5 GoMADScanのインストール</u>

```
go get github.com/carushi/GoMADScan
```

* [もしエラーが発生したら](#Error4)

#### <u>6 GoMADScanの実行</u>

```
~/go/bin/GoMADScan
```
もしくはGoMADScanという名前の実行ファイルをファインダーから検索してダブルクリックしてください。

#### GoMADScanの再インストール
新しいバージョンのGoMADScanを再びインストールする場合には
```
export GOPATH=~/go
rm -rf ~/go/src/github.com/carushi/GoMADScan
go get github.com/carushi/GoMADScan
```
と入力してください。古いものが消去されて、新しいバージョンが入ります。

その際dataフォルダーに入っていたファイルも消えてしまいますのでご注意ください。

---


<h>
####<a name="Error1">エラー対処（homebrew インストール）</a>
以下のようなメッセージが出たら

```
This script requires the user xxxx to be an Administrator. If this sucks for you then you can install Homebrew in your home directory or however you please; please refer to our homepage. If you still want to use this script set your user to be an Administrator in System Preferences or `su' to a non-root user with Administrator privileges.
```

システム環境設定からUsers&Groupsをクリックして、自分自身がAdminになっていることを確認してください。（[これ](http://stackoverflow.com/questions/11043394/use-su-in-shell-script)
を参考に自分自身をAdminにしてください。）


####<a name="Error2">エラー対処（brew doctor）</a>

* brew doctorのあとに出るWarningは、Homebrewが入れるソフトウェアによって書き換えられてしまう可能性のあるソフトウェアが表示されます。問題がある場合はどこかに移動させておくか、homebrewで再インストールしましょう。

* もし"Warning: /usr/local/ isn't writable. ..."などのエラーメッセージがでたら

```
sudo chown -R $USER /usr/local/
```
とWarning内のディレクトリ（この場合/usr/local）を入力して、パスワードを入力してください。
これによりUSERに対象のディレクトリへのアクセス許可が与えられるので、brewがインストールしたファイルなどを収納することができます。

####<a name="Error3">エラー対処（brew install）</a>

* brew install xxのコマンドを入力したのにインストールされなかった（Installedなどのメッセージが出なかった）場合
```
rm -rf /usr/local/.git
```
と入力してから再度brew installを入力してみてください。
rmはファイルを消すコマンドですので、打ち間違いがないか十分に確認してから実行してください。

* Homebrew以外の手段によって既にインストールされているソフトウェアがあった場合
```
brew unlink xx
brew install xx
```
と入力することで、Homebrewによってインストールされたものを優先的に使うことができます。

####<a name="Error4">エラー対処（go get）</a>
* go getコマンドがgo-gtkのダウンロードでエラーを出した場合

```
cd $GOPATH/src/github.com/mattn/go-gtk
make
go get github.com/carushi/GoMADScan
```

* さらにうまくいかない場合

```
cd $GOPATH/src/github.com/mattn/
rm -rf go-gtk
git clone https://github.com/mattn/go-gtk
cd go-gtk
rm .gitmodules
make
go get github.com/carushi/GoMADScan
```
rmはファイルを消すコマンドですので、打ち間違いがないか十分に確認してから実行してください。

* さらにうまくいかない場合

```
cd $GOPATH/src/github.com/mattn/
rm -rf go-gtk
git clone https://github.com/mattn/go-gtk
cd go-gtk
echo "[submodule \"docs\"]
	path = docs
	url = https://github.com/mattn/go-gtk.git
	branch = gh-pages" > .gitmodules
↑４行同時に貼付ける
git submodule update --init --recursive
git submodule sync
make
go get github.com/carushi/GoMADScan
```

これらのコマンドを実行してもインストールがうまくいかない場合は
kawaguchi - rs {at} cb.k.u-tokyo.ac.jpまでご連絡ください。
また現れたエラーメッセージでウェブ検索をしてみると、対応策が見つかることがあります。