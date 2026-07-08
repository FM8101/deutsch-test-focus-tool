# ドイツ語テスト重点対策ツール 公開手順

## 結論

このフォルダ内の `index.html` は、静的サイトとしてそのまま公開できます。バックエンドやデータベースは不要です。

## 公開に必要なファイル

- `index.html`: 学習ツール本体
- `deutsch_test_questions.md`: 問題ドキュメント

## 推奨公開方法

### 1. Netlify Drop

最も簡単です。

1. https://app.netlify.com/drop を開く
2. `public` フォルダをドラッグ&ドロップ
3. 発行されたURLをスマホや別PCで開く

アカウントなしでも一時公開できますが、URLを固定したい場合はNetlifyアカウントが必要です。

### 2. GitHub Pages

URLを固定しやすい方法です。

1. GitHubで新しいリポジトリを作る
2. `public/index.html` をアップロードする
3. リポジトリの Settings -> Pages を開く
4. Branch を `main`、Folder を `/root` にする
5. 数分後に公開URLが発行される

### 3. Vercel

GitHub連携を使うなら簡単です。

1. Vercelで新規プロジェクトを作る
2. この `public` フォルダの中身をプロジェクトに入れる
3. Framework Preset は Other または Static を選ぶ
4. Deploy する

## 注意点

この学習ツールの成績データはブラウザ内に保存されます。別デバイスで開いた場合、成績や要復習リストは共有されません。

共有されるもの:

- 問題データ
- 文法確認
- 書き取り機能
- 印刷用問題

共有されないもの:

- 解答数
- 正解数
- 要復習リスト

成績共有まで必要なら、Google Sheetsや小さなバックエンドが必要になります。ただし今回の用途では、まず静的公開で十分です。
