# Drive Markdown Reader

Android / PC Chrome 用の静的 PWA。サーバー側の処理は不要です。

## 1. 公開する

このフォルダの内容を HTTPS の静的ホスティング（例: GitHub Pages）に配置します。
GitHub Pages の場合、新規リポジトリに全ファイルをアップロードし、Settings > Pages > Deploy from a branch > main / root を選択します。公開 URL が発行されます。ローカル確認は `python -m http.server 8000` で起動し http://localhost:8000 を開きます。file:// では認証や PWA が動きません。

## 2. Google Cloud の設定（初回のみ）

1. https://console.cloud.google.com/ でプロジェクトを作成。プロジェクト番号を控える（プロジェクト ID とは異なる）。
2. API とサービスで Google Drive API と Google Picker API を有効化。
3. Google Auth Platform でアプリ名、サポートメール、連絡先を設定。個人アカウントの場合は External を選び、テストユーザーに自分の Google アカウントを追加する。組織アカウントでは管理者の制限があり得る。
4. Clients で Web application 型の OAuth クライアントを作成。承認済み JavaScript 生成元に公開 URL のオリジン（例 https://yourname.github.io。パスは含めない）を登録。ローカルで試すなら http://localhost:8000 も追加する。クライアント ID を控える。クライアントシークレットは不要。
5. API とサービス > 認証情報から API キーを作成。ウェブサイト制限を公開サイトの URL（例 https://yourname.github.io/*）に設定し、API 制限を Google Picker API に設定する。ローカル試験用の URL も必要に応じて追加。
6. PWA の設定ボタンから OAuth クライアント ID、API キー、プロジェクト番号を入力する。認証設定はブラウザ内に保存され、アクセストークンはメモリだけに保持する。

公式資料: https://developers.google.com/workspace/drive/picker/guides/web-picker?hl=ja

## 3. Android への追加

Chrome で公開 URL を開き、メニューから「ホーム画面に追加」または「アプリをインストール」を選択します。Google 認証がスタンドアロン画面で動かない場合は Chrome の通常タブで利用してください。

## 4. 利用方法

Driveから開く > Google アカウントを承認 > ファイルを選ぶ（.md または .markdown）。閲覧・編集を切り替え、Driveに保存で元のファイルを更新します。再読込は Drive の現時点の内容を取得します。保存直前に version を比較するため、既知の外部変更があれば上書きを停止します。ただし比較から更新の間の同時更新は防げません。

## 制限・安全性

- drive.file 権限を使用し、Picker で選択・許可したファイルだけにアクセスします。常時同期や新規作成はありません。
- 数式は KaTeX（$...$, $$...$$, \\(...\\), \\[...\\]）。一般的な Markdown、表、コードに対応。独自の定理環境や LaTeX 全機能は非対応。数式抽出は簡易方式なので特殊な構文では誤表示があり得ます。
- 外部画像はプライバシー保護のため表示しません。相対リンク・添付ファイル参照は未対応。
- Markdown の HTML は DOMPurify で無害化し、数式の信頼機能は無効化しています。描画ライブラリは外部 CDN から取得するため、厳密な社内機密用途にはライブラリを自己ホストしレビューすることを推奨します。
- オフライン時は基本画面のみ。Drive へのアクセスと数式ライブラリの初回読み込みにはネット接続が必要です。編集内容の自動保存はありません。
- JavaScript 構文チェックのみ実施済み。実際の Google 認証、Drive 更新、Android 実機のインストールは未検証です。