## はじめに
Discordを「開発者モード」にしておく必要があります。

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
1. 画面更新が完了したら、Developer Toolsの「Application」タブを選択。
1. 「 Storage > Local Storage > https://discordapp.com 」を選択。
1. どこかに「token」があるので、これを使用します。  
  **※tokenの最初と最後にある「"」は必要ありません。**  
    <a href="images/Token.jpg"><img src="images/Token.jpg" alt="Token" width="300"></a>

### Web版（Chrome）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. Developer Toolsが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、Developer Toolsの「Application」タブを選択。
1. 「 Storage > Local Storage > https://discordapp.com 」を選択。
1. どこかに「token」があるので、これを使用します。  
  **※tokenの最初と最後にある「"」は必要ありません。**  
    <a href="images/TokenWebChrome.jpg"><img src="images/TokenWebChrome.jpg" alt="TokenWebChrome" width="300"></a>

### Web版（Firefox）
1. Discord上で`Ctrl + Shift + Iキー`もしくは`F12`を入力。
1. ツールボックスが起動しますので`Ctrl + Rキー`で一度画面更新を行う。
1. 画面更新が完了したら、ツールボックスの「ストレージ」タブを選択。
1. 「 ローカルストレージ > https://discordapp.com 」を選択。
1. どこかに「token」があるので、これを使用します。  
  **※tokenの最初と最後にある「"」は必要ありません。**  
    <a href="images/TokenWebFirefox.jpg"><img src="images/TokenWebFirefox.jpg" alt="TokenWebFirefox" width="300"></a>

## ユーザーID
1. 「フレンド」「ダイレクトメッセージ」「グループDM」「サーバー」などでIDを取得したいユーザーを右クリックします。
1. 「IDをコピー」をクリックすることで、IDの取得ができます。  
    <a href="images/DmId.jpg"><img src="images/DmId.jpg" alt="DmId" width="300"></a>