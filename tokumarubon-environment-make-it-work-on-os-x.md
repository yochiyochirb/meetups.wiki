# OS Xで「体系的に学ぶ安全なWebアプリケーションの作り方: 脆弱性が生まれる原理と対策の実践」の実習環境を構築する

## はじめに

読書会で「体系的に学ぶ安全なWebアプリケーションの作り方: 脆弱性が生まれる原理と対策の実践」(以下徳丸本) を読むことになりましたが、利用する実習環境が Windows 向けに書かれているので、そのままでは OS X で使うことができません。

参加者には OS X の人が多そうで、Windows を持っていない人もいそうなので、OS X で実習環境を利用する手順を記載します。

ただし、完全に本と同じ環境ができるわけではないので、Windows を使える人は素直に Windows を使うことをオススメします。

## 実習用仮想マシン (VM)

徳丸本では、実際の Web サーバーやメールサーバーを使って実習を行うようです。そのための仮想マシン (以下 VM) が提供されていますが、Windows VMware Player で動作させることを前提としているので、OS X ではそのまま利用することができません (※ VMware Fusion を持っていればそのまま動かせます) 。

そこで、[VirtualBox](https://www.virtualbox.org) 用に仮想マシンを再構築したものを用意しました。一応おおっぴらに再配布するのは避けたいので、入手方法は読書会の idobata 内のみに掲載します。

以下、仮想マシンを準備する手順です。

### VirtualBox のインストール

VirtualBox がインストールされていない人は、[ダウンロードページ](https://www.virtualbox.org/wiki/Downloads) の「VirtualBox xx.xx.xx for OS X hosts」から OS X 版の VirtualBox をダウンロードしてインストールしてください。

### 実習用の VM

idobata の description にある情報を元に実習用の VM を入手し、任意の場所 (デフォルトでは VirutalBox の仮想マシンは `~/VirtualBox VMs` に保存されるので、そのフォルダに保存するのが無難です。フォルダがまだ作られていなければ作成してください) に展開してください。

![directory](https://cloud.githubusercontent.com/assets/1979779/12920682/e4b7d306-cf8c-11e5-8dda-503cd5be327e.png)

展開した後、VirtualBox を起動して `wasbook.vbox` ファイルをダブルクリックすると、VirtualBox マネージャーに `wasbook` という VM が登録されます。ネットワークの構成でエラーになる可能性があるので、まだこの時点では起動しないでください。

### Host-only network のセットアップ

ホスト (OS X) からゲスト (実習 VM) に接続するためには Host-only network というものを構成する必要があります。実習用 VM は `vboxnet0` という Host-only network を利用するため、事前に用意しておく必要があります。

__注意: すでに VirtualBox を利用して Host-only network を構成している場合などは、ここに記載の手順を実行して `vboxnet0` をいじることで既存の VirtualBox ネットワーク構成が壊れる可能性があります。それを避けるには、新たに Host-only Network を追加して仮想マシン側で設定を合わせる必要があります。よくわからない場合は idobata で質問してください。__

[ネットワークのイメージ](https://idobata.s3.amazonaws.com/uploads/attachment/image/375492/94975993-ad9f-4d48-bbdc-3aacdbc2568b/image.jpeg)

以下の手順で `vboxnet0` を構成します。

1. メニューの「VirtualBox」=>「環境設定」=>「ネットワーク」=>「ホストオンリーネットワーク」
2. `vboxnet0` が存在したらそれをダブルクリック、存在しなかったら右クリックかアイコンから「ホストオンリーネットワークを追加」
3. 「アダプター」を以下の通りに設定する  
  - IPv4 アドレス: 192.168.56.1
  - IPv4 ネットマスク: 255.255.255.0
  - IPv6 アドレス: 空白
  - IPv6 ネットマスク長: 0
4. 「DHCP サーバーを有効化」をチェック  
  - サーバー アドレス: 192.168.56.100
  - サーバー マスク: 255.255.255.0
  - アドレス下限: 192.168.56.101
  - アドレス上限: 192.168.56.254
  - ※ 実際にはここで使う VM では DHCP サーバーを使わないので、「DHCP サーバーを有効化」のチェックを外していても構いません

### VM の起動

VirtualBox マネージャーの画面から、`wasbook` を選択して「起動」をクリックするか、ダブルクリックで VM を起動してください。

### ログインの確認

起動した VM のコンソールで以下を入力し、ログインしてください。

- User: root
- Password: wasbook

問題なくログインを確認できたら OK です。マウスポインターのキャプチャを解放して OS X の操作に戻るには `cmd` キーを押します。

### ping 疎通確認

VirtualBox 版の実習 VM では `192.168.56.11` を固定 IP アドレスで登録しています。いつものターミナル (Terminal.app とか iTerm 2 とか) から、以下で ping 疎通確認をしてください。

``` text
$ ping 192.168.56.11
```

問題なくレスポンスが返ってくれば OK です。

### `hosts` への登録

徳丸本では、実習用 サーバーの IP アドレスを、ホストマシンの `hosts` に登録して名前解決することが手順になっています。OS X では以下の手順で `hosts` に登録します。

``` text
$ sudo vim /private/etc/hosts
```

以下の行を最後に追加してください。

``` text
192.168.56.11 example.jp trap.example.com # tokumarubon
```

念のため疎通確認をしておきます。

``` text
$ ping example.jp
```

``` text
$ ping trap.example.com
```

### SSH ログインの確認

ターミナルから、以下で SSH 接続を試してください (パスワードも `wasbook`) 。

```text
$ ssh wasbook@example.jp
```

問題なくログインを確認できたら OK です。

### サンプル Web サイトへの接続

Web ブラウザで http://example.jp/phpinfo.php に接続します。19P の「図2-14」が出力されれば OK です。

### メールアカウントの設定と確認

メーラーにメールアカウントを設定します。Mail.app か好きなメーラーに 19P の「表2-1」アカウントを登録します。

※後述の「Fiddler 実行環境用の VM」には、必要なメールの設定を済ませた Thunderbird がインストールされているので、「Fiddler 実行環境用の VM」を利用するのであれば OS X でメーラーをセットアップする必要はないかもしれません。

Mail.app を使う場合は、「メール」 => 「アカウントを追加」 => 「その他のメールアカウント」から POP のメールアカウントを登録します。途中警告が出ますが無視してください。

「wasbook@example.jp」と「bob@example.jp」が登録できたら、19P の指示通りにメールの送受信を確認してください。

### VM のシャットダウン

利用が済んで VM をシャットダウンしたいときは、root ログインして以下を実行してください。

```text
# shutdown -h now
```

## デバッグツール Fiddler

徳丸本では Web アプリケーションデバッグ用ツールの Fiddler というものも使います。これも Windows 向けのアプリケーションなので、OS X では本に書いてある通りに導入することができません。

Fiddler は .NET Framework 上で動くアプリケーションなのですが、Mono で動く Linux や OS X 向けのものも (アルファ版ながら) 用意されています。ただ、OS X 版は実用レベルのものではないようです。あと、個人的に Mono の実行環境を OS X にインストールしたくない、という事情があります (`/usr/local/` 以下を汚したり、アンインストールが大変だったりするので) 。

したがって、実習用サーバーと同様、Linux の VM を用意して、その上で Fiddler を実行する方法とします。

※ここから上記のやり方を説明しますが、正直言うと、普段から OS X で Web の開発をするのであれば、わざわざこんな大変なことをするよりも、同様のツールである [Charles](https://www.charlesproxy.com) のライセンスを買っちゃった方が幸せになれるかもしれません。本の通りにはできなくても、やり方さえ学べば同じことができるはずだし、たぶんこの本以外でも役に立つことがあると思うので。

### Fiddler 実行環境用の VM

Fiddler 用にデスクトップ Linux VM を用意しました。[Linux Mint 17.3](http://www.linuxmint.com/) の MATE エディションというものです。入手方法は実習用 VM と同じく、idobata でのみ公開します。入手したら、実習用 VM と同様の手順で VirtualBox に登録し起動してください。

ログインのアカウントは以下です。

- User: wasbook
- Password: wasbook

Host-only Network の IP アドレスは `192.168.56.12` で固定です。

### Fiddler の起動

デスクトップに `Fiddler` というディレクトリがあるので、その中の `Fiddler.exe` を起動してください。

### Fiddler プロキシの構成

デスクトップに `Chromium` というアイコンがあるので、それを起動すると、Fiddler のプロキシが構成された Chromium が起動します。

あとは、IE が Chromium に変わっただけで、使い方は Windows 版と変わらないはずです。たぶん…

### VM のシャットダウン

Menu の「終了」からシャットダウンしてください。

### その他

- フルスクリーンの方が使いやすいと思います。`cmd + F` でフルスクリーンをトグルします
- キーボードレイアウトを英語キーボードに設定しているので、日本語キーボードの場合は「Menu」=>「コントロールセンター」=>「キーボード」からレイアウトを変更してください
- 日本語入力をしたい場合は `ctrl + space` で Mozc (Google 日本語入力の OSS 版) に切り替えることができます
- Fiddler で Response が文字化けのようになっているときは「Response is encoded and may need to be decoded before inspection. Click here to transform.」と書かれたところをクリックするとデコードできるようです
- Fiddler で Tools メニューの「Text Encode/Decode」を選択しろ、と指示があった場合、そのメニューはないですが「TextWizard」を選択すれば OK です
- [Host Only Networkの補足](https://idobata.io/ja/archives/organization/yochiyochirb/room/tokumarubon/2016-02-19#message_14453874)

### 既知の問題

- **Fiddler で「WebForms」を使って値を編集とすると必ず例外が発生してしまうようです。**しかもその状態になると終了させてもバグったプロセスがポートを握ったまま残るのか、Fiddler の正常な再起動すらできなくなるという悲しさです。そうなったら Menu の「終了」から仮想マシンの Linux 自体を再起動してください
- 徳丸本の中では上記の WebForms を使ってデータの改ざんを試す箇所があります。WebForms のように見やすくないのでちょっとやりづらい (特に日本語とかはパーセントエンコードなので) ですが、TextView を使っても同じように値の書き換えができますので、不便ですがそっちを使ってください