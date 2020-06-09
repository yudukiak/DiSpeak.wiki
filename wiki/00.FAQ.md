質問等を載せていきます。

## <img src="images/1f647-1f3fb-200d-2642-fe0f.png" alt="bowing" height="25"> はじめに <img src="images/1f647-1f3fb-200d-2640-fe0f.png" alt="bowing" height="25">
***わたしはエスパーではありません！！***  
どのように読み上げないのか・どのように起動しないのか・どういった現象が起きているか、の情報を貰えないとお答えできません。
もし色々弄っても改善されない！という場合は、調べた情報を「DiSpeak内のフォーム」もしくは「[Twitter](https://twitter.com/micelle9)」にて一報ご報告ください。
お手伝いできます。

技術者が求めている情報は[技術的なお問い合わせに関するガイドライン - AWS サポート](https://aws.amazon.com/jp/premiumsupport/tech-support-guidelines/)を読めばわかります。

## DiSpeakについて不満がある
[汝機能を欲さば、プルリクへの備えをせよ。](https://www.google.com/search?q=Github+Pull+Request)

## 設定がよくわからない
本当にごめんなさい…  
Wikiを更新するのが面倒くさくて、最近手を抜いています(∩´﹏｀∩)

もし文章とか考えて頂けるのであれば、「[Twitter](https://twitter.com/micelle9)」なんかに送り付けて貰えれば書き加えます！！

## 古いバージョンで起動する
DiSpeakのショートカットが間違えているのかも…。  
自動生成されるショートカットのリンク先は以下の通りです。
```
C:\Users\ユーザー名\AppData\Local\DiSpeak\DiSpeak.exe
```

## DiSpeakが起動しない
- エラーは出ていませんか？
- ショートカットのリンク先はあっていますか？
- タスクマネージャーには存在しますか？
- タスクトレイにありませんか？
- 画面外にありませんか？
- 再度インストールしても変わりませんか？

## 棒読みちゃんが読み上げない
- `設定タブ＞サーバー`の各サーバーにある「チャットの読み上げ」をOnにしてください。Offだと読み上げません。
- `設定タブ＞DiSpeak`の「ホワイトリストを利用する？」をOffにしてください。Onだと一部に人しか読み上げません。
- DMやグループDMでも読み上げない（ログに表示されない）でしょうか。
- 棒読みちゃん単体で読み上げますか？
- DiSpeak以外のソフトでは読み上げますか？
- テンプレートやコマンド等の設定はあってますか？
- IPとポートが間違えていませんか？
- ソケット通信は`True`になっていますか？  
  基本設定(スパナアイコン)の`Socket通信`にある`01)Socket通信を使う`を`True`に設定していないと動きません。  
    <a href="images/BouyomiSettingSocket.jpg"><img src="images/BouyomiSettingSocket.jpg" alt="BouyomiSettingSocket" width="300"></a>
- エラーは出ていませんか？
- 再度ダウンロードしても変わりませんか？
- [別ソフトと干渉して棒読みちゃんが読み上げない現象 #17](https://github.com/micelle/dc_DiSpeak/issues/17)を確認しましたか？

## [Voiceroid Talk Plus](https://ch.nicovideo.jp/Wangdora/blomaga/ar126461) が読み上げてくれない
棒読みちゃんの配信者向け機能（ニコニコテレビちゃんアイコン）をONにしていると、Voiceroid Talk Plusのコマンドがうまく動かないことがあります。
そのため、配信者向け機能をOFFにしてみてください。

配信者向け機能をONにした状態で利用した場合は、棒読みちゃんの`辞書登録＞タグ＞単純置換`にある`G)`や`T)`などを削除してみてください。  
<a href="images/BouyomiSettingReplace.jpg"><img src="images/BouyomiSettingReplace.jpg" alt="BouyomiSettingReplace" height="300"></a>

## エラー等について
正直、わたしにも分からないエラー達ですが… (ㆀ˘･з･˘)

### Error: read ECONNRESET [#13](https://github.com/micelle/dc_DiSpeak/issues/13)
DiscordのAPIに接続できない場合に発生するっぽい？（[discord.jsのIssues](https://github.com/discordjs/discord.js/issues?utf8=%E2%9C%93&q=ECONNRESET)）  
もし発生した場合は『DiSpeak・パソコン・ネットワークの再起動・Tokenを再発行（Discordからログアウトして再ログイン？）』を試すと良いかも…。

### Error: connect ETIMEDOUT [#14](https://github.com/micelle/dc_DiSpeak/issues/14)
棒読みちゃんにアクセスできていないのかも？  
例えば『IPの設定を間違えている』とか『[プロキシやファイアーウォールで弾かれている](https://qiita.com/hiroqik/items/642de57372a3ab16b694)』とか『別のソフトと競合してる』とか。  
もし発生した場合は『設定を再度変更し直す』か『棒読みちゃん・パソコンの再起動』か『競合してそうなソフトを終了』を試すと良いかも…。

### 別ソフトと干渉して棒読みちゃんが読み上げない現象 [#17](https://github.com/micelle/dc_DiSpeak/issues/17)
Error: connect ETIMEDOUT #14 とほぼ同じ現象だと思います。  
対策は#17のIssuesに記載していますので、チェックしてみてください。

### Error: Can not find Squirrel [#16](https://github.com/micelle/dc_DiSpeak/issues/16)
自動更新周りのエラーっぽい？  
もし起き続けるようであれば再インストールをオススメします。

### Cannot read property 'id' of null [#27](https://github.com/micelle/dc_DiSpeak/issues/27)
discord.jsにnullを渡してるのが原因っぽい。  
もし起き続けるようであれば再設定する事をオススメします。

