# 5 MacとEV3の接続

EV3をMacに接続する方法には以下３つがあります。

 * USBケーブル
 * Bluetooth PAN
 * Wifi

## 5.1 USBケーブルによる接続

EV3付属のUSBケーブルでEV3とMacを接続して、OS Xのシステム環境設定を開いてください。

![img5-1](images/lejosev3_mac/img5-1.png)

「システム環境設定」の「ネットワーク」を左クリックします。

![img5-2](images/lejosev3_mac/img5-2.png)

ネットワークの左側に一覧に「RNDIS/Ethernet Gadget」が接続済みであることを確認します。一覧にない場合は「+」で追加してください。

![img5-3](images/lejosev3_mac/img5-3.png)

EV3のLCDの２行目に表示されているのがアクセスのためのIPアドレスになります。

![img5-4](images/lejosev3_mac/img5-4.png)

Macのターミナルを起動して、ping で表示されているIPアドレスにアクセスできるか確認します(Ctrl-Cで終了)。

![img5-5](images/lejosev3_mac/img5-5.png)


## 5.2 Bluetooth PANによる接続 ##

EV3のleJOSを起動した状態でOS Xのシステム環境設定を開いてください。

![img5-6](images/lejosev3_mac/img5-6.png)


システム環境設定のBluetoothを左クリックします。


![img5-7](images/lejosev3_mac/img5-7.png)

Bluetoothデバイスとして自動的にEV3が検索されてデバイス名が表示されるので、「ペアリング」ボタンを押します。

![img5-8](images/lejosev3_mac/img5-8.png)

ペアリングが完了したら、システム環境設定の最初に戻り、ネットワークを左クリックします。

![img5-9](images/lejosev3_mac/img5-9.png)

ネットワークの左側に一覧に"Bluetooth PAN"が接続済みであることを確認します。未接続であれば左側のデバイス名の下のボタンが「接続」となっているので押してください。左側の一覧に"Bluetooth PAN"が無いようであれば"+"で追加してください。

![img5-10](images/lejosev3_mac/img5-10.png)

EV3のLCDの２行目に表示されているのがアクセスのためのIPアドレスになります。

![img5-11](images/lejosev3_mac/img5-11.png)

Macのターミナルを起動して、pingで表示されているIPアドレスにアクセスできるか確認します(Ctrl-Cで終了)。

![img5-12](images/lejosev3_mac/img5-12.png)

## 5.3 Wifiによる接続 ##

EV3にWifiドングルを付けてleJOSを起動してください。

![img5-13](images/lejosev3_mac/img5-13.png)

EV3のメニューから「Wifiメニュー」を選択して、中央ボタンで決定してください。

![img5-14](images/lejosev3_mac/img5-14.png)

アクセスポイントが検索されて一覧が表示されるので、利用するアクセスポイントを上下ボタンで選択して、中央ボタンで決定してください。

![img5-15](images/lejosev3_mac/img5-15.png)

アクセスポイントのパスキー入力画面になります。
上下左右ボタンで仮想キーボードの入力する文字を選択し、中央キーで入力していきます。
仮想キーボードの上に入力したパスキーが表示されます。 

![img5-16](images/lejosev3_mac/img5-16.png)

パスキー入力が終わるとEV3のネットワークが再起動し、以下の画面になります。LCD右上の角にWifiのシンボルが表示され、３行目にWifi接続時のIPアドレスが表示されます。

![img5-17](images/lejosev3_mac/img5-17.png)

Macのターミナルを起動して、pingで表示されているIPアドレスにアクセスできるか確認します(Ctrl-Cで終了)。

![img5-18](images/lejosev3_mac/img5-18.png)

[↑目次に戻る](lejosev3_mac) 　　[次へ→](lejosev3_mac_section06)