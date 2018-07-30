## はじめに
<img src="images/Setting.jpg" alt="Setting" style="width:300px;height:auto;">

* 「設定」から各種設定を行うことが出来ます。
* スイッチをOnにすることで該当機能を使用できる状態になります。
* 設定内容は自動で保存されます。
* Token・IDの確認方法は[Token・IDの取得方法について](GetTokenAndId)をご確認ください。

## DiSpeak
<img src="images/SettingDiSpeak.jpg" alt="SettingDiSpeak" style="width:300px;height:auto;">

* ウィンドウの「閉じる（×）」の設定  
  Onにすることで×をクリックした際、アプリを終了させることができます。
  Offにした場合は×をクリックしても終了せず、タスクトレイに格納されます。アプリを終了させる場合はタスクトレイのDiSpeakを右クリックし、「終了する」を選択してください。
* ウィンドウのサイズ・位置を保存する？  
  ウィンドウのサイズ、および位置を保存する場合はOnにしてください。
* DiSpeakの起動と同時に読み上げを開始する？  
  DiSpeakを起動した際、自動的に読み上げを開始させたい場合はOnにします。
  もし棒読みちゃんのディレクトリを指定していた場合、読み上げ開始と同時に棒読みちゃんも起動します。
* 自分のチャットを読み上げる？  
  Onにすることで自分が送ったチャットを読み上げる設定に、Offで読み上げない設定になります。
* 自分以外のチャットを読み上げる？  
  Onにすることで自分以外が送ったチャットを読み上げる設定に、Offで読み上げない設定になります。

## Discord
<img src="images/SettingDiscord.jpg" alt="SettingDiscord" style="width:300px;height:auto;">

* トークン  
  DiscordのTokenを記入します。Tokenの確認方法は[Token・IDの取得方法について](GetTokenAndId)をご確認ください。
* ログインする  
  トークンを記入後「ログインする」ボタンをクリックすることでDiscordへログインができます。
* ログイン済み  
  ログインが成功した場合、「ログイン済み」ボタンへ変わります。もしログアウトしたい場合はこちらをクリックすることで可能です。  
  **設定は全て初期化される** ので注意して下さい。

## DM
<img src="images/SettingDm.jpg" alt="SettingDm" style="width:300px;height:auto;">

* テンプレート - ログ  
  ログに表示されるテンプレートを設定できます。HTMLを使用することが可能です。  
  詳細については[テンプレートについて](Template)をご確認ください。
* テンプレート - 棒読みちゃん  
  棒読みちゃんに読ませるテンプレートを設定できます。  
  詳細については[テンプレートについて](Template)をご確認ください。
* スイッチについて  
  Offにすることで、該当するDMを読ませないことができます（ログにも反映されません）。

## グループDM
<img src="images/SettingGroupDm.jpg" alt="SettingGroupDm" style="width:300px;height:auto;">

* テンプレート - ログ  
  ログに表示されるテンプレートを設定できます。HTMLを使用することが可能です。  
  詳細については[テンプレートについて](Template)をご確認ください。
* テンプレート - 棒読みちゃん  
  棒読みちゃんに読ませるテンプレートを設定できます。  
  詳細については[テンプレートについて](Template)をご確認ください。
* スイッチについて  
  Offにすることで、該当するグループDMを読ませないことができます（ログにも反映されません）。

## サーバー
<img src="images/SettingServer.jpg" alt="SettingServer" style="width:300px;height:auto;">

* テンプレート - ログ  
  ログに表示されるテンプレートを設定できます。HTMLを使用することが可能です。  
  詳細については[テンプレートについて](Template)をご確認ください。
  * チャット
  * ボイスチャンネル 参加時
  * ボイスチャンネル 移動時
  * ボイスチャンネル 退出時
* テンプレート - 棒読みちゃん  
  棒読みちゃんに読ませるテンプレートを設定できます。  
  詳細については[テンプレートについて](Template)をご確認ください。
  * チャット
  * ボイスチャンネル 参加時
  * ボイスチャンネル 移動時
  * ボイスチャンネル 退出時
* スイッチについて  
  Offにすることで、該当するサーバー・チャンネル・ボイスチャットの通知を読ませないことができます（ログにも反映されません）。

## 絵文字
<img src="images/SettingEmojis.jpg" alt="SettingEmojis" style="width:300px;height:auto;">

* 絵文字を棒読みちゃんに読ませることが出来ます。
* サーバー名をクリックすることで絵文字一覧が表示されます。
* 空欄にすることで絵文字自体を読ませない、といった事も可能です。

## 棒読みちゃん
<img src="images/SettingBouyomi.jpg" alt="SettingBouyomi" style="width:300px;height:auto;">

* ディレクトリ  
  棒読みちゃんの実行ファイルを設定できます。  
  ここを設定しておくと、読み上げ開始と同時に棒読みちゃんを自動的に起動させることができます。
* IP  
  棒読みちゃんのIPを記載します。
* ポート  
  棒読みちゃんのポートを記載します。

## ブラックリスト
<img src="images/SettingBlackList.jpg" alt="SettingBlackList" style="width:300px;height:auto;">

* 特定のユーザーをブラックリストに追加することで **全てのチャット** と **サーバーのボイスチャンネルの通知** を読ませない・ログを表示させないことができます。該当するIDが見つからない場合でも登録自体は可能です。
* ユーザーIDの確認方法は[Token・IDの取得方法について](GetTokenAndId)をご確認ください。