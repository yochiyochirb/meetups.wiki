# なにができるの?
このページでは、**Pull request をマージする方法**について説明しています。

# やってみよう
## 1. マージ用コメントを入力する
「Pull request(以下、PR と書きます) をマージする」というのは便宜上の表現で、正確には「**PR の送り元であるブランチ**をマージする」ことになります。

---

ブランチの内容が マージできる状態にまでブラッシュアップし終わり、下の画像のように LGTM を2名以上のメンバーさんからもらえたら、マージ作業を開始してください。

PR のトップ画面右下にある 'Merge pull request' ボタン(赤い矢印で示した部分)を押します。

![merge1](https://cloud.githubusercontent.com/assets/1979779/3764445/4906734c-18b1-11e4-9da4-786518a50972.png)

すると PR をマージするためのコメント欄(赤い四角で囲った部分)が開かれます。(これを押しただけではまだ PR はマージされませんのでご安心ください。)

![merge2](https://cloud.githubusercontent.com/assets/1979779/3764447/490c9eca-18b1-11e4-965d-597791b2f3ab.png)

出てきたコメント欄には、デフォルトでは PR のタイトルがそのまま入力されています。よちよち.rb においては、特に必要がなければ、この欄は変更しなくても問題ありません。

## 2. マージする
'Confirm merge' ボタン(赤い矢印で示した部分)を押して、マージしましょう。

![merge3](https://cloud.githubusercontent.com/assets/1979779/3764446/490a1132-18b1-11e4-97d0-dabcbe9f9b6a.png)

正常にマージが完了すると、PR は自動的に close されます。

リモートブランチは ふつうは再利用するようなものではないので、PR の close 後に出てくる 'Delete branch' ボタン(赤い矢印で示した部分)を押して、ただちに削除してしまいましょう。

![merge4](https://cloud.githubusercontent.com/assets/1979779/3764449/491ab2da-18b1-11e4-91fd-24c269c01bc2.png)

以下のとおり、無事にリモートブランチが削除できました。

![merge5](https://cloud.githubusercontent.com/assets/1979779/3764448/490faa0c-18b1-11e4-9741-93e94260ebca.png)

おめでとうございます!! これで、あなたは見事に master の歴史に名を残せたのです。

長らくの作業、お疲れ様でした!

[←前の手順のページへ](https://github.com/yochiyochirb/meetups/wiki/send-pull-request)