
NukoMaskは動作検証が十分ではありません。動作検証のため、テスターを募集します。
テスターの方には、テスト用に内部通貨を500NUKOと、ERC20トークン（MOGAMINを予定）を10MOGAづつ支給します。配布したNUKOとMOGAはそのまま所有していただいて構いません。

※NukoMaskは、イーサリウム向けのブラウザ拡張MetaMaskをNekoniumネットワーク向けにカスタマイズしたものです。
Nekoniumのネットワークに接続し、MetaMaskと同等の機能を提供します。





##  参加条件

以下の条件を満たす方が参加できます。[Discord](https://discord.gg/C8mJg44)のgeneralチャンネルで参加表明をしてください。
参加人数は10名を予定しています。

* MetaMaskの使用したことがあり、内部通貨やトークンの送受信ができること。
* NekoniumのDiscordに参加していること。
* テスト中に発生するあらゆる損害について、開発、運営、その他第三者に保証を求めないこと。
* NukoMaskに発生する不具合らしき挙動を報告すること。

参加表明を確認した後に、自身のブラウザにNukoMaskをセットアップしていただき、そのアカウントにNUKOとトークンを配信します。


## テスト項目
以下の点について、不具合等を報告をしてください。

* NUKO・トークンの送受信機能の不具合
* 秘密鍵の取り扱い
* MetaMaskとの意図しない相互作用
* 表示の乱れ
* その他不具合と思われる部分

## 想定される不具合について

テスト中には次の不具合が発生する可能性があります。

* ブラウザのクラッシュ
* 動作不良による内部通貨NUKO、トークンの消失
* NUKOの送受信失敗による消失
* NukoMaskアカウントの消失
* Web3インジェクション機能の誤動作によるブラウザ画面の乱れ

さらに、MetaMaskと共存する場合は次の問題が発生する可能性があります。

* NukoMaskへの意図しない影響によるMetaMask管理下のEthereumの消失。
* MetaMaskからの意図しない影響によるNukoMask管理下のNekoniumの消失。
* DAPPsでの意図しない動作によるNekoniumの消失。

MetaMaskをセットアップ済みの場合は、**MetaMaskのパスフレーズのバックアップを取り**、MetaMaskのネットワークをテストネットに切り替えるか、一時的に機能を停止することをお勧めします。


## DAppsについて

DAppsのためのスクリプトインジェクション機能のテストや、コードレビューをしてくださる方には、追加で500NUKOを支給します。

NodeJSとweb3.js、ChromeExtensionの実装に関する知識が必要です。参加表明時に、スキルがあることを明言してください。

NukoMaskがウェブページに挿入するインスタンスは、window.NukoMask変数にあります。次のコードでNukoMaskが有効であるかを知ることができます。

```
if(window.NukoMask){
	var web3=window.NukoMask.web3
}else{
	console.log("NukoMask not exist.");
}
```

このインスタンスはMetaMaskとは独立しており、共存が可能（なはず）です。
インジェクションスクリプトのソースコードは、以下のURLを参照してください。

https://github.com/nekonium/NukoMask/blob/master/app/scripts/inpage.js

https://github.com/nekonium/NukoMask/blob/master/app/scripts/metamask-controller.js


## セットアップ方法

1. [リリースページ](https://github.com/nekonium/NukoMask/releases)``から、NukoMaskのブラウザにあわせたzipファイルをダウンロードしてください。chromeの場合は、*****-chrome.[version].zipです。
2. zipファイルを展開して下さい。
3. chromeのメニューから、その他ツール→拡張機能を選択するか、アドレスバーに"chrome://extensions/"を入力して拡張機能の設定を開きます。
4. 右上のデベロッパーモードをONにします。パッケージ化されていない拡張機能を取り込むを選択して、zipファイルを展開したディレクトリを指定します。
5. NukoMaskがChrome拡張に取り込まれ、アドレスバーの横に黒Nukoja![](https://github.com/nekonium/NukoMask/raw/master/app/images/icon-16.png)が現れます。
6. アイコンを押すとNukoMaskのウインドウがポップアップします。使用承諾書やパスワードの入力を求められるので入力します。途中でボタンが押せなくなったときはポップアップを１度閉じてもう一度アイコンを押してください。アカウント作成時にアカウントのパスフレーズが表示されます。必ず保存してください。
7. アカウントを作成たら試用を開始してください。
8. NukoMaskを更新する場合は、アカウント内の残高を他のアドレスに送信するか、アカウントのパスフレーズ、または秘密鍵をバックアップしてください。

## その他
MOGAMINトークンのコントラクトアドレス0x734a6fc85f54e7e49394788aa7b228f68dff8951