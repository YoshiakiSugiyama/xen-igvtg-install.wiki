# EncryptLVM環境でiGVT-gが有効なXenを構築する
Ubuntu 16.04.5 LTSのEncryptLVM環境を先に構築したうえでインストールを実施した。
* できるだけ/rootでやることを勧める
* /bootはそれなりに必要になることがあるが（特にDebianで発生）、UEFIインストールをデフォルト設定で行えば問題なかった（Ubuntu）。/bootは768MB以上を推奨（デフォルトで480MBのときに足りないとエラーが出た）。全体としてハードディスクは40GB以上は最低でもiGVT-gのXenを動かすまで必要。
* このiGVT-gをインストールする前に通常のapt-getなどでインストールできるXenなどをインストールしてはならない。（XenGTは特殊なQEMUを使用するため）
* 最小構成で日本語指定してDebianをインストールすると文字化けが起きやすいので最初からen-US.utf8でインストールして問題がなければ、それで行ったほうが良い。
* ビデオメモリの環境がBIOSにより左右されやすいので、動的割り当てができるようUEFIブートをする環境でインストールする。（要確認）
* 最初に整合性を取るためにapt-get updateとapt-get upgradeを行うこと。（原因調査が大変。）

必要最小限XenとiGVT-gを稼働させるために必要な以下のものをインストールする
------

### 以下は公式にはないが、最小構成でインストールすると必要になるもの

```
apt-get install wget git make gcc bc bcc dpkg-dev gettext acpica-tools libncurses5-dev libaio-dev libyajl2 libyajl-dev libc6-dev-i386 seabios libelf-dev
```

### Windows10が安定しないので入れた（すべてigvtg-xenのREADME.MDにある、Xenが要求しているもの）

```
apt-get install binutils libx11-dev libglib2.0-dev pkg-config iproute bison flex rpm bin86 iasl
```

### 以下は公式でも要求されているもの
```
apt-get install libfdt-dev libpixman-1-dev libssl-dev vim socat libsdl1.2-dev libspice-server-dev autoconf libtool xtightvncviewer tightvncserver x11vnc uuid uuid-dev uuid-runtime uml-utilities bridge-utils python-dev liblzma-dev libc6-dev libegl1-mesa-dev libudev-dev
```

### gvt-stable-4.14リリースより追加
```
apt-get install libepoxy-dev libdrm-dev libgbm-dev
```

フラッシュメモリ等でデータをやりとりするときに、4GB以上のファイルを扱うためにexFATを使う場合は、以下もインストール（exFATはWindowsでも使えるので便利なので。）
------
```
apt-get install exfat-fuse exfat-utils
```

