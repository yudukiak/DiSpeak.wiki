## はじめに
Discordを「開発者モード」にしておく必要があります。アプリ、Webどちらも同じ操作で有効できます。

1. Discordの左下にある歯車マークから「ユーザー設定」を開きます。  
    <a href="images/UserSetting.jpg"><img src="images/UserSetting.jpg" alt="UserSetting" width="300"></a>
1. 「テーマ」を選択し、最下部に表示されている「開発者モード」にチェックを入れます。  
    <a href="images/DeveloperMode.jpg"><img src="images/DeveloperMode.jpg" alt="DeveloperMode" width="300"></a>
1. 「完了」を押すことで開発者モードが有効化されます。
1. もし有効化されてない場合は`Ctrl + Rキー`で画面更新をしてください。

## Token
[アプリ](https://discordapp.com/download)と[Web](https://discordapp.com/login)で取得方法がすこーし異なります。

### アプリ版
1. Discord上で`Ctrl + Shift + Iキー`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Network」タブを選択。
1. 検索ボックスで`/api/v6/applications`と調べ、表示された「detectable」を選択する。
1. 「Headers」タブの中に「authorization」があるので、これをコピーして使用します。  
    <a href="images/TokenNetwork1908.jpg"><img src="images/TokenNetwork1908.jpg" alt="TokenNetwork1908" width="300"></a>

### Web版（Chrome）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Network」タブを選択。
1. 検索ボックスで`/api/v6/applications`と調べ、表示された「detectable」を選択する。
1. 「Headers」タブの中に「authorization」があるので、これをコピーして使用します。  
    <a href="images/TokenWebChromeNetwork1908.jpg"><img src="images/TokenWebChromeNetwork1908.jpg" alt="TokenWebChromeNetwork1908" width="300"></a>

### Web版（Firefox）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. ツールボックスが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、ツールボックスの「ネットワーク」タブを選択。
1. 検索ボックスで`/api/v6/applications`と調べ、表示された「detectable」を選択する。
1. 「ヘッダー」タブの中に「Authorization」があるので、これをコピーして使用します。  
    <a href="images/TokenWebFirefoxNetwork1908.jpg"><img src="images/TokenWebFirefoxNetwork1908.jpg" alt="TokenWebFirefoxNetwork1908" width="300"></a>

## ユーザーID
1. 「フレンド」「ダイレクトメッセージ」「グループDM」「サーバー」などでIDを取得したいユーザーを右クリックします。
1. 「IDをコピー」をクリックすることで、IDの取得ができます。  
    <a href="images/DmId.jpg"><img src="images/DmId.jpg" alt="DmId" width="300"></a>

# 以前の取得方法
**注意：現在は以下の方法で取得出来ません。**

<details>
<summary>過去の取得方法を開く</summary>

## その1

### アプリ版
1. Discord上で`Ctrl + Shift + Iキー`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Application」タブを選択。
1. 「 Storage > Local Storage > https://discordapp.com 」を選択。
1. 「token」があるので、これをコピーして使用します。  
    <a href="images/Token.jpg"><img src="images/Token.jpg" alt="Token" width="300"></a>

### Web版（Chrome）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Application」タブを選択。
1. 「 Storage > Local Storage > https://discordapp.com 」を選択。
1. 「token」があるので、これをコピーして使用します。  
    <a href="images/TokenWebChrome.jpg"><img src="images/TokenWebChrome.jpg" alt="TokenWebChrome" width="300"></a>

### Web版（Firefox）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. ツールボックスが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、ツールボックスの「ストレージ」タブを選択。
1. 「 ローカルストレージ > https://discordapp.com 」を選択。
1. 「token」があるので、これをコピーして使用します。  
    <a href="images/TokenWebFirefox.jpg"><img src="images/TokenWebFirefox.jpg" alt="TokenWebFirefox" width="300"></a>

## その2

### アプリ版
1. Discord上で`Ctrl + Shift + Iキー`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Network」タブを選択。
1. 検索ボックスで`/api/v6/applications`と調べ、表示された「applications」を選択する（複数ある場合はどちらかを選択）。
1. 「Headers」タブの中に「authorization」があるので、これをコピーして使用します。もし無い場合はもう1つの「applications」を確認下さい。  
    <a href="images/TokenNetwork.jpg"><img src="images/TokenNetwork.jpg" alt="TokenNetwork" width="300"></a>

### Web版（Chrome）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Network」タブを選択。
1. 検索ボックスで`/api/v6/applications`と調べ、表示された「applications」を選択する（複数ある場合はどちらかを選択）。
1. 「Headers」タブの中に「authorization」があるので、これをコピーして使用します。もし無い場合はもう1つの「applications」を確認下さい。  
    <a href="images/TokenWebChromeNetwork.jpg"><img src="images/TokenWebChromeNetwork.jpg" alt="TokenWebChromeNetwork" width="300"></a>

### Web版（Firefox）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. ツールボックスが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、ツールボックスの「ネットワーク」タブを選択。
1. 検索ボックスで`/api/v6/applications`と調べ、表示された「applications」を選択する（複数ある場合はどちらかを選択）。
1. 「ヘッダー」タブの中に「Authorization」があるので、これをコピーして使用します。もし無い場合はもう1つの「applications」を確認下さい。  
    <a href="images/TokenWebFirefoxNetwork.jpg"><img src="images/TokenWebFirefoxNetwork.jpg" alt="TokenWebFirefoxNetwork" width="300"></a>

</details>