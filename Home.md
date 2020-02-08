debian9上でコンパイルした。

参照: https://wiki.videolan.org/AndroidCompile/

### 上記以外のTips

#### コンパイル時に必要なツール類: 
`
apt install gettext bison meson nasm 
`

#### AndroidSDKのライセンス承諾を一括で行う方法: 
`
sdkmanager --licenses
`
<BR><BR> 
 
`
./compile.sh -l --release -a all
`

libvlc-all-3.1.x.aarが作成される。

