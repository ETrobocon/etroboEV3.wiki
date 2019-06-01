# サンプルプログラム実行環境の構築
サンプルプログラム実行するための環境構築手順となります。  

## 目次
* [Anacondaのインストーラをダウンロード](#anaconda%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%A9%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
* [Anacondaをインストール](#anaconda%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [OpennCV4.1のWheelパッケージをダウンロード](#openncv41%E3%81%AEwheel%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
* [Anacondaに仮想環境を構築](#anaconda%E3%81%AB%E4%BB%AE%E6%83%B3%E7%92%B0%E5%A2%83%E3%82%92%E6%A7%8B%E7%AF%89)

## Anacondaのインストーラをダウンロード
1. 下記URLからAnacomdaのダウンロードページに開きます  
https://www.anaconda.com/distribution/#download-section

2. 「Python 3.7 version」の「Download」をクリックし、ダウンロードします  
![anaconda_download_hp_win](images/camerasystem_sample_python_setup_win/anaconda_download_hp_win.png)

## Anacondaをインストール
1. ダウンロードしたインストーラを実行します  

2. 「Next」をクリックします   
![anaconda_setup_win_session01](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session01.png)

3. ライセンスに同意します  
①「I Agree」をクリックします  
![anaconda_setup_win_session02](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session02.png)

4. Anacondaを使用するユーザ範囲を選択します  
①「All Users」を選択します  
②「Next」をクリックします  
![anaconda_setup_win_session03](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session03.png)

5. 「Next」をクリックします  
![anaconda_setup_win_session04](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session04.png)

6. 「install」をクリックします  
![anaconda_setup_win_session05](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session05.png)

7. 「Next」をクリックします  
![anaconda_setup_win_session06](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session06.png)

8. 「Next」をクリックします  
![anaconda_setup_win_session07](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session07.png)

9. インストールを完了します  
①チェックボックスのチェックを外します  
②「Finish」をクリックします  
![anaconda_setup_win_session08](images/camerasystem_sample_python_setup_win/anaconda_setup_win_session08.png)

## OpennCV4.1のWheelパッケージをダウンロード  
1. 下記URLを開きます  
https://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv

2. 「opencv_python‑4.1.0‑cp37‑cp37m‑win_amd64.whl」をクリックし、ダウンロードします  
![opencv_download](images/camerasystem_sample_python_setup_win/opencv_download.png)

## Anacondaに仮想環境を構築  
1. Anaconda Navigatorを起動します  

2. 仮想環境作成を新たに作成します  
①「Environments」をクリックします  
②「Create」をクリックします  
![anaconda_win_session01](images/camerasystem_sample_python_setup_win/anaconda_win_session01.png)

③「Name」に「OpenCV_Sample」と打ちます  
④「packages」の「Python」をチェックし、バージョン「3.7」を選択します  
⑤「Create」をクリックします   
![anaconda_win_session02](images/camerasystem_sample_python_setup_win/anaconda_win_session02.png)

3. 「OpenCV_Sample」の「▶」をクリックし、「Open Terminal」をクリックします  
![anaconda_win_session03](images/camerasystem_sample_python_setup_win/anaconda_win_session03.png)

4. OpennCV4.1のWheelパッケージをインストールします
①「opencv_python‑4.1.0‑cp37‑cp37m‑win_amd64.whl」をダウンロードしたフォルダに移動します  
※ここでは、ユーザフォルダ配下のDownloadsフォルダに保存されていると仮定します      
```bat
> cd %USERPROFILE%\Downloads
```
②「opencv_python‑4.1.0‑cp37‑cp37m‑win_amd64.whl」をインストールします  
```bat
> pip install opencv_python-4.1.0-cp37-cp37m-win_amd64.whl
```

