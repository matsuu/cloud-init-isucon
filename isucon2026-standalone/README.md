# cloud-init-isucon/isucon2026-standalone

## Overview

isucon2026の3リージョンのアプリケーション、PostgreSQL、Router、HAProxyを、Dockerを使わず単一サーバのOS上に直接構築するためのcloud-configです。
公式のAnsible playbookを利用し、各言語のソースコードと実行環境も導入します。

* アプリのソース: `/home/isucon/webapp`
* 公式リポジトリのクローン: `/home/isucon/isucon2026`
* ベンチマーカー: `/home/isucon/bench`

## Requirements

* Ubuntu 24.04 LTSを用意してください。
* 全言語環境のビルドとベンチマーク実行のため、8GB以上のメモリーと30GB以上のディスクを推奨します。
* 全言語環境をソースからビルドするため、構築には時間がかかります。

## Usage

構築手順は[トップのREADME](../README.md)をご確認ください。

ブラウザでは以下のURLで動作確認できます。`${サーバのIPアドレス}` は構築したサーバのIPアドレスに置き換えてください。

```
http://app.${サーバのIPアドレス}.nip.io:18090/
```

同一サーバ内からは `http://app.127.0.0.1.nip.io:18090/` でもアクセスできます。
`asia.`、`europe.`、`america.` で始まるホスト名を使うと、各リージョンを直接指定できます。

## Bench

サーバ内でベンチマーカーを実行します。負荷走行の前に `/api/initialize` が呼ばれ、前回の走行で追加・変更されたデータは初期状態へ戻されます。

```sh
sudo -i -u isucon
./bench -target http://127.0.0.1:18090
```

初期データは開発用の `small` を使用しているため、`-scale` は既定値の `small` のまま実行します。
結果JSONは標準出力、進行ログは標準エラーへ出力されます。結果をファイルへ保存する場合は以下を実行します。

```sh
./bench -target http://127.0.0.1:18090 > result.json
```

単一VMのスペックによってはデフォルト負荷でタイムアウトするため、まずは短時間・少数ユーザーで動作確認できます。

```sh
./bench -target http://127.0.0.1:18090 -duration 25s -users 1
```

主なオプションは以下のとおりです。

| オプション | 既定値 | 内容 |
|---|---|---|
| `-target` | `http://app.127.0.0.1.nip.io:18090` | RouterのURL。上記例ではloopbackアドレスを明示 |
| `-scale` | `small` | 初期データの規模。この環境では変更しません |
| `-duration` | `60s` | 負荷走行時間 |
| `-users` | `8` | asiaの初期負荷ユーザー数。海外はその1/2 |
| `-timeout` | `190s` | 初期化から走行後チェックまでの全体上限 |

正常終了時はJSONの `pass` が `true`、失格や打ち切り時は `false` になります。
単独実行では `pass: false` の場合に終了コード1を返すため、シェルの `set -e` 下で実行する際は注意してください。

ベンチマーク前のサービス確認には以下を利用できます。

```sh
systemctl status isureal-go@asia isureal-go@europe isureal-go@america
curl http://127.0.0.1:18081/readyz
```

## 動作確認

Multipass上のUbuntu 24.04（aarch64、4vCPU、6GBメモリー）で以下を確認しました。

* 3リージョンのアプリ、Router、HAProxyがすべて `active (running)` になること
* Routerの `/readyz` が `ready: true`、アプリのHTTP応答が200になること
* VM再起動後にloopbackアドレス、DB、3アプリ、Routerが復旧すること
* `./bench -target http://127.0.0.1:18090 -duration 25s -users 1` が `pass: true` で完走すること

## サービス構成

| コンポーネント | 待受アドレス | systemd unit |
|---|---|---|
| asiaアプリ | `127.1.0.10:8080` | `isureal-go@asia.service` |
| europeアプリ | `127.2.0.10:8080` | `isureal-go@europe.service` |
| americaアプリ | `127.3.0.10:8080` | `isureal-go@america.service` |
| PostgreSQL | `127.4.0.10:5432`など | `postgresql.service` |
| Router / HAProxy | `0.0.0.0:18090` | `isureal-router.service` / `isureal-haproxy.service` |

アプリの設定は `/home/isucon/env-asia.sh`、`/home/isucon/env-europe.sh`、`/home/isucon/env-america.sh` にあります。
Go実装を再ビルドして3リージョンへ反映する例は以下のとおりです。

```sh
sudo -i -u isucon
cd webapp/go
make
sudo systemctl restart isureal-go@asia isureal-go@europe isureal-go@america
```

初期状態ではGo実装を使用します。他言語のソースと実行環境も導入されますが、このstandalone設定が用意する3リージョン同時起動用のunitはGo実装のみです。

## 本来の設定と異なるところ

* 競技時はapp3台、DB1台、Router1台の構成ですが、全コンポーネントを単一サーバへ集約しています
* 各リージョンはloopbackアドレスで分離しています。アプリからDBへの通信は実サーバ間の経路ではないため、地域間の通信遅延や帯域制限は競技環境どおりには再現されません
* 初期データは開発用の `small` です。競技時の `large` はDBだけで約18GBあります
* Routerの待受ポートはHTTP `18090` で、HTTPSは無効です
* CPUやメモリーなどのスペックは競技環境と異なります

## FAQ

[トップのREADME](../README.md)のFAQもご確認ください。

### プログラムの動かし方がわからない

以下をご確認ください。

* [ISUCON2026 当日マニュアル](https://github.com/isucon/isucon2026/blob/main/docs/manual.md)
* [ISUCON2026 Ansibleの説明](https://github.com/isucon/isucon2026/blob/main/provisioning/ansible/README.md)
* [ISUCON2026 リポジトリ](https://github.com/isucon/isucon2026)

## Related

* [ISUCON](https://isucon.net/)
* [isucon/isucon2026](https://github.com/isucon/isucon2026)
