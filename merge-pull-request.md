[:bow: こちらのマニュアルをよりよくするためのアンケートにご協力いただけませんか？ :bow: ](http://goo.gl/forms/BqCaOHE2OJ)

# なにができるの?
このページでは、**Pull request をマージする方法**について説明しています。

# やってみよう
## 1. マージ用コメントを入力する
「Pull request(以下、PR と書きます) をマージする」というのは便宜上の表現で、正確には「**PR の作成元であるブランチ**をマージする」ことになります。

---

ブランチの内容が マージできる状態にまでブラッシュアップし終わり、下の画像のように LGTM を2名以上のメンバーさんからもらえたら、マージ作業を開始してください。

PR のトップ画面右下にある `Merge pull request` ボタン(赤い矢印で示した部分)を押します。

![1](https://cloud.githubusercontent.com/assets/1979779/11344455/c634bcc0-9254-11e5-898b-0856c867c70a.png)

すると PR をマージするためのコメント欄(赤い四角で囲った部分)が開かれます。(これを押しただけではまだ PR はマージされませんのでご安心ください。)

![2](https://cloud.githubusercontent.com/assets/1979779/11344456/c63dd8c8-9254-11e5-9381-0e96d80e360d.png)

出てきたコメント欄には、デフォルトでは PR のタイトルがそのまま入力されています。よちよち.rb においては、特に必要がなければ、この欄は変更しなくても問題ありません。

## 2. マージする
`Confirm merge` ボタン(赤い矢印で示した部分)を押して、マージしましょう。

![2 2](https://cloud.githubusercontent.com/assets/1979779/11344457/c6640f0c-9254-11e5-8c42-c30ddacb330c.png)

正常にマージが完了すると、PR は自動的に close されます。

リモートブランチは ふつうは再利用するようなものではないので、PR の close 後に出てくる `Delete branch` ボタン(赤い矢印で示した部分)を押して、ただちに削除してしまいましょう。

![3](https://cloud.githubusercontent.com/assets/1979779/11344458/c66d5378-9254-11e5-9954-e7a23e297d35.png)

以下のとおり、無事にリモートブランチが削除できました。

![4](https://cloud.githubusercontent.com/assets/1979779/11344710/35a0915a-9256-11e5-8512-2deaded78131.png)

おめでとうございます!! これで、あなたは見事に master の歴史に名を残せたのです。

長らくの作業、お疲れ様でした!

[:bow: こちらのマニュアルをよりよくするためのアンケートにご協力いただけませんか？ :bow: ](http://goo.gl/forms/BqCaOHE2OJ)

[←前の手順のページへ](https://github.com/yochiyochirb/meetups/wiki/send-pull-request)