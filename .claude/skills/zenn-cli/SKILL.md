---
name: zenn-cli
description: Zenn CLI（zenn-cli）でZennの記事（article）・本（book）をローカル管理する操作ガイド。セットアップ（npm install zenn-cli / zenn init）、記事・本の新規作成（zenn new:article / new:book）、プレビュー（zenn preview）、Front Matter（title/emoji/type/topics/published/published_at）や config.yaml の書き方、公開・公開予約・更新・削除の手順を扱う。Zennの記事や本を書く・作る・直す・公開する・プレビューする・一覧を見る、slugやFront Matterを確認する、といった依頼では、Zennや zenn-cli と明示されていなくてもこのスキルを使うこと。
---

# Zenn CLI の操作ガイド

出典: <https://zenn.dev/zenn/articles/install-zenn-cli> / <https://zenn.dev/zenn/articles/zenn-cli-guide>（2本とも 2022-12〜2024-09 更新。迷ったら原典を再確認する）

## 全体像

- CLI の役割は **ローカルでの執筆補助**（雛形作成・プレビュー）だけ。**公開・更新は、Zenn と連携した GitHub リポジトリの登録ブランチへ push** して同期（デプロイ）させる。CLI に publish コマンドは無い。
- **削除は CLI でも git でもできない**。zenn.dev のダッシュボードから行う（`articles/` `books/` のファイルを消しても zenn.dev 上には残る）。
- 記事・本の同一性は **slug（記事はファイル名、本はディレクトリ名）** で決まる。slug を変えると別コンテンツとして作られる。

## コマンドの選び方

実行ランナーはリポジトリに合わせる（`package-lock.json` なら `npx`、`bun.lock` なら `bunx`）。以下は `npx` 表記。

| やりたいこと | コマンド |
|---|---|
| 初回セットアップ（ディレクトリ作成） | `npx zenn init` |
| CLI 更新 | `npm install zenn-cli@latest` |
| 記事の雛形 | `npx zenn new:article [--slug S --title T --type tech\|idea --emoji E]` |
| 本の雛形 | `npx zenn new:book [--slug S]` |
| ブラウザでプレビュー | `npx zenn preview [--port 3000] [--no-watch]` |
| 公開 / 更新 | md を編集 → commit → 連携ブランチへ push |
| 削除 | ダッシュボードで手動 |

## セットアップ

前提: Node.js 14 以上（記事執筆時点の要件。最新要件は原典で確認）。Zenn と GitHub リポジトリの連携は事前にしておくのが推奨。

```
npm init --yes          # 未初期化のディレクトリのみ
npm install zenn-cli
npx zenn init           # README.md / .gitignore / articles/ / books/ を作成
```

既に `package.json` に `zenn-cli` がある場合は `npm install`（bun なら `bun install`）と `npx zenn init` だけでよい。

## 記事（article）

- 1記事 = `articles/<slug>.md` の1ファイル。`articles/` 直下に置く必要がある。
- `articles/` が無ければ先に `npx zenn init`。
- `new:article` は `articles/<ランダムslug>.md` を作る。`--slug` `--title` `--type` `--emoji` で Front Matter を指定できる。
- **slug**: `a-z0-9`・ハイフン `-`・アンダースコア `_` の **12〜50字**。

### Front Matter

```yaml
---
title: ""          # 記事タイトル
emoji: "😸"        # アイキャッチ絵文字（1文字だけ）
type: "tech"       # tech: 技術記事 / idea: アイデア記事
topics: []         # タグ。["markdown", "rust", "aws"] のように指定
published: true    # false で下書き
published_at: 2050-06-12 09:03   # 任意。公開予約 / 過去日時指定
---
```

### 公開・予約・更新

- 公開: `published: true` を確認 → commit → 連携リポジトリの登録ブランチへ push。同期状況はダッシュボードのデプロイ履歴で確認する（エラーもここ）。
- コミットメッセージに `[ci skip]` / `[skip ci]` を含めると Zenn のデプロイがスキップされる。
- **公開予約**: `published: true` + 未来の `published_at`（`YYYY-MM-DD` または `YYYY-MM-DD hh:mm`、日付のみなら `00:00`、**JST**）。push すると予約状態になり、時刻が過ぎると自動公開。
- **過去日時で公開**（他ブログからの移行用）: `published_at` に過去日時。**設定は一度きりで、後から変更できない**。
- 更新: md を編集して push するだけ。slug が同じでないと別記事になる。反映には時間がかかり、未ログインではキャッシュで古い内容が見えることがある。

### 画像

(1) Zenn の画像アップロードページ（要ログイン）の URL を貼る / (2) リポジトリ内に置く / (3) Gyazo など外部サービスの URL を貼る。

## 本（book）

### ディレクトリ構成

```
books/
└── <本のslug>/
    ├── config.yaml        # 本の設定
    ├── cover.png|cover.jpeg   # カバー（推奨 500x700px）
    └── <チャプターslug>.md
```

- 本の slug は記事と同じく **12〜50字**（`a-z0-9` `-` `_`）。
- 雛形は `npx zenn new:book [--slug ...]`。以降のファイルは手で作る。
- 1冊あたり **最大100チャプター**。

### config.yaml

```yaml
title: "本のタイトル"
summary: "本の紹介文"      # 有料でも公開される
topics: ["markdown", "zenn"]   # 5つまで
published: true            # false で下書き
price: 0                   # 有料は 200〜5000（100円単位）
chapters:
  - example1
  - example2
toc_depth: 2               # 任意。0〜3。0 で目次非表示。本全体で共通
```

- `chapters` は並び順の指定（入れ子は非対応）。**ここに無いチャプターは同期されない**。
- チャプター md の名前は `a-z0-9` `-` `_` の **1〜50字** + `.md`（URL の一部になる）。Front Matter は `title`、有料本の無料公開チャプターは `free: true`（価格 0 のときは無視）。

```yaml
---
title: "チャプターのタイトル"
free: true   # 任意
---
```

### 並び順をファイル名で管理する方式

`1.intro.md` `2.foo.md` のように **`番号.slug.md`** にし、`config.yaml` の `chapters` を **空** にする。`chapters` が指定されていれば `slug.md` を、空なら `番号.slug.md` を読みにいく。同じ slug（`2.summary.md` と `3.summary.md` など）は片方しか反映されない。

### 更新・削除

更新は編集して push（本の slug = ディレクトリ名が同じであること）。削除はダッシュボードのみ。

## エージェントとしての運用ルール

- **push / commit は外向きの操作**。ユーザーの明示指示なしに実行しない。公開（`published: true` での push）と公開予約は特に確認する。
- `npx zenn preview` は終了しない常駐プロセス。バックグラウンドで起動し、デフォルトは `http://localhost:8000`。ポート競合時は `--port` で変える。
- 新規作成前に既存の slug と重複しないか、slug が 12〜50字の制約を満たすか確認する。ユーザー指定がなければ `--slug` を省略してランダム生成に任せてよい。
- 既存記事の slug（ファイル名）・本のディレクトリ名は **リネームしない**（別コンテンツ扱いになる）。
- 削除を頼まれたら、ファイル削除では zenn.dev から消えないことを伝え、ダッシュボード操作を案内する。
- `published_at` の過去日時指定は取り消せない。設定前にユーザーへ確認する。

## 記事外の補足（zenn-cli 0.5.18 の `--help` で確認済み）

上の2記事には載っていないが、`zenn --help` に存在するもの。バージョン差で変わりうるので、使う前に `npx zenn <cmd> --help` で確認する。

- `zenn list:articles` / `zenn list:books` — 一覧表示。`--format tsv|json`。エージェントが既存コンテンツを調べるときは `--format json` が扱いやすい。
- `zenn preview` の追加オプション: `--open`（ブラウザを開く）、`--host HOST`（既定 `127.0.0.1`。LAN 内公開は `0.0.0.0`）、`-p` は `--port` の短縮形。
- `zenn new:article` の追加オプション: `--published`（既定 false）、`--publication-name`（Publication 紐付け時のみ）、`--machine-readable`（作成したファイル名のみ出力。スクリプト連携向け）。
- `zenn new:book` の追加オプション: `--title` `--published` `--summary` `--price`。
- `zenn scrap` — Public API 経由で Scrap を操作。`zenn file` — Public API 経由で画像・音声を管理（`zenn image` は非推奨で `zenn file --type image` を使う）。これらの詳細は2記事に無いので、使うときは `--help` を読む。
