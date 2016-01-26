# Eclipseのインストール

## Eclipse本体のインストール
ダウンロードしたpleiades-e4.4-java-32bit-jre_20140926(32ビット版)あるいはpleiades-e4.4-java-jre_20140926.zip(64ビット版)を適当な場所に移動してFinderからダブルクリックすることにより解凍します。  

## leJOS EV3プラグインのインストール
解凍後に pleiades¥eclips¥eclipse.exeを起動し、メニューバーの「ヘルプ」から「新規ソフトウェアのインストール...」を選択してください。  
「作業対象」右端にある［追加］ボタンを押し、現れた「リポジトリーの追加」で適当な名前とロケーション "http://www.lejos.org/tools/eclipse/plugin/ev3/" を入力して［OK］ボタンを押してください。  

![img6-1](images/lejosev3_win/repository.png)

　検索されてきた "leJOS EV3 Support" にチェックを入れて［次へ］ボタンを押します。  

![img6-2](images/lejosev3_win/install01.png)

　確認画面となるので［次へ］ボタンを押してください。  

![img6-3](images/lejosev3_win/install02.png)

　ライセンスの確認画面となるので、同意にして［完了］ボタンを押します。セキュリティ警告がでることがありますが、そのまま［OK］で進めてください。  

![img6-4](images/lejosev3_win/licence.png)

再起動の指示がでるので［はい］ボタンを押してeclipseを再起動してください。  

![img6-5](images/lejosev3_win/src=reboot.png)

## leJOS EV3プラグインの設定  
　メニューバーの"ウィンドウ"から"環境設定"を選択してください。  
環境設定ダイアログの “leJOS EV3” を選択して、"EV3_HOME"が2章でleJOS をインストールしたフォルダであることを確認します。"Connect to named brick" には、EV3のLCDの２行目に表示されているIPアドレスを指定してください。設定が終わったら［OK］ボタンを押して終了します。  

![img6-6](images/lejosev3_win/config.png)


[↑目次に戻る](lejosev3_win) 　　[次へ→](lejosev3_win_section07)
