にゃんこガチャ Analyzer v1.0

公開方法（GitHub Pages）
1. ZIPを展開する。
2. GitHubで新しい公開リポジトリを作る。
3. index.html、app.js、engine.js、data.js、worker.js、sw.js、manifest.json、icon.png をリポジトリ直下にアップロードする。
4. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save。
5. 公開されたHTTPS URLをiPhoneのSafariで開く。共有 > ホーム画面に追加。
6. 初回はオンラインで読み込み、以降はキャッシュが残る限りオフライン利用可能。

初期値は1893185887、ネコ超人、201/202/310枚。実際の状態と異なる場合はホームで変更。
最適化画面の「前回の検証済み712回ルート」は以前の手順を再計算する。闇11、C40、B67、A106、トレジャー16、CPU15、超激レア2、青玉53。
新規探索はビームサーチによる近似解。初期状態に限り既知ルートと比較し良い方を採用。最大2000枚。闇の数を最優先。
シード検索は外部サイトで実施して取り込む。ゲームとは連携しない。端末の保存データを消すと設定も消える。

参考: 提供された NekoOptimizer-main.zip (2026-12-15), neko/normal.py, neko/rng.py。独立したJavaScript実装。元のリポジトリのライセンスファイルは確認できなかったため元コードや画像は同梱していない。公開時は第三者の権利やゲーム規約を確認すること。
