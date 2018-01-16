Token・IDの取得方法
=====

## はじめに
各種IDを得るには「開発者モード」にしておく必要があります。

1. Discordの左下にある歯車マークから「ユーザー設定」を開きます。  
    <img src="images/UserSetting.jpg" alt="UserSetting">
1. 「テーマ」を選択し、最下部に表示されている「開発者モード」にチェックを入れます。  
    <img src="images/DeveloperMode.jpg" alt="DeveloperMode">
1. 「完了」を押すことで開発者モードが有効化されます。
1. もし有効化されてない場合は`Ctrl + Rキー`で画面更新をしてください。

## Token
1. Discord上で`Ctrl + Shift + Iキー`を入力。
1. Developer Toolsが起動しますので「Application」タブを選択。
1. 「 Storage ＞ Local Storage ＞ https://discordapp.com 」を選択。
1. 恐らく最下部に「token」があるので、これを使用します。

※tokenの最初と最後にある「"」は必要ありません。英数字・ドット・ハイフンのみ使用します。
<img src="images/Token.jpg" alt="Token">

## ユーザーID
1. 「ダイレクトメッセージ」一覧、もしくは「フレンド」一覧にてIDを取得したいユーザーを右クリックします。
1. 「IDをコピー」をクリックすることで、IDの取得ができます。

<img src="images/DmId.jpg" alt="DmId">

## サーバID
1. 「サーバ」一覧にてIDを取得したいサーバを右クリックします。
1. 「IDをコピー」をクリックすることで、IDの取得ができます。

<img src="images/ServerId.jpg" alt="ServerId">

## サーバチャンネルID
1. 「サーバチャンネル」一覧にてIDを取得したいサーバチャンネルを右クリックします。
1. 「IDをコピー」をクリックすることで、IDの取得ができます。

<img src="images/ChannelId.jpg" alt="ChannelId">