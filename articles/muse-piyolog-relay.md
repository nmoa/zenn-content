---
title: "Museからぴよログを見られるようにしてみた"
emoji: "🍼"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["muse", "piyolog", "cloudflare", "cloudflareworkers"]
published: true
---

## 概要

先日、第二子が生まれ、絶賛ぴよログ活用中です。

Xを眺めていたら、ぴよログのデータをMuseに読ませているというポストを見かけたので、早速自分でも試してみました。
少しハマったので、解決方法をメモしておきます。

## ぴよログのデータフィード

ぴよログには[データフィード](https://www.piyolog.com/app/piyolog/data_feed/ja/index.html)という機能があり、最近の育児記録をAPI経由でJSON形式で取得できます。

ぴよログのアプリの「設定 → データフィード」からフィードを作成すると、以下のような形式のURLが発行されます。

```text
https://feed.piyolog.com/v1/feed/{period}/{feed_id}/{secret}
```

このURLに`GET`リクエストを送るだけで、ミルクやおむつなどの記録を取得できます。
URL自体が認証情報になっているため、取り扱いには注意が必要です。

## Museから直接データフィードにアクセスしてみる

Museにぴよログのデータフィードを読ませたいと伝えたところ、`secret`の部分だけをMuseのセキュアストレージ（Secure Vault）に登録しておき、リクエストを送る際にURLを組み立てるという方法を提案されました。

これでイケそうだなと思ったのですが、実際にやってみるとぴよログから`404`が返され、データを取得できませんでした。

Museに原因を調べてもらったところ、自分の環境（2026年12月時点）では以下のような挙動でした。

- Museは登録したシークレットの代わりにプレースホルダをAIに渡し、HTTPリクエストの送信時に実際の値に置換する
- ダミーのシークレットで試すと、URLパスではプレースホルダが置換されず、そのまま送信された
- 一方で、HTTPヘッダーにシークレットを指定した場合は正常に置換された

## Cloudflare Workersで中継する

HTTPヘッダーならシークレットを置換できたので、Cloudflare Workersで中継サーバを作り、MuseからはHTTPヘッダーで認証することにしました。

```text
Muse
  ↓ GET /records（認証ヘッダー付き）
Cloudflare Access
  ↓ 認証成功
Cloudflare Workers
  ↓ GET（シークレットに登録したフィードURL）
ぴよログのデータフィード
```

### 中継サーバ

ソースコードはこちらです。

https://github.com/nmoa/piyolog-relay

Workerに用意したエンドポイントは`GET /records`だけです。リクエストを受け取ると、シークレット（`PIYOLOG_FEED_URL`）に登録したフィードURLにアクセスし、取得したデータをそのまま返します。

これにより、Muse側ではぴよログのフィードURLを保持する必要がなくなります。

### Cloudflare Accessによる認証

誰でも中継サーバにアクセスできると困るので、[Cloudflare Access](https://developers.cloudflare.com/workers/configuration/cloudflare-access/)でクライアント認証をかけています。

今回は[Service Token](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)を発行し、そのトークンでのみアクセスできるようにWorkerに対するAccessポリシーを設定しました。

Service Tokenを使用する場合は、以下の2つのHTTPヘッダーを指定してリクエストを送信します。

```http
GET /records
CF-Access-Client-Id: <Client ID>
CF-Access-Client-Secret: <Client Secret>
```

Cloudflare Accessで認証されてからWorkerが実行されるため、Worker自体には認証処理を実装していません。

:::message alert
今回のWorkerを利用する際は、必ずCloudflare Accessで保護してからフィードURLを登録してください。プレビューURLも保護対象に含める必要があります。
:::

### Muse側の設定

MuseにCloudflare AccessのService Tokenを使って中継サーバの`/records`にアクセスするよう依頼しました。
Client SecretはMuseのセキュアストレージに登録し、カスタムコネクタを使って`CF-Access-Client-Secret`ヘッダーに設定しています。Client IDは`CF-Access-Client-Id`ヘッダーに直接指定しています。

これで無事、Museからぴよログのデータを取得できるようになりました。

## まとめ

ぴよログのデータフィードにMuseから直接アクセスするとうまくいかなかったため、Cloudflare WorkersとCloudflare Accessを使って回避してみました。

本来は中継サーバを挟まずに済むはずなので、今後Muse側でURLのパス部分へのシークレットの埋め込みができるようになったら、その時は中継サーバも不要になりそうです。
