# OpenClaw 導入要件定義書

## 1. 概要

ローカルLLMを活用したセルフホスト型AIエージェント「OpenClaw」を新PC（RTX 5070 Ti搭載）に導入する。スマホ・別PCからリモートで制御できる24/7エージェント環境を構築する。

---

## 2. システム構成

```
[スマホ / 別PC]
      ↓ Telegram（チャットの送受信）
[Docker: OpenClaw gateway]
      ↓ localhost
[Ubuntu WSL2: Ollama + glm-4.7-flash]
      ↓ GPU推論
[RTX 5070 Ti]
```

### Web UI アクセス（任意）
```
[スマホ / 別PC]
      ↓ Tailscale VPN
[OpenClaw Dashboard :3000]
```

---

## 3. ハードウェア要件

| 項目 | 仕様 |
|------|------|
| PC | 新PC（RTX 5070 Ti / VRAM 16GB） |
| OS | Ubuntu 22.04（WSL2） |
| 既存環境 | Ollama・Tailscale・Docker導入済み想定 |

---

## 4. ソフトウェア要件

### 4-1. OpenClaw
- インストール方式：**Docker Compose**（セキュリティ分離のため）
- イメージ：`ghcr.io/openclaw/openclaw:latest`
- Node.js：22.12.0以上（Dockerイメージに含まれる）

### 4-2. ローカルLLM
- ランタイム：**Ollama**（Ubuntu WSL2側で稼働）
- モデル：**glm-4.7-flash**（30B-A3B MoE、198Kコンテキスト）
- 選定理由：16GB VRAMに収まるMoEモデル、Ollama公式推奨、エージェントタスクの安定性

### 4-3. Ollamaコンテキスト設定
- 最低32K、推奨64K以上（OpenClawのシステムプロンプト単体で17,000トークン）

### 4-4. ブラウザ
- **Docker内Chromium**（Playwright経由）をOpenClaw専用ブラウザとして使用
- ホストのChromeとは完全分離し、Googleアカウントには一切ログインしない

---

## 5. リモートアクセス要件

### 5-1. チャンネル
- **Telegram**を主要チャンネルとして使用
- スマホ・PC両対応
- Telegramサーバーが中継するためTailscaleは不要

### 5-2. Web UI（任意）
- Tailscale経由で `http://<TailscaleIP>:3000` にアクセス
- ダッシュボード・デバッグ用途

---

## 6. セキュリティ要件

### 6-1. Telegramアクセス制御（必須）
- 自分のTelegram IDのみをホワイトリストに登録
- `openclaw.json` に以下を設定：
```json
"channels": {
  "telegram": {
    "allowedUserIds": ["自分のTelegram ID"]
  }
}
```
- Telegram IDは @userinfobot で確認

### 6-2. Dockerボリュームの最小権限（必須）
- workspaceは専用ディレクトリのみマウント
- ホームディレクトリ全体のマウントは禁止
```yaml
volumes:
  - ~/.openclaw:/root/.openclaw:rw
  - ~/openclaw/workspace:/root/workspace:rw
  # ~/ をそのままマウントしない
```

### 6-3. ブラウザ分離（必須）
- ホストのChromeはOpenClawから完全隔離
- Docker内ChromiumにはGoogleアカウントをログインしない
- ブラウザ操作プラグインは使用時のみ有効化

### 6-4. Dockerセキュリティ設定（推奨）
- non-rootユーザーで実行（公式イメージはデフォルトで対応済み）
- 不要なポートは外部に公開しない

---

## 7. ユースケース

| ユースケース | 操作 |
|-------------|------|
| タスク指示 | Telegramからテキスト送信 |
| ファイル処理 | workspace内のファイルを指定して操作 |
| Web情報収集 | Docker内ChromiumでWebスクレイピング |
| コード実行 | シェルコマンドをエージェントが実行 |
| ダッシュボード確認 | Tailscale経由でWeb UIにアクセス |

---

## 8. 導入手順（概要）

1. Dockerインストール確認・セットアップ
2. Telegramボット作成（@BotFather）・トークン取得
3. OpenClawリポジトリのクローンとDocker起動
4. Ollama接続設定（WSL2ホストIPを指定）
5. Telegramチャンネル接続
6. セキュリティ設定（Telegram IDホワイトリスト・ボリューム設定）
7. Docker内Chromiumのインストール（ブラウザ操作が必要な場合）
8. 動作確認

---

## 9. 制約・注意事項

- RTX 5070 Ti（VRAM 16GB）ではglm-4.7-flashが現実的な上限モデル
- 将来MacBook Air M5（24GB）を導入した場合はqwen3-coder:32bへの移行が可能
- OpenClawはバージョンアップが頻繁なため `docker compose pull` で定期更新を推奨
- ブラウザ操作でDRM保護コンテンツの再生は不可（エージェント用途では不要）

---

*作成日：2026-04-06*
