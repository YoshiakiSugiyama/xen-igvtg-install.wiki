未解決事項
・OVMFファイルを用いたゲストのUEFIブートができていない
　http://gihyo.jp/admin/serial/01/ubuntu-recipe/0441?page=1
・QEMUの仮想マシンでUEFIブートを使う
　https://wiki.archlinux.jp/index.php/OVMF_%E3%81%AB%E3%82%88%E3%82%8B_PCI_%E3%83%91%E3%82%B9%E3%82%B9%E3%83%AB%E3%83%BC#QEMU_.E3.81.A7_libvirt_.E3.82.92.E4.BD.BF.E3.82.8F.E3.81.AA.E3.81.84
・Windowsを使用する際はすぐに高速スタートアップを外す
・「カタカナひらがな」「無変換」「メニュー」のキーが動かない
・さりげなくパーミッションに注意。libvirtなどは特にデフォルトが600でqcow2が作成されるのでログインするアカウントにより仮想マシン作成中に急に仮想ドライブ関係のエラーがrootでやっていても起きる。
・バージョン情報は以下から編集（git checkoutでgvt-stagingにすると最新カーネル参照にされてしまう模様。）
　https://github.com/intel/gvt-linux/blob/gvt-staging/Makefile
・これらの手順を踏まないときはapt-get install qemu-kvm bridge-utils virt-manager
・Linuxカーネル名に入っている「unsigned」はSecureBootの署名のこと。
・画面出力は「xrandr --output Virtual1 --mode 1920x1200」みたいな感じ
・apt-get install lxterminal lxsession lxde-commonは最後に行う
・ttyを切り替えた際、CUIの動作はKernel 4.17ではまだ安定していない。（GUIにすると安定している。）それでもバージョン更改ごとに安定した動作ができるようになってきている。
・Linuxインストールを繰り返しているうちにセキュアブートに引っ掛かり、署名が崩れることがある。この際はセキュアブートを切るなどするか、セキュアブートを修復するしかない

＊KVMGT+dma_buf+SPICEの組み合わせだと、ディスプレイが「汎用PnPモニタ」と表示されるようになる。SPICEのクライアント等をゲストに入れなくても映像＋音声をホストで再生できる。（QEMUがオーディオエミュレートに対応しておらず、gtkは映像がとてもなめらかだけど、音が聞けない。）＊

参考：http://engetu21.hatenablog.com/entry/2018/04/03/003642


このページは書きかけです。
  
  

# Local Displayが使えるiGVT-gが有効なKVMを構築する
XenGTのやり方を基に手順書書いてやってみた記録。
* Ubuntu 18.04.1 LTS、EncryptLVM環境、ホストはSecure Bootが有効なUEFIブート環境。
* Intel PTTによるTPM2.0は/dev/tpm0が「Operation Timed out」と表示されることがあるが、Discrete TPM 1.2が使えればそれを使うことで対応ができる。（Lenovo L560で確認）
* 基本的にはGVTg_Setup_Guide(https://github.com/intel/gvt-linux/wiki/GVTg_Setup_Guide) に従い、これにはGuideにはない、気を付けるべきことを主に記述しています。
* EFIで512MB、/bootで2GB（構築後1.2GBも消費したため）確保し、それ以外をVolumeGroupでまとめ、その中で64GBをホスト領域として暗号化を行い利用している環境で構築した。
* このiGVT-gをインストールする前に通常のapt-getなどでインストールできるKVMなどをインストールしてはならない。（KVMGTは特殊なQEMUを使用するため）
* PCIパススルーも問題なくできるが、vGPUと同時はSeaBIOSを利用するときに問題が発生することがある。OVMFも同様なところがあるため注意。
* GVT-gが有効（ブート時にi915.enable_gvt=1となっているとき）はメモリがおよそ512MB占有される。なお、これはLinuxのタスクマネージャーからは見えないことがある。
  


セキュリティ設定
------
ユーザのパーミッションの厳格化。
初期設定のパーミッションが 755 となっており、ホームディレクトリに対する他のユーザの権限が「読み込み」及び「実行」となっているため、これを回避する。
```
chmod 0750 /home/＜ユーザー名＞
sed -i "s/DIR_MODE=0755/DIR_MODE=0750/g" /etc/adduser.conf
```
  
  
Zero-day攻撃などでカーネルコンパイル中に入り込まれないようUFWを設定し、外部からログインされないようにする。
取り急ぎ、以下の設定で
```
apt-get update
apt-get upgrade
reboot	// マイクロコードのアップデートが存在した場合
apt-get install ufw
ufw default deny incoming
ufw enable
```
↓結果↓
```
  sudo ufw status verbose
  Status: active
  Logging: on (low)
  Default: deny (incoming), allow (outgoing), disabled (routed)
  New profiles: skip
```
  
  

必要最小限KVMとiGVT-gを稼働させるために必要な以下のものをインストールする
------
今回はKVMGTでLocal Display機能を有効にすることを前提、さらにはコンパイルのツールとしてclangを利用することを想定し、以下を先にインストール。
KVMGTが有効だとshutdown -h nowなどで電源が切れなくなるので、acpi-supportも別途インストール。（これを入れても長いが、まだ早いほう。）
LXDEなどのGUIは先に入れないとstartxを取られてしまう。openboxが先に入り設定されれば、ログオンをCUIで行うことができる。（CUIでは最小構成でインストールした際に後からLXDEなどのGUIログオンに変更され、その際にログオンができなくなることがある。）
```
apt install molly-guard pm-utils	// ホストでサスペンド（S3）を使う場合

apt install xorg openbox menu gconf2 xvfb	// 最小限のGUI
apt-get install clang kernel-package module-assistant acpi-support
```
# apt-cache depends build-essential
dependsでlibc6-dev, gcc, g++, make, dpkg-devが出てくる 。
# apt-cache depends kernel-package
dependsでbuild-essential,po-debconf,gettext,file,bc,binutils,kmod,xz-utils,xmlto,lzma,bzip2,dpkg-devが出てくる。また、apt-getで入れていたbuild-essentialを削除。
module-assistantの必要性は検討の必要→入れないでOSを起動すると安定しなかった。（gvt-stable-4.17。詳しい原因は不明。）
  
  
以下は公式にはないが、最小構成でインストールすると必要になるもの
```
apt-get install wget git bcc acpica-tools libncurses5-dev libaio-dev libyajl2 libyajl-dev libc6-dev-i386 libelf-dev
```
  
  
このガイドは/rootで作業を始めることを想定しているので、読み間違いなどを防ぐために、特にここから先は/rootで作業を始めることを勧める。
```
cd /root
```


IntelのLinuxファームウェアをダウンロードし入れる
  参考：(https://01.org/linuxgraphics/downloads/firmware)
* WindowsとEFIブート領域は共有、ほかは前述通りに/bootの領域とEncryptLVM領域を設定しKVMでない環境では起動できていたが、KVMGTのインストールでカーネルのバージョンが上がったときに最新のドライバが入ってこず、さらにドライバの署名を厳しく確認されたためかドライバを読み込むところでティアリングが起きて画面が荒れたりフリーズしたりで起動しなくなったため、i915のファームウェアを別途ダウンロードすることにした。（レッツノートSZ6でこの現象が発生、カーネル4.14で発生した。）

```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
cp ./linux-firmware/i915/*.bin /lib/firmware/i915
```


Intel (R) DPTFをダウンロードし入れる
  参考：(https://github.com/intel/dptf)
* 2018年9月30日現在、aptなどで「Intel (R) Dynamic Platform and Thermal Framework」のドライバーをインストールする方法が見つからず、これがないと「shutdown -h now」などを実行時にACPIレベルで電源が切れなかったり、レッツノートなどでは再起動すらできなかった。これらのエラーを調べるとINT3400の例外エラーで、これの対応のためにインストールする。
* Ubuntu 16.04.4まで。カーネルが新しくなるUbuntu 16.04.5/18.04ではリカバリーモードでもシャットダウンが掛かり起動しなくなる恐れがあるため入れないこと。これらの環境では入れなくても時間はかかるが電源操作はできる（acpi-supportは必要かもしれない？）
→Ubuntu16.04.4でもThinkPad L560は掛からなかったが、レッツノートSZ6が問題なかったのに掛かるようになってしまった。
```
apt-get install cmake libreadline6-dev
git clone https://github.com/intel/dptf.git
cd ./dptf/DPTF/Linux/build
cmake ..
make -j`nproc`
mkdir -p /usr/share/dptf/ufx64
cp ./x64/release/Dptf*.so /usr/share/dptf/ufx64
mkdir -p /etc/dptf
cd /root/dptf
cp ./ESIF/Packages/DSP/dsp.dv /etc/dptf
cd ./ESIF/Products/ESIF_UF/Linux
make
cp esif_ufd /usr/bin
cd /root/dptf/ESIF/Products/ESIF_CMP/Linux
make
cd /root/dptf/ESIF/Products/ESIF_WS/Linux
make
cp /root/dptf/ESIF/Products/ESIF_CMP/Linux/esif_cmp.so /usr/share/dptf/ufx64
cp /root/dptf/ESIF/Products/ESIF_WS/Linux/esif_ws.so /usr/share/dptf/ufx64
/usr/bin/esif_ufd
cp /root/dptf/ESIF/Packages/Installers/linux/dptf.service /lib/systemd/system
systemctl enable dptf.service
```
apt-cache dependsでbcにlibreadline6依存が見つかったため、削除
  
  
XenGTのときにWindowsを正常に動かすために要求されたもの。同じように使う模様。

```
apt-get install libx11-dev libglib2.0-dev pkg-config iproute2 bison flex rpm
```
apt-cache dependsでbccにbin86依存が見つかったため、削除
apt-cache dependsでbinutilsにkernel-package依存が見つかったため、削除
iaslはacpica-toolsに依存しており、これを入れると置き換えられてしまうため、削除
  
  
USB関係。

```
apt-get install libusb-dev libusbredirparser-dev libusb-1.0-0-dev
```
  
  
以下は公式でも要求されているもの。bridge-utilsはブリッジを制御するための brctl が入っている。
```
apt-get install libfdt-dev libpixman-1-dev libssl-dev vim socat libsdl1.2-dev libspice-server-dev autoconf libtool xtightvncviewer tightvncserver x11vnc uuid uuid-dev uuid-runtime uml-utilities bridge-utils python-dev liblzma-dev libc6-dev libegl1-mesa-dev libudev-dev
```
  
  
dma-buf用
```
apt-get install spice-client-gtk libgtk2.0-dev
```
  
  
gvt-stable-4.14リリースより追加、libgtk-3-devとlibsdl2-devはgvt-stable-4.17リリースより追加
```
apt-get install libepoxy-dev libdrm-dev libgbm-dev libgtk-3-dev libsdl2-dev
```
  
  

フラッシュメモリ等でデータをやりとりするときに、4GB以上のファイルを扱うためにexFATを使う場合は、以下もインストール（exFATはWindowsでも使え、便利なので。）
```
apt-get install exfat-fuse exfat-utils
```
  
  

/etc/initramfs-tools/modules にあるモジュールをロードする設定でKVMGTをロードするように記述（以下4行を最後に追記する）
```
kvmgt
xengt
vfio-iommu-type1
vfio-mdev
```


  
Host Environment Setup（Build Kernel Source）
------
```
git clone https://github.com/intel/gvt-linux.git
cd gvt-linux
git checkout gvt-stable-4.17
//git checkout gvt-staging
echo ""|make oldconfig
```
  
  
 .configを開いて、以下の項目を有効になっていることを確認する。なっていなかったら変更する。CONFIG_DRM_I915_GVT_XENGTについてはnot setのこと（gvt-stable-4.17では有効にすると安定しない症状があった。詳しい原因は不明。また、最初からすでに以下のようになるようになった。）
```
vim .config
```
```
CONFIG_DRM_I915_GVT=y
CONFIG_DRM_I915_GVT_KVMGT=m
CONFIG_VFIO_MDEV=m
CONFIG_VFIO_MDEV_DEVICE=m
```
  
  
また、KVMGTではQEMUでNVME関連のコンパイルがあり、NVMEデバイスが使えるように設定してあげる必要があった。その後、インストール。
```
sed -i "s/.*CONFIG_BLK_DEV_NVME.*/CONFIG_BLK_DEV_NVME=y/" .config
make -j4 && make modules_install && make install
```

Ubuntuを使っている場合、Debianカーネルパッケージを直接生成してインストールすることができます。（上記でmake installまで行っていれば不要。4.17では実行していない。→module-assistantをインストールしてから必要？→apt install kernel-packageが必要だった？→結局、インストールできないことには変わりなかった）
http://d.hatena.ne.jp/adsaria/20081104/1225766991
```
make -j4 deb-pkg
cd ..
dpkg -i linux-image-4.17.0+_4.17.0+-2_amd64.deb
```
  
  
以下、GRUB設定。
```
  132  cd /root
  133  vim grub-kvmgt.cfg
  136  cp /etc/grub.d/10_linux /etc/grub.d/09_linux_kvmgt
  137  sed -i "/top_level=true$/a . '/root/grub-kvmgt.cfg'" /etc/grub.d/09_linux_kvmgt
  138  update-grub
  139  reboot
```
  
  
 
grub-kvmgt.cfgの中身は以下の通り。drm.debug=0を入れないと別のコンソールを開いたときにi915のデバッグログがすごいことになる。
```
OS='KVMGT'
GRUB_CMDLINE_LINUX='iommu=1 msi=1 intel_iommu=on i915.enable_gvt=1 loglvl=all guest_loglvl=all log_buf_len=128M conring_size=4M kvm.ignore_msrs=1 drm.debug=0'
list='/boot/vmlinuz-4.17.0+'
```
  
  

音声について
------
オーディオはalsaとpulseaudioを使ったが、劣化が著しいためjackも検討中
参考（Jack）(https://www.linuxquestions.org/questions/linux-software-2/qemu-kvm-alsa-jack-850725/)
参考（PulseAudioとJackの比較）(https://pyocopon.sakura.ne.jp/linuxdtm/?p=83)
```
sudo apt install alsa pulseaudio
```


私のレッツノートの場合
------
バックライトがそのままでは動かないので、/usr/share/X11/xorg.conf.d/20-intel.confの作成。ファイルの中身は次の通り。
```
Section "Device"
        Identifier      "card0"
        Driver  "intel"
        Option  "Backlight"     "intel_backlight"
        BusID   "PCI:0:2:0"
EndSection
```
  
  
 
続いて、電源管理ツールとして（レッツノートの「Fn」+「F1」「F2」の組み合わせを動かすため）xfce4-power-manager、タスクマネージャとしてlxtask、UEFI起動のためにovmfを入れる。
```
apt-get install lxtask xfce4-power-manager
apt install ovmf
```

xfce4-power-manager-settingsで設定画面を開ける

Vmwareだとホイールパッド使えるのか！？
https://qiita.com/y_minowa/items/8032a80b02432db0f5c2
  


Host Environment Setup（Build Qemu）
------
```
git clone https://github.com/intel/igvtg-qemu
cd igvtg-qemu
git checkout stable-2.12.0
//git checkout qa/dma_buf
//git submodule update --init dtc
git submodule update --init roms/seabios
./configure --prefix=/usr \
        --enable-kvm \
        --disable-xen \
        --enable-debug-info \
        --enable-debug \
        --enable-sdl \
        --enable-vhost-net \
        --enable-spice \
        --disable-debug-tcg \
        --enable-opengl \
        --enable-gtk \
        --target-list=x86_64-softmmu
make -j4
cd roms/seabios
make -j4
cd -
make install
cp roms/seabios/out/bios.bin /usr/bin/bios.bin
```
★コンパイルしたKernelが4.20-rc1+であった際、memfd周り（dma_buf）に変更が加えられたが、これが原因でstable-2.12.0ではコンパイルエラーが起きた。今後stable-2.10.0以降を利用する際は注意。
  
  
 
Guest Setup
------
vfio-pciにてパススルーしたいデバイスがある場合
* GVTgのデバイス指定後にPCIパススルーするデバイスの情報を記述することで対応可能。逆にするとIOMMU番号が見つからないとエラーが出た。詳しい事情は不明。参考(http://mmi.hatenablog.com/entry/2018/03/27/015015)
  
  
  
  
最後
------
ネットワーク設定を行う（ネットワークインターフェイスに関してはnetworkctl -aなどで確認しておくこと。）
```
vim /etc/network/interfaces
/etc/init.d/networking restart
reboot
```
  
vim interfaces
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug enp0s31f6
iface enp0s31f6 inet manual
auto xenbr0
# If the hostOS is used to DHCP assignment, replace "manual" with "dhcp"
iface xenbr0 inet manual
bridge_ports enp0s31f6
```
  
  
libvirt関連
------
virt-manager（Virtual Machine Manager）を使う場合は入れておく。gnome-boxes（GNOME Boxes）の場合はご自身で調査願います。
```
apt-get install virt-manager
```



以下、実行できないとき。
gvt-stable-4.14では「Failed to lock byte 100」などと表示され、ディスク周りのエミュレートが動かず、仮想マシンを起動できない。→コンパイルミス。git checkoutする際にgvt-stagingを選んだことによる最新カーネルとQEMUのバージョンの互換性の問題であった。
  

QEMUプロセスを実行するアカウントに対し制限が入っていることがあるので、以下2か所のコメントアウトを外す。
/etc/libvirt/qemu.conf
```
# user = "root"
user = "root"
```
```
# group = "root"
group = "root"
```


libvirtを使う際にSPICEがipv6が有効になっていることで設定できないことがあるので、以下を編集（nc -6 -l 127.0.0.1 5900とかやってるみたい？）
以下のコメントを解除
/etc/gai.conf
```
# precedence ::ffff:0:0/96 100
precedence ::ffff:0:0/96 100
```

実行できないとき　ここまで


次のファイルに以下を追記。
/etc/sysctl.conf
```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```
sysctl -pで変更が反映されたかはip aでinet6が消えていればOK。
消えていなかったら再起動してみる。

起動するときはrootで、さらに最後に&をつける
```
sudo virt-manager &
```

