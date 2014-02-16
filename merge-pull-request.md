# なにができるの?
このページでは、**Pull request をマージする方法**について説明しています。

# やってみよう
## 1. マージ用コメントを入力する
「Pull request(以下、PR と書きます) をマージする」というのは便宜上の表現で、正確には「**PR の送り元であるブランチ**をマージする」ことになります。

ブランチの内容が マージできる状態にまでブラッシュアップできたら、PR のトップ画面右下にある 'Merge pull request' ボタン(赤い矢印で示した部分)を押します。

![merge](https://f.cloud.github.com/assets/1979779/2178060/fa6bbad2-9654-11e3-8720-e5c60bd6cd53.png)

すると PR をマージするためのコメント欄(赤い四角で囲った部分)が開かれます。(これを押しただけではまだ PR はマージされませんのでご安心ください。)

![comment](https://f.cloud.github.com/assets/1979779/2178147/84a7e6c6-965a-11e3-8739-71d56ed260e1.png)

出てきたコメント欄には、デフォルトでは PR のタイトルがそのまま入力されています。よちよち.rb においては、特に必要がなければ、この欄は変更しなくても問題ありません。

## 2. マージする
'Confirm merge' ボタン(赤い矢印で示した部分)を押して、マージしましょう。

![confirm](https://f.cloud.github.com/assets/1979779/2178085/26762f9e-9656-11e3-8aeb-51033b76d08d.png)

正常にマージが完了すると、PR は自動的に close されます。

リモートブランチは ふつうは再利用するようなものではないので、PR の close 後に出てくる 'Delete branch' ボタン(赤い矢印で示した部分)を押して、ただちに削除してしまいましょう。

![closed](https://f.cloud.github.com/assets/1979779/2178120/8ed9b950-9658-11e3-8a96-3db664d6a8b2.png)

以下のとおり、無事にリモートブランチが削除できました。

![deleted](https://f.cloud.github.com/assets/1979779/2178121/8fd19f80-9658-11e3-8f17-417b33430e12.png)

おめでとうございます!! これで、あなたは見事に master の歴史に名を残せたのです。

長らくの作業、お疲れ様でした!

[←前の手順のページへ](https://github.com/yochiyochirb/meetups/wiki/send-pull-request)
