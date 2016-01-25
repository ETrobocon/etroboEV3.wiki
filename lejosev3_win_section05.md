# PCとEV3の接続

EV3をPCに接続する方法には以下３つがあります。  

1. USBケーブル
2. Bluetooth PAN
3. Wifi

## USBケーブルによる接続

　EV3付属のUSBケーブルでEV3とPCを接続します。leJOSではPCとEV3の間をRNDISで通信しますが、初めて接続する場合はデバイスドライバーが自動的にインストールされないため、次の手順でデバイスドライバーをインストールします。  

1. Windowsのデバイスマネージャを開いてください。EV3が認識されていない場合は「ほかのデバイス」=>「RNDIS/Ethernet Gadget」があるので、これを右クリックして「ドライバーソフトウェアの更新」を選択します。  
![img5-1](images/lejosev3_win/DeviceManager.png)

2. 「コンピューターを参照してドライバーソフトウェアを検索します」を選びます。  
![img5-2](images/lejosev3_win/RNDIS_EthernetGadget.png)

3. 「コンピューター上のデバイスドライバーの一覧から選択します」を選びます。  
![img5-3](images/lejosev3_win/DriverSoftware.png)

4. デバイスの種類として「ネットワークアダプター」を選択して［次へ］ボタンを押します。
![img5-4](images/lejosev3_win/NetworkAdapter.png)

5. ここからは、使用している環境の違いにより組み込むドライバが異なってきます。  
まず、下記の表の *USB RNDIS Adapter* のドライバを組み込んでみて、もし、うまく組み込めなかった場合は、他のドライバの組み込みを試みてください。  
ここでは、 *USB RNDIS Adapter* のドライバのインストール方法を解説します。  

|製造元               |ネットワークアダプター                   |
|:--------------------|:----------------------------------------|
|Microsoft            |USB RNDIS Adapter                        |
|Microsoft Corporation|Remote RNDIS Compatible Device           |
|Microsoft Corporation|Remote NDIS based Internet Sharing Device|

USB RNDIS Adapterドライバのインストール  
製造元で「Microsoft」を選び、ネットワークアダプターから「USB RNDIS Adapter」を選んで［次へ］を押します。ドライバー更新警告が出ても、かまわず［はい］を押して進めます。  
![img5-5](images/lejosev3_win/Select_USB_RNDIS_Adapter.png)
6. 以下の画面が出たらインストール終了のなで［閉じる］ボタンを押してください。
<!-- ![InstallFinish.png](./images/section05/InstallFinish.png "InstallFinish.png")  -->
![img5-6](images/lejosev3_win/InstallFinish_Remote_NDIS_Compatible_Device.png)
7. EV3のLCDの２行目に表示されているのがアクセスのためのIPアドレスになります。  
![img5-7](images/lejosev3_win/LCD_IP_adress.png)
パソコンのコマンドプロンプトから ping で表示されているIPアドレスにアクセスできるか確認します。 
![img5-8](images/lejosev3_win/ping_10_0_1_1_command.png)

以下の情報を参考にしてください。  
How to install Microsoft RNDIS driver for Windows 7  
<http://developer.toradex.com/knowledge-base/how-to-install-microsoft-rndis-driver-for-windows-7>

## Bluetooth PANによる接続  

1. EV3のleJOSを起動した状態でBluetoothが使えるPCのタスクバーにあるBlurtoothアイコンを選択して「Bluetoothデバイスの追加」を選んでください。  
![img5-9](images/lejosev3_win/Add_Bluetooth_Device.png)

2. EV3のデバイス名が検索されて表示されるので、［ペアリング］ボタンを押してください。途中パスキーの確認がありますが、そのまま［はい］を押して進んでください。  
![img5-10](images/lejosev3_win/Bluetooth_Pairing.png)

3. ペアリングが終わったら、再びタスクバーのBluetoothアイコンをクリックし、「パーソナルエリアネットワークへの参加」を選んでください。  
![img5-11](images/lejosev3_win/Personal_area_network.png)

4. EV3のデバイスを選択して「接続方法」から「アクセスポイント」を選ぶことで、Bluetooth PANの接続が完了します。  
![img5-12](images/lejosev3_win/Access_point.png)

5. EV3のLCDの２行目に表示されているのがアクセスのためのIPアドレスになります。  
![img5-13](images/lejosev3_win/Bluetooth_PAN_IPaddress.png)

6. コマンドプロンプトからpingで表示されているIPアドレスにアクセスできるか確認します。  
![img5-14](images/lejosev3_win/Bluetooth_PAN_ping.png)

## Wifiによる接続  

1. EV3にWifiドングルを付けてleJOSを起動してください。  
![img5-15](images/lejosev3_win/EV3_WiFiDongle.jpg)

2. EV3のメニューからWifiメニューを選択して、中央ボタンで決定してください。  
![img5-16](images/lejosev3_win/img5-16.png)

3. アクセスポイントが検索されて一覧が表示されるので、利用するアクセスポイントを上下ボタンで選択して、中央ボタンで決定してください。  
![img5-17](images/lejosev3_win/img5-17.png)

4. アクセスポイントのパスキー入力画面になります。  
上下左右ボタンで仮想キーボードの入力する文字を選択し、中央キーで入力していきます。
仮想キーボードの上に入力したパスキーが表示されます。  
![img5-18](images/lejosev3_win/img5-18.png)

5. パスキー入力が終わるとEV3のネットワークが再起動し、以下の画面になります。LCD右上の角にWifiのシンボルが表示され、３行目にWifi接続時のIPアドレスが表示されます。  
![img5-19](images/lejosev3_win/img5-19.png)

6. コマンドプロンプトからpingで表示されているIPアドレスにアクセスできるか確認します。  
![img5-20](images/lejosev3_win/WiFi_ping.png)
EV3のメニュー画面で、IPアドレス:10.0.1.1と記載された行の下側に、割り当てられたIPアドレス(ここでは 192.168.0.14)が記載されていますので、このIPアドレスで EV3に接続できるようになります。  
EV3に接続できるようになっているかどうかを確認するために、TELNETでログインをして確認してください。  

		\> telnet 192.168.0.14
		Trying 192.168.0.14…
		Connected to 192.168.0.14.
		Escape character is ‘^]’.
		
		_____ _ _ ___
		 | _ |_ _ _| |___| | __|
		 | _| | | . | . | | _|
		 |__|__|___|___|___|_|_|
		
		Rudolf 2011.01 EV3
		
		login: root
		root@EV3:~#

正常に、WiFiの設定ができている場合、上記のようなログイン・プロンプトが表示されます。  
ここで login:名にrootを、パスワードは未入力（ノンパスワード）でエンター・キーを押してください。  

するとEV3にログインができるようになります。  


[↑目次に戻る](lejosev3_win) 　　[次へ→](lejosev3_win_section06)
