# cloud-init-isucon/isucon2026-docker

## Overview

isucon2026の3リージョンのアプリケーション、DB、Routerを、公式のDocker Compose設定を使って単一サーバ上に構築するためのcloud-configです。
ソースコードは `/home/isucon/isucon2026-docker` に配置されます。

## Requirements

* Ubuntu 24.04 LTSを用意してください。
* Dockerイメージのビルドとベンチマーク実行のため、8GB以上のメモリーを推奨します。

## Usage

構築手順は[トップのREADME](../README.md)をご確認ください。

ブラウザでは以下のURLで動作確認できます。`${サーバのIPアドレス}` は構築したサーバのIPアドレスに置き換えてください。

```
http://app.${サーバのIPアドレス}.nip.io:18090/
```

同一サーバ内からは `http://app.127.0.0.1.nip.io:18090/` でもアクセスできます。

## Bench

サーバ内でベンチマーカーを実行します。負荷走行の前に `/api/initialize` が呼ばれ、前回の走行で追加・変更されたデータは初期状態へ戻されます。

```sh
sudo -i -u isucon
./bench
```

初期データは開発用の `small` を使用しているため、`-scale` は既定値の `small` のまま実行します。
結果JSONは標準出力、進行ログは標準エラーへ出力されます。結果をファイルへ保存する場合は以下を実行します。

```sh
./bench > result.json
```

単一VMのスペックによってはデフォルト負荷でタイムアウトするため、まずは短時間・少数ユーザーで動作確認できます。

```sh
./bench -duration 25s -users 1
```

主なオプションは以下のとおりです。

| オプション | 既定値 | 内容 |
|---|---|---|
| `-target` | `http://app.127.0.0.1.nip.io:18090` | RouterのURL |
| `-scale` | `small` | 初期データの規模。この環境では変更しません |
| `-duration` | `60s` | 負荷走行時間 |
| `-users` | `8` | asiaの初期負荷ユーザー数。海外はその1/2 |
| `-timeout` | `190s` | 初期化から走行後チェックまでの全体上限 |

正常終了時はJSONの `pass` が `true`、失格や打ち切り時は `false` になります。
単独実行では `pass: false` の場合に終了コード1を返すため、シェルの `set -e` 下で実行する際は注意してください。

## 動作確認

Multipass上のUbuntu 24.04（aarch64、4vCPU、6GBメモリー）で以下を確認しました。

* 8個のコンテナが起動し、アプリのHTTP応答が200になること
* `./bench -duration 25s -users 1` が `pass: true` で完走すること
* デフォルトの `./bench` も実行できること（この検証スペックではエラー率超過により `pass: false`）

## アプリケーションの再ビルド

ソースコードを変更した後は、以下でアプリケーションを再ビルドできます。

```sh
sudo -i -u isucon
cd isucon2026-docker
docker compose build app-asia
docker compose up -d --wait app-asia app-europe app-america
```

DBを含む初期データを削除して最初から構築し直す場合は、以下を実行してください。

```sh
cd /home/isucon/isucon2026-docker
docker compose down -v
docker compose up -d --wait
```

## 本来の設定と異なるところ

* 競技時はapp3台、DB1台、Router1台の構成ですが、この設定ではDocker Composeを使って単一サーバ上に構築しています
* 初期データは開発用の `small` です。競技時の `large` はDBだけで約18GBあります
* Docker Composeの開発環境を使用するため、CPUやメモリーなどのスペックは競技環境と異なります

## FAQ

[トップのREADME](../README.md)のFAQもご確認ください。

### プログラムの動かし方がわからない

以下をご確認ください。

* [ISUCON2026 当日マニュアル](https://github.com/isucon/isucon2026/blob/main/docs/manual.md)
* [ISUCON2026 開発環境の説明](https://github.com/isucon/isucon2026/blob/main/deploy/dev/README.md)
* [ISUCON2026 リポジトリ](https://github.com/isucon/isucon2026)

## Related

* [ISUCON](https://isucon.net/)
* [isucon/isucon2026](https://github.com/isucon/isucon2026)
