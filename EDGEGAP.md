# Edgegap で公開する手順

## 全体像
- サーバー: Linux ヘッドレスビルド → Docker イメージ → Edgegap の「アプリバージョン」
- クライアント: WebGL(https のページ)。接続先はデプロイごとに変わるので、URL のクエリで渡す
  `https://<ページ>/?host=<request_id>.pr.edgegap.net&port=<External Port>`
- 1デプロイ = 1ルーム。全員が抜けるとサーバーが自分でデプロイを止める(`DedicatedServerLifecycle`)

## 1. Linux サーバーをビルド
- `Build > 3. Build Linux Server`(`ServerBuildTools.cs`)で `Build/Server/` に出力
- イメージを小さくしたい場合は、先にサーバー専用コピーで `Build > 2. Apply Server Slimming` を使う

## 2. Docker イメージを作って Edgegap のレジストリへ
フォルダ構成: `Dockerfile.edgegap` と `Server/`(ビルド一式)を同じ場所に置く

    docker login registry.edgegap.com
    docker build --platform linux/amd64 -f Dockerfile.edgegap -t registry.edgegap.com/<PROJECT>/<NAME>:v1 .
    docker push registry.edgegap.com/<PROJECT>/<NAME>:v1

`<PROJECT>` とログイン情報は、ダッシュボードの Container Registry に表示される。タグは毎回変える。

## 3. ダッシュボードでアプリとバージョンを作る
- Image: 上のイメージ/タグ
- Port: 名前 `gameport` / `7777` / プロトコル **WS** / **TLS Upgrade を ON**
- Resources: まず 1 vCPU / 2 GB 程度で試し、ログを見て調整(ゲームのデータが大きい)
- Max duration: テスト中は 60 分など(最後の安全装置)
- Restart policy: Never
- 環境変数(任意): `FIRST_JOIN_TIMEOUT_S`(既定 300)、`EMPTY_TIMEOUT_S`(既定 120)

## 4. デプロイして接続先を控える
- ダッシュボードのバージョン画面で Deploy → 近い場所を選ぶ → Ready になるまで待つ
- **Host URL**(`<request_id>.pr.edgegap.net`)と **External Port** を控える。ポートは毎回変わる。
- 起動直後の数秒は接続を拒否されることがある(502)。少し待って再読み込み。

## 5. クライアント(WebGL)
- `UNETSecureWebSockets.jspre` を `Assets/Plugins/` に入れてからビルド
- ページを開く: `https://<ページ>/?host=<Host URL>&port=<External Port>`
  (https のページでは自動で本番ポート扱いになり、`port=` の値が使われる)
- 友達にも同じ URL を渡す

## 6. うまくいかないとき
| 症状 | 原因の候補 |
|---|---|
| コンソールに `ws://...` がブロックされた(Mixed Content) | jspre が効いていない → SETUP.md の方法B |
| `ERR_CONNECTION_REFUSED` / 502 | 起動直後、または Host/Port が違う。IP ではなくホスト名を使う |
| `ERR_CONNECTION_CLOSED` | TLS Upgrade が OFF、またはポートが違う(7777 / WS) |
| サーバーが勝手に止まる | 参加が遅い/全員退出 → タイムアウト。環境変数で延長 |
| サーバーが起動しない | Edgegap のデプロイのログで、足りない共有ライブラリを確認 → Dockerfile に追加 |

## 7. 注意
- Edgegap の API トークンは、ゲームのクライアントにもサーバーのイメージにも入れない。
- 環境変数をログに出さない(自己停止用のトークンが含まれる)。
- 無料枠は同時に動かせるデプロイが1つ。テスト前に他のデプロイを止める。
