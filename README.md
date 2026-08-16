# icloud-photo-organizer

iCloud写真を、撮影日ごとの `YYYYMMDD` フォルダに自動で振り分けながらダウンロードする、Google Colab用ノートブックです。

PCやスマホに**何もインストールせず**、ブラウザだけで使えます。

## これは何をするものか

- Apple ID(メールアドレス＋パスワード＋2ファクタ認証コード)でiCloudにログインします
- iCloud写真ライブラリの全写真・動画の撮影日時を読み取り、`YYYYMMDD` フォルダに仕分けしながらダウンロードします
- 仕分けが終わったら、以下のどちらかを選んで保存できます
  - **PCに直接ダウンロード**(ZIP形式でブラウザからダウンロード)
  - **Googleドライブに保存**(フォルダ構成そのままでコピー)

iCloud側の写真は削除・変更されません。ダウンロード(コピー)するだけです。

## 動作環境

- Webブラウザ(Google Chrome推奨)
- Googleアカウント(Google Colabを使うために必要)
- iCloud写真が有効なApple ID

ローカルへのインストールは一切不要です(Python・Node.js・iCloud for Windows等、何も入れる必要がありません)。

## 使い方

1. 以下のリンクをクリックして、Google Colabでノートブックを開きます。

   [Open in Colab](https://colab.research.google.com/github/basel5freedom/icloud-photo-organizer/blob/main/icloud_colab_downloader.ipynb)

   (Googleアカウントへのログインを求められたら、ログインしてください)

2. ノートブック内のセルを、**上から順番に**実行します(各セルの左側の ▶ ボタンをクリック、または `Shift + Enter`)。

3. 「1. Apple IDでログイン」のセルで、Apple IDのメールアドレス・パスワード・(必要であれば)2ファクタ認証コードを入力欄に入力します。

4. 「3. ダウンロード＋撮影日ごとの振り分け」のセルを実行すると、写真の仕分けが始まります(枚数が多いと数分〜数十分かかります)。

5. 「4. 保存先を選んで実行」で、**4-A(PCへダウンロード)** または **4-B(Googleドライブへ保存)** のどちらかのセルを実行します。

詳しい手順・つまずきやすいポイントの解説は、note記事([こちら](https://note.com/basel5/n/n656ffa6f2dec))にまとめています。

## 注意事項

- このノートブックは [pyicloud](https://github.com/picklepete/pyicloud) というApple非公式のライブラリを使用しています。Apple側の仕様変更で、予告なく動作しなくなる可能性があります。
- Apple IDのパスワードは、**必ず `colab.research.google.com` から開いた正規のノートブック上でのみ**入力してください。入力した内容はその場限りのColab実行環境内でのみ使われ、どこにも保存されません。
- 短時間に何度もログインを繰り返すと、Apple側に不審なアクセスとして検知される場合があります。

## 自分好みにカスタマイズしたい場合

このノートブックはPythonで書かれているため、[Claude Code](https://www.anthropic.com/claude-code) などのAIコーディングツールを使えば、プログラミング未経験でも比較的簡単にカスタマイズできます。具体的な手順はnote記事で解説しています。

## ライセンス・免責事項

本ツールは自己責任でご利用ください。動作保証・個別サポートは行っておりません。
