# NEXORA

「今の気持ちを、映画に映す by NEXORA」というWebアプリ。気持ち・色・観たい気分・観る時間を入力すると、TMDbとiTunesと連携して気分に合う映画をおすすめする。PWA対応。

## ファイル構成
- index.html: アプリ本体（HTML/CSS/JSすべて1枚）
- fallback-movies.json: TMDb APIが使えない時用の48本のリスト
- scripts/update-fallback-movies.mjs: 上のjsonを自動更新するスクリプト
- .github/workflows/deploy-pages.yml: mainにpushすると自動でGitHub Pagesへ公開
- .github/workflows/update-fallback-movies.yml: 毎週月曜4時(JST)にjsonを自動更新

## 更新時の注意（必ず守る）
1. mainへのpushは即本番公開。pushの前に必ず私の確認を取る。
2. fallback-movies.json は手で編集しない（毎週自動で上書きされる）。
3. リポジトリは Public のまま。privateにしない。
4. ソースは誰でも見られるので、パスワードや秘密のAPIキーを書き込まない。
5. TMDB_API_KEY は GitHub Actions のSecretsで管理している。

## 作業ルール
- 変更後は、まず内容を説明し、私が動作確認してから commit と push をする。
- 日本語で説明する。
