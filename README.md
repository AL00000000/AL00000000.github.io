# AL00000000.github.io

ドメイン直下（https://al00000000.github.io/）に置く必要があるファイル用のリポジトリ。

- `.well-known/assetlinks.json`：Android アプリ「簡単早押しクイズ」（io.github.al00000000.hayaoshiquiz）とサイトのひも付け（Digital Asset Links）。
  Google Play にアップロードしたあと、Play Console の「アプリの署名」に出る SHA-256 も `sha256_cert_fingerprints` に追加する。
- `.nojekyll`：`.well-known` フォルダを GitHub Pages で配信するために必要。

ほかのサイト（/easy-hayaoshi-quiz/ など）はそれぞれのリポジトリから配信され、このリポジトリの影響は受けない。
