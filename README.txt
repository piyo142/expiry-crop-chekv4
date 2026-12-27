原材料使用期限 自動検品 統合版 v1

GitHub新規公開用のコードです。OCRライブラリと社内マスタは同梱していません。

1. このZIPを展開します。
2. 前回正常に動作したアプリの vendor フォルダー全体を、index.htmlと同じ場所へコピーします。
3. GitHub Desktop → File → New repository で新規リポジトリを作成。
4. index.html、app.js、sw.js、manifest.webmanifest、vendorフォルダーを新リポジトリ直下に配置。
5. Commit to main → Publish repository。GitHubの Settings → Pages → Deploy from a branch → main/(root) を設定。
6. iPad Safariで開き、写真撮影 → 自動読み取り → コード・期限確認 → 判定 → 保存 → CSV出力を確認。
7. マスタCSVは画面から読み込めます。社内マスタをGitHub Pagesで公開しないため、ZIPには同梱していません。

この版は以前成功した自動OCRの検出・回転・2段階期限OCR・先頭ゼロ削除を1つのアプリに統合しています。
ただし、四隅の透視補正ではなく明るい長方形の簡易検出です。手動範囲選択は未搭載です。
Service WorkerはHTMLとJSのみキャッシュします。OCRの完全オフライン利用は別途キャッシュ設定と実機確認が必要です。
正式な現場運用前に異なる箱・照明・傾きで読み取り精度を検証し、判定基準を確認してください。
