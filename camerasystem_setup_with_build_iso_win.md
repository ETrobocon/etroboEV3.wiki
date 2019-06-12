# カメラシステム構築手順(構築済みISOイメージファイルを使用する)

## 目次
* [構築済みのISOイメージファイルをダウンロード](#%E6%A7%8B%E7%AF%89%E6%B8%88%E3%81%BF%E3%81%AEiso%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
* [ISOイメージファイルをmicroSDに書き込む](#iso%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92microsd%E3%81%AB%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%82%80)
* [カメラ配信開始](#%E3%82%AB%E3%83%A1%E3%83%A9%E9%85%8D%E4%BF%A1%E9%96%8B%E5%A7%8B)
* [カメラ配信映像の確認](#%E3%82%AB%E3%83%A1%E3%83%A9%E9%85%8D%E4%BF%A1%E6%98%A0%E5%83%8F%E3%81%AE%E7%A2%BA%E8%AA%8D)

## 構築済みのISOイメージファイルをダウンロード
1. ISOイメージファイルをダウンロードする  
  [ダウンロード（657MB）](https://docs.etrobo.jp/rules/camera-system-participant-2019-04-23.zip)
  
2. ZIPファイルを解凍する

## ISOイメージファイルをmicroSDに書き込む
解凍したフォルダにあるISOイメージファイルをmicroSDに書き込みます。  
ここではWin32DiskImagerを使った書き込み手順を説明します。  
※Win32DiskImagerは下記URLからダウンロードできます。  
https://sourceforge.net/projects/win32diskimager/

1. Win32DiskImagerを起動します

2. microSDにISOイメージファイルを書き込みます  
①「Image File」にmicroSDに書き込むISOイメージファイルを指定します  
②「Device」にmicroSDがマウントされているドライブを指定します  
③「Write」をクリックします  
![Win32DiskImager](images/camerasystem_setup_with_build_iso_win/Win32DiskImager.png)

3. 警告が表示されたら、「YES」をクリックします  
![Win32DiskImager_confirm](images/camerasystem_setup_with_build_iso_win/Win32DiskImager_confirm.png)

4. 「Write Successful」と表示されたら、「OK」をクリックします  
![Win32DiskImager_complete](images/camerasystem_setup_with_build_iso_win/Win32DiskImager_complete.png)

## カメラ配信開始

図のようにRaspberry Pi3を配線し、起動します    
![wiring_diagram](images/camerasystem_setup_win/wiring_diagram.png)

起動後、自動的にカメラ配信が開始されます  

## カメラ配信映像の確認
Google Chrome又はFirefoxを立ち上げ、下記URLにアクセスすることでカメラ配信映像を確認します  
```
http://192.168.11.100/?action=stream  
```
