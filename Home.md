debian9上でコンパイルした。

参照: https://wiki.videolan.org/AndroidCompile/

### 上記以外のTips

#### msgfmt, bisonが必要: 
`
apt install gettext bison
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

