**※現在引っ越し中です、以下は昨年度の内容です※**

ETロボコン　EV3開発環境構築ガイド
===

開発環境構築
---
複数の開発環境から選ぶことが出来ます。なお、ETロボコンの技術教育は**C++言語のみ**で実施する予定です。

開発環境        | OS | 言語    | パソコンOS
---------------|----|--------|------------
TOPPERS/EV3RT  | TOPPERSリアルタイム | C, C++ | [Windows/Mac/Linux](http://dev.toppers.jp/trac_user/ev3pf/wiki/WhatsEV3RT) *この先TOPPERSサイトとなります*
MonoBrick      | Linux | C#     | [Windows7/8](monobrick_win_2)　
leJOS EV3      | Linux | Java   | [Windows7/8](lejosev3_win_eclipse)　[Mac](lejosev3_mac_eclipse)

現状で各開発環境について分かっている課題と対処方法については[こちら](problem_and_coping)を参照してください。


走行体組立図
---
ETロボコン参加を検討するために、走行体組立図を公開します。
なお、本モデルは競技に使用する__公式モデルではありません。__ご利用は以下に限ります。

 * ETロボコンへの参加のため
 * ETロボコンへの参加を検討するため
 * ETロボコンの広報
 * ETロボコンに参加、協力していることを広報するため

(ご不明な点は、[ETロボコン 本部事務局](http://www.etrobo.jp/)までお問合せください)

Copyright(C) 2015 ETロボコン実行委員会, All rights reserved.

EV3way | ETrikeV
-------|---------
![EV3way](wiki/images/EV3way.png)[EV3way組立図](https://sourceforge.net/p/etroboev3/wiki/Home/attachment/EV3wayET03.pdf) | ![ETrikeV](wiki/images/ETrikeV.png)[ETrikeV組立図](https://sourceforge.net/p/etroboev3/wiki/Home/attachment/ETrikeVAlpha2.pdf)


上記モデルの組立には、以下のキットが必要です：
 * #45544「教育版レゴ マインドストームEV3 基本セット」 一式
 * #45502「EV3 インタラクティブサーボモーターL」 1個  
　　　　　（基本セットに2個入っており、合計3個必要です）
 * 「ETロボコン用EV3アップグレードキット」 1セット  
　　　　　（#9648「教育用レゴ マインドストームNXT 拡張セット」または  
　　　　　　#9695「教育用レゴ マインドストームNXT 拡張セットV2」に入っている  
　　　　　　87911「Tyre Φ81.6 X 15」が2個と2903「Rim Φ61.6 X 13.6」が2個セットになっています。  
　　　　　　これらは、従前よりNXT走行体で利用されていたタイヤと同じものです。）

サンプルプログラム
---
走行体を動かすサンプルプログラムを用意しています。
開発環境の構築が成功しているか、プログラムをコンパイルして動かしてみましょう。[more...](sample_program)
