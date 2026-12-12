# ウイスキー比較レーダーチャート

7銘柄のウイスキーを比較する、ビルド不要の静的Webアプリです。index.htmlをブラウザーで開いて使えます。ログイン、APIキー、サーバー、外部ライブラリは不要です。利用データはブラウザー内だけで処理し、選択状態は保存しません。

## 無料で公開する方法

リポジトリ：https://github.com/mizukiinnz-dot/whisky-radar

公開状態：未公開。GitHub連携のファイル作成APIが403 Resource not accessible by integrationを返したため、アップロードは未完了です。所有者のリポジトリ管理権限は確認できましたが、連携アプリの書き込み権限は別に必要です。普段のブラウザーからアップロードし、Pagesを有効にできます。

GitHub公式資料（2026-12-12確認）では、GitHub Freeの公開リポジトリでGitHub Pagesを利用できます。独自ドメインや有料プランは必要ありません。
https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages

1. GitHubで新しい公開（Public）リポジトリ `whisky-radar` を作成します。ソースも一般公開されます。
2. このフォルダーの `index.html`、`.nojekyll`、`README.md`、`TEST-RESULTS.md` をリポジトリのルートに配置してmainブランチへコミットします。
3. リポジトリの Settings → Pages → Build and deployment で Source を Deploy from a branch にし、main / (root) を選んで保存します。
4. デプロイ完了後、Pages画面に表示された実際のHTTPS URLを開きます。HTTPSの設定が表示される場合は有効にします。
5. サインアウトしたブラウザーで表示と操作を確認します。別端末・別ネットワークでも確認し、URLと結果をこの資料に追記します。

公開設定の公式手順：
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

更新：index.htmlを差し替えてmainへコミットし、Pagesのデプロイ成功を確認します。
公開停止：Settings → Pages で Unpublish site を選び、公開URLからアクセスできなくなったことを確認します。サイトを停止しても公開リポジトリのソースは公開されたままです。

## 元のHTMLからの変更

- 提供された7銘柄の名称・数値・色・説明、フィルター、SVGチャート、選択処理、レイアウトを維持。
- ページ末尾に、主観的評価であること、品質順位ではないこと、製品・エディション未特定による度数や風味の違いを明記。
- 銘柄総数の表示をデータから自動生成。
- ページ説明のメタ情報を追加。
- 公開用のファイル名をindex.htmlとし、.nojekyllと本資料・検証記録を同梱。

将来のデータ修正はindex.htmlのRAW配列で行います。今回の対象は7銘柄のみです。評価と説明は参考情報であり、メーカーの公式情報ではありません。

## 検証と制限

JavaScript構文と23項目のロジック検証に合格しました。詳細はTEST-RESULTS.mdを参照してください。ブラウザーのローカルファイル操作が環境のセキュリティ制限で拒否されたため、画面操作、スマートフォン表示、実機Safari等は未検証です。公開URL上の受入確認も未実施です。実装完了と公開完了は区別しています。

外部CDN、外部フォント、画像、解析、広告、API通信、認証情報は含めていません。添付の原本は変更せず、公開用コピーを編集しました。


