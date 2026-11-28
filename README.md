# 2人のカレンダー スマホだけで始める手順

## 1. Firebase(データ保管とログイン)— スマホのブラウザで
(画面が小さいときは、ブラウザのメニューで「PC版サイトを表示」にすると操作しやすいです)
1. https://console.firebase.google.com を開き、Googleでログイン →「プロジェクトを追加」(名前は自由、アナリティクスはオフ)
2. 構築 → **Authentication** →「始める」→ **メール/パスワード** を有効化(「メールリンク」はオフのままでOK)
3. 構築 → **Firestore Database** →「データベースを作成」→ ロケーション `asia-northeast1` → 本番環境モード
4. Firestoreの「ルール」タブ → 中身を全部消して `firestore.rules` の内容を貼り付け →「公開」
5. プロジェクトの設定(歯車)→ 全般 → マイアプリ → **ウェブ(</>)** を追加 → 表示される `firebaseConfig` を**コピーしておく**

## 2. GitHub Pages で公開 — スマホのブラウザで
1. https://github.com でアカウントを作成/ログイン
2. 「New repository」→ 名前は例えば `our-calendar`、**Public** →「Create」
3. 「uploading an existing file」→ このフォルダの**ファイルを全部**選んでアップロード → 「Commit changes」
   (iPhoneは「ファイル」アプリでzipをタップして解凍 → 全ファイルを選択)
4. Settings → **Pages** → Branch を `main` / `(root)` にして Save
5. 数分後に `https://ユーザー名.github.io/our-calendar/` で公開されます

## 3. 使い始める
1. 公開URLを開く → 最初に設定画面が出るので、1の5でコピーした `firebaseConfig` を貼り付けて保存(各スマホで1回だけ)
2. 「新規登録」でIDとパスワード(と表示名)を決めてログイン → 1人目は「新しく作る」で6文字の招待コードを発行
3. 2人目も同じURLを開いて設定を貼り付け → 自分のIDで新規登録 → コードを入力して参加
4. ホーム画面に追加
   - iPhone: Safariで共有ボタン →「ホーム画面に追加」
   - Android: Chromeのメニュー →「ホーム画面に追加」

## メモ
- Gmailは不要です。IDとパスワードで2人のアカウントを区別します(別のスマホでも同じIDでログインできます)。
- 表示ON/OFF(デートだけ隠す等)は端末ごとの設定で、相手には影響しません。
