# MonoBrick EV3開発環境構築ガイド(Windows7/8/10版) #
2015/04/01

<!--
[TOC]
-->

LEGO Mindstorms EV3のC#言語プログラム開発環境として、MonoBrick EV3開発環境があります。本書は、**Windows7/8/10**におけるMonoBrick EV3開発環境の構築方法を説明します。元の解説は http://www.monobrick.dk/software/ev3firmware/ ですので、こちらも参考にしてください。

## 1.	7-Zipツールのインストール ##

①	http://www.7-zip.org/ より、7-zipツールのインストールファイルをダウンロードする。

<img src="images/monobrick_win/01.png" width="500px">
 
②	ダウンロードしたファイルを実行する。開始画面が表示されるので、「Next」をクリックする。

<img src="images/monobrick_win/02.png" width="500px">

③	ライセンス確認画面が表示されるので、「I accept・・・」にチェックし、「Next」をクリックする。

<img src="images/monobrick_win/03.png" width="500px">
 
④	セットアップ内容選択画面が表示されるので、通常はデフォルトのまま、「Next」をクリックする。

<img src="images/monobrick_win/04.png" width="500px">

⑤	インストール開始確認画面が表示されるので、「Install」をクリックする。 

<img src="images/monobrick_win/05.png" width="500px">

⑥	インストール終了画面が表示されるので、「Finish」をクリックして終了する。 

<img src="images/monobrick_win/06.png" width="500px">




## 2.	Win32 Disk Imagerのインストール ##

①	http://sourceforge.net/projects/win32diskimager/ より、Win32 Disk Imagerのインストールファイルをダウンロードする。

<img src="images/monobrick_win/21.png" width="500px">

②	ダウンロードしたインストールファイルを実行する。開始画面が表示されるので、「Next」をクリックする。

<img src="images/monobrick_win/22.png" width="500px">

③	ライセンス確認画面が表示されるので、ライセンス内容を確認し、「I accept・・・」にチェックし、「Next」をクリックする。

<img src="images/monobrick_win/23.png" width="500px">

④	インストールフォルダ設定画面が表示されるので、通常はデフォルトのまま、「Next」をクリックする。

<img src="images/monobrick_win/24.png" width="500px">

⑤	スタートメニュー設定画面が表示されるので、通常はデフォルトのまま、「Next」をクリックする。

<img src="images/monobrick_win/25.png" width="500px">

⑥	デスクトップにアイコンを作成する場合は、「Create・・・」にチェックし、「Next」をクリックする。

<img src="images/monobrick_win/26.png" width="500px">

⑦	インストール開始確認画面が表示されるので、「Install」をクリックする。

<img src="images/monobrick_win/27.png" width="500px">

⑧	インストール完了画面が表示されるので、「Finish」をクリックして終了する。

<img src="images/monobrick_win/28.png" width="500px">


## 3.    Mono for Windowsのインストール

①	Mono for Windowsのサイト http://www.mono-project.com/download/#download-win にアクセスします。
Noteの注意書きにあるように、Visual C++ 2013 (x86) redistributableを先にインストールします。
Microsoftのダウンロードセンター http://www.microsoft.com/ja-JP/download/details.aspx?id=40784 にアクセスし、Downloadをクリックする。

<img src="images/monobrick_win/vs2013.png" width="500px">

②	「vcredist_x86.exe」を選択して「次へ」をクリックする。

<img src="images/monobrick_win/vs2013-2.png" width="500px">

③	ダウンロードした「vcredist_x86.exe」を実行する。
「ライセンス条項…」を選択して「インストール」をクリックする。

<img src="images/monobrick_win/vs2013-3.png" width="500px">

④	セットアップが完了したら「閉じる」をクリックする。

<img src="images/monobrick_win/vs2013-4.png" width="500px">

⑤	Mono for Windowsサイト http://www.mono-project.com/download/#download-win に戻り、「Download Mono」をクリックする。

<img src="images/monobrick_win/mono-1.png" width="500px">

⑥	ダウンロードした「mono-3.12.1-gtksharp-2.12.26-win32-0.msi」を実行する。
「I agree…」を選択して、「Install」をクリックする。

<img src="images/monobrick_win/mono-2.png" width="500px">

⑦	インストールが完了したら「Finish」をクリックして閉じる。

<img src="images/monobrick_win/mono-3.png" width="500px">




## 4.	Xamarin Studioのインストール ##

MonoDevelopのサイト http://www.monodevelop.com/download/ にアクセスする。但し書きにあるとおり、.NET Framework 4.5とGTK# for .NET 2.12.25が必要なので、先にインストールする。

<img src="images/monobrick_win/xamarin-1.png" width="500px">

①	まずは　.NET Framework 4.5をインストールする。
Microsoftダウンロードセンター http://www.microsoft.com/ja-JP/download/details.aspx?id=42643 へアクセスし、「ダウンロード」をクリックする。
ダウンロードした「NDP452-KB2901954-Web.exe」を実行する。

②	「同意する」を選択し、「インストール」をクリックする。

<img src="images/monobrick_win/xamarin-2.png" width="500px">

③	インストール完了まで時間が掛かります。「完了」をクリックして閉じます。

<img src="images/monobrick_win/xamarin-3.png" width="500px">

④	次に•GTK# for .NET 2.12.25:をインストールする。
MonoDevelopのサイト http://www.monodevelop.com/download/ にアクセスし、•GTK# for .NET 2.12.25:の「Download」をクリックする。
ダウンロードした「gtk-sharp-2.12.25.msi」を実行し、「Next」をクリックする。

<img src="images/monobrick_win/gtk-1.png" width="500px">

⑤	何も変更せずに、「Next」をクリックする。

<img src="images/monobrick_win/gtk-2.png" width="500px">

⑥	「Install」をクリックする。

<img src="images/monobrick_win/gtk-3.png" width="500px">

⑦	インストールが完了した「Finish」をクリックして閉じます。

<img src="images/monobrick_win/gtk-4.png" width="500px">

⑧	~~MonoDevelopのサイト http://www.monodevelop.com/download/ にアクセスし、「Download Xamarin Studio」をクリックする。~~
Xamarin Studioの最新版では動作しませんので、6未満のバージョンを使用してください。
 https://dl.xamarin.com/studio/Windows/XamarinStudio-5.7.0.660-0.msi

<img src="images/monobrick_win/xamarin-2-1.png" width="500px">

⑨	ダウンロードした「XamarinStudio-5.7.0.660-0.msi」を実行する。
「Next」をクリックする。

<img src="images/monobrick_win/xamarin-2-2.png" width="500px">

⑩	何も変更せずに「Next」をクリックする。

<img src="images/monobrick_win/xamarin-2-3.png" width="500px">

⑪	「Install」をクリックする。

<img src="images/monobrick_win/xamarin-2-4.png" width="500px">

⑫	「Finish」をクリックして閉じます。

<img src="images/monobrick_win/xamarin-2-5.png" width="500px">

⑬	Xamarin Studioの初回起動時に以下の画面が表示されることがあります。問題ないので「Close」をクリックして閉じます。

<img src="images/monobrick_win/xamarin-2-6.png" width="500px">

⑭	初回起動時に以下の画面が表示されることがあります。今すぐにアップデートする必要はないので「Close」をクリックして閉じます。

<img src="images/monobrick_win/xamarin-2-7.png" width="500px">

## 5.    Xamarin StudioのMonoランタイムの設定 ##

①	メニュー「ツール」―「Option」をクリックする。
以下の画面が表示されるので、左側から「.NETランタイム」をクリックし、右側の「Add」をクリックする。

<img src="images/monobrick_win/mono-rt-1.png" width="500px">

②	Monoのインストールフォルダ「C:\Program Files (x86)\Mono」を選択して「フォルダーの選択」をクリックする。

<img src="images/monobrick_win/mono-rt-2.png" width="500px">

③	「Mono 3.12.1」を選択状態にし、「デフォルトにする」をクリックすると、「Mono 3.12.1」が太字になる。
「OK」をクリックして閉じる。

<img src="images/monobrick_win/mono-rt-3.png" width="500px">


## 6.	Xamarin StudioのMonoBrick firmware Add-in設定 ##

①	Xamarin StudioのMonoBrick firmware Add-inをダウンロードする。
http://www.monobrick.dk/guides/firmware-guides/installing-the-xamarin-studio-add-in-for-use-with-monobrick-firmware/ にアクセスし、画面右側の「Xamarin Add-in」をクリックする。
適当なフォルダに以下のファイルをダウンロードする。

　　MonoBrickAddin.mpack

<img src="images/monobrick_win/61.png" width="500px">
 
※直接アクセスする場合のアドレスは、以下の通り。

　http://www.monobrick.dk/?wpdmact=process&did=NDcuaG90bGluaw==

②	Xamarin Studioを起動する。Xamarin Studioの画面で「ツール」→「アドインマネージャ」をクリックする。

<img src="images/monobrick_win/62.png" width="500px">

③	Add-in Managerの画面で、「Install from file…」をクリックする。

<img src="images/monobrick_win/63.png" width="500px">

④	Install Add-in Package画面で、①でダウンロードしたファイルを選択し、「Open」をクリックする。

<img src="images/monobrick_win/64.png" width="500px">

⑤	インストール実行の確認画面が表示されるので、「インストール」をクリックする。

<img src="images/monobrick_win/65.png" width="500px">

⑥	インストール終了後、Add-in Manager画面で、Mindstorms→MonoBrickAddinが追加されていることを確認し、「Close」をクリックして終了する。

<img src="images/monobrick_win/66.png" width="500px">

⑦	Xamarin Studioをいったん終了し、再起動する。





## 7.	Xamarin Studioのオプション設定 ##

①	Xamarin Studioで、「ツール」→「Options」を選択する。

<img src="images/monobrick_win/71.png" width="500px">

②	オプション画面で、「その他」→「MonoBrick」を選択する。

<img src="images/monobrick_win/72.png" width="500px">

③	IP Addressフィールドに、以下を設定する。設定後、「OK」をクリックして終了する。

・USBケーブル接続の場合　　10.0.1.1

・WiFi接続の場合　　　　　　EV3 BrickのWiFi IPアドレス

<img src="images/monobrick_win/73.png" width="500px">
 





## 8.	MonoBrick EV3 Firmwareのイメージファイルのダウンロード ##

①	http://www.monobrick.dk/guides/firmware-guides/monobrickfirmwaresdcardwindows/ にアクセスする。
画面右側の「Download Image」の下の

　「512MB MonoBrick Firmware Image」

　「2GB MonoBrick Firmware Image」

　「4GB MonoBrick Firmware Image」

のどれかをクリックする。適当なフォルダにイメージファイルをダウンロードする。（または、 [ftp://soborg.net/Release/Images/](ftp://soborg.net/Release/Images/) からダウンロードして下さい。こちらの方が、より安定してダウンロードでき、置かれているイメージファイルも最新のようです。2015/02/11 時点では、2015/01/04 版のイメージファイルが置かれています。）

※512MB、2GB、4GBの3つのFirmware imageファイルがあるが、機能としては、どれも同じである。違いは、SDカード上に作成する作業領域の容量である。

__注意__：時間帯によっては、MonoBrick のサイトからのダウンロードに失敗することが多いため、同じイメージファイルを、[こちら](https://onedrive.live.com/?cid=9b0092f93292e653&id=9B0092F93292E653%21235)に置いています。ダウンロードできない場合は、ご利用下さい。

<img src="images/monobrick_win/91.png" width="500px">

②	エクスプローラで、イメージファイルを格納したフォルダを開く。
イメージファイルを選択して、マウス右クリックし、7-Zipツールメニューで展開する（例：Extract here）。

<img src="images/monobrick_win/92.png" width="500px">

<img src="images/monobrick_win/92-2.png" width="500px">

<img src="images/monobrick_win/92-3.png" width="500px">

③	展開時に「ファイルが壊れています」などのエラーメッセージが表示された場合は、ダウンロードが失敗している。①に戻り、再度ダウンロードを行う。


 
## 9.	MonoBrick EV3 FirmwareのSDカードへの書き込み ##

①	9. でダウンロードしたファームウェアイメージのサイズ以上の容量のSDカードをPCのSDカードリーダーに入れる。

②	Win32 Disk Imagerを管理者として実行する（Win32 Disk Imagerのアイコンを右クリックし、メニューの「管理者として実行」を選択する）。

<img src="images/monobrick_win/10-2.png" width="500px">

③	Image Fileの右のアイコンをクリックし、表れた画面で、9.で展開したイメージファイルを選択する。また、DeviceでSDカードのドライブを選択する。その後、「Write」をクリックする。

<img src="images/monobrick_win/10-3.png" width="500px">

④	実行確認画面が表示されるので、「Yes」をクリックする。

<img src="images/monobrick_win/10-4.png" width="500px">

<img src="images/monobrick_win/10-4-2.png" width="500px">
 
⑤	書き込み終了したら、「OK」をクリックする。Win32 Disk Imagerは「Exit」をクリックして終了する。

<img src="images/monobrick_win/10-5.png" width="500px">
 

 
## 10.	MonoBrick EV3 firmwareのブート ##

①	MonoBrick EV3 firmwareを書き込んだSDカードをEV3 BrickのSDカードスロットに入れる。

②	EV3の中央ボタンを押し、電源オンする。

③	赤いライトが点灯し、LCDにMonoBrickのロゴが表示される。ライトが消灯し、ロゴが消えて、メニューが表示されるのを待つ。

④	「Failed to load settings」というメッセージが表示された場合は、中央ボタンを押す。

⑤	「Main menu」が表示されたら、ブート完了である。



## 11.	USB接続の設定 ##

①	PCとEV3 BrickをLEGO EV3基本セットに付属のUSBケーブルで接続する。

②	Windowsのデバイスマネージャーを起動する（「コントロールパネル」→「ハードウェアとサウンド」→「デバイスマネージャー」）。
「ほかのデバイス」の「RNDIS/Ethernet Gadget」を右クリックし、「ドライバーソフトウェアの更新」を選択する。

<img src="images/monobrick_win/12-2.png" width="500px">

③	「コンピューターを参照してドライバーソフトウェアを検索します」をクリックする。

<img src="images/monobrick_win/12-3.png" width="500px">

④	「コンピューター上のデバイスドライバーの一覧から選択します」をクリックする。

<img src="images/monobrick_win/12-4.png" width="500px">

⑤	デバイスドライバーの一覧が表示されるので、「ネットワークアダプター」を選択し、「次へ」をクリックする。

<img src="images/monobrick_win/12-5.png" width="500px">

<img src="images/monobrick_win/12-5-2.png" width="500px">

⑥	★ここではWindows7とWindows8で手順が異なる★
Windows7の場合、製造元は「Microsoft Corporation」、ネットワークアダプターは「Remote NDIS based Internet Sharing Devie」を選択し、「次へ」をクリックする。

<img src="images/monobrick_win/12-6.png" width="500px">

Windows8の場合、製造元は「Microsoft」、ネットワークアダプターは「Remote NDIS based Internet Sharing Device」を選択し、「次へ」をクリックする。

<img src="images/monobrick_win/12-6-2.png" width="500px">

⑦	ドライバーの更新警告画面で「はい」をクリックする。

<img src="images/monobrick_win/12-7.png" width="500px">

<img src="images/monobrick_win/12-7-2.png" width="500px">

⑧	インストール終了の画面が出たら、「閉じる」をクリックする。

<img src="images/monobrick_win/12-8.png" width="500px">

⑨	デバイスマネージャー画面で、ネットワークアダプターに 「Remote NDIS Internet Sharing Device」 が追加されたことを確認して、デバイスマネージャーを閉じる。

<img src="images/monobrick_win/12-9.png" width="500px">

⑩	コマンドプロンプトを起動し、

> ping 10.0.1.1

を実行する。EV3 Brickと正常に通信できていることを確認し、コマンドプロンプトを終了する。

> exit

<img src="images/monobrick_win/12-10.png" width="500px">


## 12.	Bluetooth接続の設定 ##

①	EV3 Brickの電源を投入し、MonoBrick Firmwareを立ち上げる。USBケーブルは外す。

②	PCで、「Bluetoothデバイスの追加」を実行する。

<img src="images/monobrick_win/13-2.png" width="500px">

③	Bluetoothデバイスの管理画面で、EV3が表示されたらクリックする。

<img src="images/monobrick_win/13-3.png" width="500px">

④	「ペアリング」をクリックする。

<img src="images/monobrick_win/13-4.png" width="500px">

⑤	パスコード確認画面が出たら、「はい(Y)」をクリックする。

<img src="images/monobrick_win/13-5.png" width="500px">

⑥	Bluetoothデバイスの管理画面で、EV3が「接続済み」となったことを確認する。

<img src="images/monobrick_win/13-6.png" width="500px">

⑦	ネットワークと共有センターを開く。「アダプターの設定の変更」をクリックする。

<img src="images/monobrick_win/13-7.png" width="500px">

⑧	ネットワーク接続画面で、Bluetoothネットワーク接続が表示され、その下に赤い×が表示されていることを確認する。
「Bluetoothネットワークデバイスの表示」をクリックする。

<img src="images/monobrick_win/13-8.png" width="500px">

⑨	「接続方法」→「アクセスポイント」をクリックする。

<img src="images/monobrick_win/13-9.png" width="500px">

⑩	「Bluetoothネットワーク接続：接続に成功しました」のメッセージが表示され、ネットワーク接続画面で、「Bluetoothネットワーク接続」の下の赤い×が消えていることを確認する。

<img src="images/monobrick_win/13-10.png" width="500px">

<img src="images/monobrick_win/13-10-2.png" width="500px">

⑪	コマンドプロンプトを起動し、

> ping 10.0.1.1

を実行する。EV3 Brickと正常に通信できていることを確認し、コマンドプロンプトを終了する。

> exit

<img src="images/monobrick_win/13-11.png" width="500px">


## 13.	サンプルプログラムの実行 ##

①	Xamarin Studioを起動する。起動後、「ファイル」→「新規」→「ソリューション」を選択する。

<img src="images/monobrick_win/14-1.png" width="500px">

②	「MonoBrick Project」を選択する。名前に「MyFirstMonoBrickProject」と入力し、「OK」をクリックする。

<img src="images/monobrick_win/14-2.png" width="500px">

③	Main.csで、以下の通り、HelloWorldプログラムのソースコードを入力する。

<img src="images/monobrick_win/14-3.png" width="500px">

④	「プロジェクト」→「有効なランタイム」→「Mono *.*.*」を選択する。(*はバージョン)

<img src="images/monobrick_win/14-4.png" width="500px">

⑤	「実行」→「アプリケーションを選択して開く」→「Mono Soft Debugger for MonoBrick」を選択して、HelloWorldプログラムをアップロード・実行する。

<img src="images/monobrick_win/14-5.png" width="500px">

⑥	EV3 BrickのLCDに「Hello World」と表示されることを確認する。確認後、BrickのEscapeボタン（左上のボタン）を押すと、HelloWorldプログラムが終了する
（LCDの表示は変わらない）。

⑦	Xamarin Studioのアプリケーション出力エリアに「Finished!」と表示されていることを確認する。

<img src="images/monobrick_win/14-7.png" width="500px">

注）
MonoBrickでは、プログラムをアップロード・実行すると、firmwareアプリケーションが終了する。これは、2つのプログラムから同時にBrickのHW（LCDやボタンなど）にアクセスすることを防ぐためである。このため、アップロード・実行したプログラムが終了しても、firmwareメニューには戻らない。プログラムをアップロード・実行した後、firmwareメニューを使用する場合は、EV3 Brickをリセットする必要がある。
EV3 Brickをリセットするには、Brickの「戻る」ボタン・「中央」ボタン・「左」]ボタンを同時に押し続ける。以下のサイトを参照のこと。

　※インテリジェントブロックEV3をリセットする

　　http://www.afrel.co.jp/archives/99#reset

以上

## 14. 参考 ##
i.	MonoBrick EV3 Firmwareのサイト
http://www.monobrick.dk/software/ev3firmware/

ii.	MonoBrick EV3 Firmwareのガイド一覧ページ
https://github.com/Larsjep/monoev3/tree/release

iii.	MonoBrick EV3 Firmware Documentation（APIリスト）
http://www.monobrick.dk/MonoBrickFirmwareDocumentation/index.html

iv.	MonoBrick firmware source code（ファームウェア、Exampleプログラムなどのソースコード）
https://github.com/Larsjep/monoev3/tree/release
