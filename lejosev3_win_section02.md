# Windows上のleJOS環境インストール
## Java SE Development Kit 8のインストール

ダウンロードした jdk8をダブルクリックしてインストーラを起動し、現れるダイアログに従ってインストールしてください。  


インストールが完了したら、javaの実行に必要な以下の3つの環境変数の設定をしてください。

1. JAVA_HOME の新規追加：JDK をインストールした場所  例　c:\jdk1.8  
![img2-1](images/lejosev3_win/environment_variable_JAVA_HOME.png)

2. JDK_HOME の新規追加：JDK をインストールした場所  例　c:\jdk1.8  
![img2-2](images/lejosev3_win/environment_variable_JDK_HOME.png)

3. PATH に java コマンドへのパスを追加：例　C:\jdk1.8\bin  
![img2-3](images/lejosev3_win/environment_variable_PATH.png)

## leJOS EV3のインストール

1. ダウンロードしたleJOS_EV3_0.9.0-beta_win32_setup.exe をダブルクリックしてインストーラを起動してください。  

![img2-4](images/lejosev3_win/leJOS_EV3_090_icon.png)

2. 以下のウィザードが現れるので、［Next］ボタンを押してください。  

![img2-5](images/lejosev3_win/leJOS_EV3_setup_wizard.png)

3. 2.1章でインストールしたJDKの場所を確認してくるので、そのまま［Next］ボタンを押してください。  

![img2-6](images/lejosev3_win/leJOS_EV3_select_jdk1_8.png)

4. インストール場所を指定して［Next］ボタンを押してください。  

![img2-7](images/lejosev3_win/leJOS_EV3_setup_EV3_dir.png)

5. インストールするものを選択します。ドキュメントとソースはオプションですが、何かとお世話になることになるのでインストールしておいたほうがよいでしょう。選択が終わったら［Next］ボタンを押します。  

![img2-8](images/lejosev3_win/leJOS_EV3_setup_Select_Component.png)

6. ソースのインストールを選択した場合はソースの置き場所を指定して［Next］ボタンを押してください。  

![img2-9](images/lejosev3_win/leJOS_EV3_setup_Select_Floders.png)

> C:\Users\duke\Documents\LeJOS EV3 Samples
> C:\Users\duke\Documents\LeJOS EV3 Development Kit Sources

7. スタートメニューにつける名前を聞いてくるので、そのまま［Next］ボタンを押します。  

![img2-10](images/lejosev3_win/leJOS_EV3_setup_Select_Start_Menu_Folder.png)

8. 確認されるので、そのままでよければ［Install］ボタンを押してください。  

![img2-11](images/lejosev3_win/leJOS_EV3_setup_Start_Install.png)

9. インストールが実行されます。  

![img2-12](images/lejosev3_win/leJOS_EV3_setup_Installing.png)

10. インストールが終了すると以下の画面になります。”Launch EV3SDCard utility”のチェックはそのままにして ［Finish］ボタンを押してください。EV3用micro SDカードの作成に移ります。

![img2-13](images/lejosev3_win/leJOS_EV3_setup_finished.png)

[↑目次に戻る](lejosev3_win) 　　[次へ→](lejosev3_win_section03)

