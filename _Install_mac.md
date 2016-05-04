## GoMADScan on Mac from the beginning

###Requirement
* <b>Homebrew</b> a software application to manage packages shown as below
 * <b>Go language</b>
 * An environment for Go programming language
 * <b>Git</b>
 * To easily download a library developed on github (here)
 * <b>Pkgconfig</b>
 * to manage libraries on Mac OS X (required for go-gtk)
 * <b>gtk+</b>
 * A toolkit for GUI (Graphical User Interface)
* <b>go-gtk</b>
 * GUI library in Go language
* <b>GoMADScan</b>
 * This software

#### <u>1 Run Terminal</u>
* Application -> Utility -> Terminal
* Or click an icon of magnifying glass at the top right of the screen, and search "Terminal" on Spotlight.

#### <u>2 Install Homebrew</u>
* Copy & paste the commands shown below into Terminal, then run it by typing an \<enter\> button.
* If your password is required, please type it although it does not appear in the screen.
* Although you can use Macports instead of Homebrew, it is better to use either of them.

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  
brew doctor
brew update
```


* [If an error occurs at the 1st line](#Error1)
* Please download a developer tool of Xcode when required.
 * For OS X v10.6 or before, you may need to install "Xcode" from App store.
 * Xcode requires a large size of disk space (more than several GB in usual).
* [If "brew doctor" outputs Warning](#Error2)

#### <u>3-6 Install applications and GoMADScan at once</u>

```
curl -fsSL https://raw.githubusercontent.com/carushi/GoMADScan/master/install/install_mac.sh | sh
~/go/bin/GoMADScan
```
If you have an error massage as below, first run "brew unlink xx" and retry above commands.

```
Error: xx already installed
To install this version, first `brew unlink xx`
```

If GoMADScan cannot run due to any error, proceed 3-6th process as follows.

--

#### <u>3 Install applications using Homebrew</u>

```
brew install git
brew install go
brew install pkgconfig
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
brew install gtk+
brew install gtksourceview #only required for complete compilation of go-gtk
```

* [If an error occurs](#Error3)

#### <u>4 Set up Go language</u>　

* Set up GOPATH, which is the destination of libraries downloaded by "go get" command.
```
mkdir ~/go
export GOPATH=~/go
```

#### <u>5 Install GoMADScan</u>

```
go get github.com/carushi/GoMADScan
```

* [If an error occurs](#Error4)

#### <u>6 Run GoMADScan</u>

```
~/go/bin/GoMADScan
```
Or find an executable file "GoMADScan".

---

#### Reinstall a newer GoMADScan

```
export GOPATH=~/go
rm -rf ~/go/src/github.com/carushi/GoMADScan
go get github.com/carushi/GoMADScan
```
A newer GoMADScan will be installed at the same location.
At the same time, files in data folder of GoMADScan will be initialized.

---

<h>
####<a name="Error1">Error handling (Install homebrew)</a>
If you have a message as below

```
This script requires the user xxxx to be an Administrator. If this sucks for you then you can install Homebrew in your home directory or however you please; please refer to our homepage. If you still want to use this script set your user to be an Administrator in System Preferences or `su' to a non-root user with Administrator privileges.
```

Please make sure your user account is Admin, checking at "Users&Groups" in System Preferences（Refer [here](http://stackoverflow.com/questions/11043394/use-su-in-shell-script) to change Admin setting).



####<a name="Error2">Error handling (brew doctor)</a>

* Warnings appeared after "brew doctor" indicate the names of software applications which could be overwritten by Homebrew. If you would like to keep them as they are, move anywhere else. Homebrew can also reinstall them.

* If Homebrew throws an error message such as "Warning: /usr/local/ isn't writable. ..."

```
sudo chown -R $USER /usr/local/
```
Type the above command (/usr/local/ should be the directory name in the warning) and your password.
This proccess will give USER a permission to access the target directory, then Homebrew can store installed files there.

####<a name="Error3">Error handling (brew install)</a>

* At the case a library x was not installed (or a message such as "Installed" did not appear) although you run a command "brew install x", run a command below

```
rm -rf /usr/local/.git
```
and rerun brew install command.
"rm" is the command to remove files and please be careful not to mistype it.

* If there is any software application installed already not by Homebrew,
```
$ brew unlink xx
$ brew install xx
```
Type above commands, then you can preferentially use one which was installed by Homebrew.

####<a name="Error4">Error handling (go get)</a>
* If an error occurs at the process of installing go-gtk in "go get" command,

```
$ cd $GOPATH/src/github.com/mattn/go-gtk
$ make
$ go get github.com/carushi/GoMADScan
```
Type above commands.

* If it still fails,

```
$ cd $GOPATH/src/github.com/mattn/
$ rm -rf go-gtk
$ git clone https://github.com/mattn/go-gtk
$ cd go-gtk
$ rm .gitmodules
$ make
$ go get github.com/carushi/GoMADScan
```
"rm" is the command to remove files and please be careful not to mistype it.

* If it still fails,

```
$ cd $GOPATH/src/github.com/mattn/
$ rm -rf go-gtk
$ git clone https://github.com/mattn/go-gtk
$ cd go-gtk
$ echo "[submodule \"docs\"]
	path = docs
	url = https://github.com/mattn/go-gtk.git
	branch = gh-pages" > .gitmodules
↑Paste these 4 lines at once.
$ git submodule update --init --recursive
$ git submodule sync
$ make
$ go get github.com/carushi/GoMADScan
```

If you still have an error, please contact the developer (email: "kawaguchi - rs {at} cb.k.u-tokyo.ac.jp").