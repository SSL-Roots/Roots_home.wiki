# MD（MotorDriver)へのプログラムの書き込み方
## ●手順　※既に実施済みの手順については、省略してください。
1. Microchipのサイトに行き、MPLAB　Xを入手する。[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#1-microchip%E3%81%AE%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AB%E8%A1%8C%E3%81%8Dmplabx%E3%82%92%E5%85%A5%E6%89%8B%E3%81%99%E3%82%8B)
2. Microchipのサイトに行き、XCコンパイラを入手する。[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#2-microchip%E3%81%AE%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AB%E8%A1%8C%E3%81%8Dxc%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9%E3%82%92%E5%85%A5%E6%89%8B%E3%81%99%E3%82%8B)
3. プログラムをダウンロードする。[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#3-%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B)
4. MPLABXでプログラムを開く。[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#4-mplabx%E3%81%A7%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%82%92%E9%96%8B%E3%81%8F)
5. プログラムをビルドする。[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#5-%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%82%92%E3%83%93%E3%83%AB%E3%83%89%E3%81%99%E3%82%8B)
6. プログラムを書き込む。[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#6-%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%82%92%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%82%80)

番外編：インストール時Java(tm)がないと怒られた場合（Mac限定？）[link](https://github.com/SSL-Roots/Roots_home/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%80%80MD%E7%B7%A8#%E7%95%AA%E5%A4%96%E7%B7%A8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%99%82javatm%E3%81%8C%E3%81%AA%E3%81%84%E3%81%A8%E6%80%92%E3%82%89%E3%82%8C%E3%81%9F%E5%A0%B4%E5%90%88)

## 1. Microchipのサイトに行き、MPLAB　Xを入手する。
1. 右記URLに移動する。
[Microchipsite](http://www.microchip.com/ja/mplab/mplab-x-ide)
2. "アーカイブのダウンロード”Tabをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/downloadTab.png" width="640px">

3. 使用しているOSにあったMPLAB Xをダウンロード　　※’17/7/25時点　MacOSのMPLABXv2.20　をダウンロード
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/download_mac_mplabx.png" width="640px">

4. ダウンロードしたインストーラを起動※Java(tm)がないと言われたら番外編へ
5. "I accept the agreement"にチェックといれ、"Next"ボタンをクリックし、インストールを進める。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/MplabXinstall.png" width="640px">

## 2. Microchipのサイトに行き、XCコンパイラを入手する。
1. 右記URLに移動する。
[XC_Compiler](http://www.microchip.com/ja/mplab/compilers)
2. "アーカイブのダウンロード”Tabをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/XC%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9Tab.png" width="640px">

3. 使用しているOSにあったXC16コンパイラをダウンロード　　※’17/7/25時点　MacOSのXC16　v１.22をダウンロード
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/XC%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9%E9%81%B8%E6%8A%9E.png" width="640px">

4. ダウンロードしたインストーラを起動
5. "I accept the agreement"にチェックといれ、"Next"ボタンをクリックし、インストールを進める。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/XC%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9%E5%90%8C%E6%84%8F.png" width="640px">

6. ”install　compiler”を選択。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/XC%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB.png" width="640px">

7. "Installation type"ページはそのままで次へ。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/XC%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3.png" width="640px">

8. 環境変数を追加するためにチェックを入れる。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/XC%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%A9%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0.png" width="640px">

## 3. プログラムをダウンロードする。
1. 右記サイトに移動する。[MotorDriver](https://github.com/SSL-Roots/ROOTS_BLDC_MotorControl)
2. ”clone　or　download”ボタンをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/clonedownloadButtun.png" width="640px">

3. "Download　ZIP”ボタンをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/ZIPdownload.png" width="640px">

4. ダウンロードしたZIPファイルを解凍する。
## 4. MPLABXでプログラムを開く。
1. MPLABXを起動する。
2. ”Open　Project”ボタンをクリックする。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/OpenProject.png" width="640px">

3. ダウンロードしたプログラムを解凍したディレクトリに移動する。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/ProjectSelect_1.png" width="640px">

4. "Open”ボタンをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/ProjectSelect_2.png" width="640px">

## 5. プログラムをビルドする。
1. ”Clean and Build Project"ボタンをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/BuildButton.png" width="640px">

2. ”Output”Tabに”BUILD SUCCESSFUL”と出力されれば、ビルド完了。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/Buildoutput.png" width="640px">

## 6. プログラムを書き込む。
1. Pickit3とMDを以下のように接続する。※後に図を差し替える
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/Buildoutput.png" width="640px">

2. "Make and Program Device"ボタンをクリック。
<img src="https://github.com/SSL-Roots/Roots_home/blob/master/image/programDevice.png" width="640px">


## 番外編：インストール時Java(tm)がないと怒られた場合
1. Javaダウンロードサイトに移動する。[Java:JRE](https://support.apple.com/kb/DL1572?locale=ja_JP)
2. ”ダウンロード”ボタンをクリック。
3. ダウンロードしたインストーラを起動し、インストールする。