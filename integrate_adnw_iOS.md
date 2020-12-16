## アドネットワーク別導入方法

アドネットワークフォルダは、/proj.ios_mac/iOS/adfurikunにあります。<br>
[SDK導入ページ](https://git.gree-dev.net/ren-fujii/ADF_manual_Cocos/wiki/integrate_iOS)で「adfurikun」フォルダを導入した場合は全てのアドネットワークが導入されます。<br>
必要に応じて「adfurikun/adnetworks」フォルダ内のアドネットワークを削除してください。<br>
 
Xcodeの Build Phases > Link Binary With Librariesに必要なFrameworkを追加する必要があります。<br>
[Framework情報](https://git.gree-dev.net/ren-fujii/ADF_manual_Cocos/wiki/iOS#導入するsdkごとの設定するframework情報)ページ以下を参考に追加して下さい。