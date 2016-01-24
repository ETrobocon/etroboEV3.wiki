# 準備  

## ソフトウェアのダウンロード  

### leJOS EV3 leJOSのダウンロードサイト  
<https://sourceforge.net/projects/ev3.lejos.p/files/0.9.1-beta/>
上記サイトから以下のファイルをダウンロードしてください。  
		leJOS_EV3_0.9.1-beta_win32_setup.exe  
### Java for LEGO® Mindstorms® EV3 Oracleのダウンロードサイト  
<http://www.oracle.com/technetwork/java/embedded/downloads/javase/javaseemeddedev3-1982511.html>  
上記サイトから以下のファイルをダウンロードしてください。  
		ejre-7u60-fcs-b19-linux-arm-sflt-headless-07_may_2014.tar.gz  
	※ _利用者登録が必要です。_  
### Java SE Development Kit 8 Oracleのダウンロードサイト  
<http://www.oracle.com/technetwork/java/javase/downloads/index.html>  
上記サイトからお使いのOSの環境に合わせて、以下のファイルをダウンロードしてください。  

* jdk-8u66-windows-i586.exe (32ビット版jdk)  
* jdk-8u66-windows-x64.exe (64ビット版jdk)  

なお、jdkは、最低でも、四半期毎に更新されていきます。セキュリティ等の問題があるので、できるだけ最新バージョンのjdkをインストールすることをお薦めします。  
もし、不具合が発生した場合は、古いバージョンへのダウングレード等を試してみてください。  

<!-- 
leJOS0.8.1は、32bit版jdkでしか動作しなかったが、leJOS0.9.0は、64bit版jdkでも動作するようになったので、以下の記述は削除する。

leJOS_EV3のツールが32bit版でしか動かないようなので、64bit版のWindowsを使っている場合でも32bit版が必要となります。
  -->
### Eclipse IDE for Java Developers(日本語化済)Pleiadesのダウンロードサイト
[http://mergedoc.osdn.jp/pleiades_distros4.5.html](http://mergedoc.osdn.jp/pleiades_distros4.5.html)からJava開発用のpleiades-e4.5-java-32bit-jre_20151002.zip(32ビット版)あるいはpleiades-e4.5-java-jre_20151002.zip (64ビット版)をダウンロード。  

![img1-1](images/lejosev3_win/pleiades.png)

----------------  

	lejos:スペイン語で「遠く」を意味する “lejos” にかけている。  
	スペイン語では「レホス」と読むが、英語風に「レジョス」と読んでいる人が多いかも。
	以下のURLを開き、再生ボタンを押していただくとスペイン語の発音を聞くことが出来ます。

<https://translate.google.com/#es/ja/lejos> 

## SDカードの準備  
4GB以上のmicro SDまたはmicro SDHCカードを用意してください。これをFAT32形式でフォーマットしてください。市販のものを新規に購入した場合はたぶんそのままで利用できます。  
	2GBのmicroSDカードを使用することも可能ですが、その場合は、強制的にFAT32形式でフォーマットしてください。  
	もし、やり方がわからない場合は、4GB以上のmicroSDカードの使用をお勧めします。  

Windowsでmicro SDカードをフォーマットする場合は、エクスプローラでmicro SDカードのドライブを選択し、管理メニューで表示されるから ［フォーマット］ボタンを押してください。  

----------------  

	以後、micro SD/SDHCを区別なくmicro SDと表記します。


<img src="wiki/images/lejosev3_win/FileManager.png" width="500px">

現れたダイアログのファイルシステムがFAT32になっていることを確認し、開始ボタンを押すことでフォーマットが行われます。  

![img1-3](wiki/images/lejosev3_win/Format.png)

### 注意
他の機器で使用していたmicro SDを使い回す場合は、内部が特殊なパーティションに設定されている場合があるのでご注意ください。  
このようなmicro SDを使用すると、各種設定やインストールはできるのですが、EV3から起動できない場合があります。  
もし、そのような現象が発生した場合には、SDアソシエーション<https://www.sdcard.org/jp/home>が提供している以下のツールを使用して、フォーマットし直してみてください。  

	SD/SDHC/SDXC用SDフォーマッター4.0  

<https://www.sdcard.org/jp/downloads/formatter_4/>  

[↑目次に戻る](lejosev3_win) 　　[次へ→](lejosev3_win_section02)


