# サンプルプログラム
カメラシステムを使ったサンプルプログラムを提供します。  

本サンプルプログラムは以下を目的としています。
* カメラシステムの構築が成功しているかの確認用。
* カメラシステムをどのように扱うかの基本を示す参考用。

**注意** 基本的な動作確認用に、できるだけシンプルにしたため、ETロボコンの主要なテーマであるソフトウェアのモデリングという観点からは、参考にならない設計・実装となっています。ソフトウェアのモデリングについては、参加チーム向けに技術教育が開催されます。  

## サンプルプログラム実行環境の構築
サンプルプログラム実行環境の構築手順については、[こちら](camerasystem_sample_python_setup_win)を参照ください。  

## サンプルプログラムをダウンロード  
[一括ダウンロード](https://github.com/ETrobocon/etroboEV3/archive/master.zip)した後、解凍し、Cドライブ直下に置きます。

## サンプルプログラムを実行  
1. Anaconda Navigatorを起動します

2. 「Environments」をクリックします
![anaconda_win_session01](images/camerasystem_sample_python_win/anaconda_win_session01.png)

3. 「OpenCV_Sample」の「▶」をクリックし、「Open Terminal」をクリックします
![anaconda_win_session02](images/camerasystem_sample_python_win/anaconda_win_session02.png)

4. サンプルプログラムがあるフォルダまで移動します  
```bat
> cd /etroboEV3-master/SampleCode/camerasystem_python_sample
```

5. サンプルプログラムを実行します  
```bat
> python sample.py
```

※予めカメラシステムを起動しておきます。なお、配線は下記のようになります。  
※スイッチングハブが手元にない場合、Raspberry Pi3とPCをLANケーブル(ストレートケーブル)で直接接続してください。  
![wiring_diagram](images/camerasystem_sample_python_win/wiring_diagram.png)
