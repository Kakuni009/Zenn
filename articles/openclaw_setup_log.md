# OpenClaw 導入記録（完全版）

## 環境

| 項目 | 内容 |
|------|------|
| PC | 新PC（RTX 5070 Ti / VRAM 16GB） |
| OS | Ubuntu 22.04（WSL2） |
| 既存環境 | Ollama・Tailscale・Docker・SearXNG導入済み |
| 目標 | ローカルLLMを使ったセルフホスト型AIエージェントをブラウザから操作 |

---

## 事前調査・要件定義

### OpenClawとは
- セルフホスト型のパーソナルAIエージェント
- WhatsApp・Telegram・Discord等のチャットアプリ、またはWeb UIから操作可能
- オープンソース（MIT License）
- もともとClawdbot → Moltbot → OpenClawと名称変遷（2025年末〜2026年初頭に急成長）

### モデル選定
- glm-4.7-flashをOllama公式推奨モデルとして選定
- 30B-A3BのMoEモデル、198Kコンテキスト対応
- RTX 5070 Ti（VRAM 16GB）に収まる想定だったが、後に問題発生（後述）

### チャンネル選定
- 当初Telegramを検討したがセキュリティ上の懸念から却下
- **Web UI（Tailscale経由）のみ**で運用する方針に変更
- Telegramはエンドツーエンド暗号化がデフォルトではなくサーバー側で読める仕様のため

### セキュリティ方針
- DockerでOpenClawを隔離（プロンプトインジェクション対策）
- workspaceは専用ディレクトリのみマウント（ホームディレクトリ全体はNG）
- ブラウザ操作はDocker内Chromiumを専用ブラウザとして使用
- Googleアカウントはホスト側Chromeのみ、OpenClaw側には触れさせない

---

## セットアップ手順と記録

### Step 1. Docker Composeのインストール

**状況**：Dockerは入っていたがdocker compose（V2）が未インストール

```bash
docker --version   # Docker version 28.2.2 → OK
docker compose version  # unknown command → NG
```

**つまずき①**：`sudo apt install docker-compose-plugin` で `Unable to locate package` エラー

**原因**：Ubuntu標準リポジトリにDocker公式のV2プラグインが含まれていない

**解決**：Docker公式リポジトリを手動追加

```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-compose-plugin
```

**結果**：Docker Compose version v5.1.1 → OK

---

### Step 2. OpenClawリポジトリのクローン

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

**つまずき②**：`git clone` 後に `cd openclaw` を実行したら `No such file or directory`

**原因**：クローン先が `~/openclaw` でそこにいたため、`cd openclaw` は不要だった

---

### Step 3. Dockerグループへのユーザー追加

```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./scripts/docker/setup.sh
```

**つまずき③**：`permission denied while trying to connect to the Docker daemon socket` エラー

**原因**：ユーザーがdockerグループに未追加

**解決**：

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

### Step 4. セットアップウィザードの実行

`./scripts/docker/setup.sh` を再実行。ウィザードの各設問と回答：

| 設問 | 回答 |
|------|------|
| セキュリティ確認（personal-by-default） | Yes |
| Setup mode | QuickStart |
| Model/auth provider | Ollama |
| Ollama base URL | ※後述のつまずきあり |
| Ollama mode | Local |
| Default model | ollama/glm-4.7-flash:latest |
| Select channel | Skip for now |
| Search provider | SearXNG Search |
| SearXNG Base URL | ※後述のつまずきあり |
| Configure skills now? | No（Skip） |
| Enable hooks? | Skip for now |

---

### Step 5. OllamaのホストIP問題

**つまずき④**：Ollama base URLに `http://127.0.0.1:11434` を入力したが `Ollama not reachable` エラー

**原因**：DockerコンテナからのlocalhostはUbuntuホストのlocalhostではない

**対処①**：ホストIPを確認
```bash
ip route show default | awk '{print $3}'
# → 172.20.144.1
```
→ このIPでも繋がらなかった

**つまずき⑤**：`172.20.144.1:11434` でも繋がらない

**原因**：OllamaがデフォルトでloopbackのみListen（127.0.0.1のみ受け付けている）

**解決**：`OLLAMA_HOST=0.0.0.0` を設定してOllamaを全インターフェースで待ち受けさせる

```bash
sudo systemctl edit ollama
```

以下を入力して保存：
```
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

**つまずき⑥**：設定後も繋がらなかった

**原因**：`daemon-reload` を忘れていたため設定が反映されていなかった

**解決**：`daemon-reload` → `restart` の順で実行して解決

**最終的に使用したIP確認方法**：
```bash
hostname -I
# → 172.20.144.53 100.64.0.22 172.17.0.1 172.18.0.1
curl http://172.17.0.1:11434  # → Ollama is running ✅
```

DockerのデフォルトゲートウェイIPである `172.17.0.1` を使用

---

### Step 6. SearXNGのポート確認

**つまずき⑦**：SearXNG Base URLのデフォルト `http://localhost:8080` がOpen WebUIと競合

**確認**：
```bash
docker ps | grep searxng
# → 0.0.0.0:8081->8080/tcp
```

SearXNGは `8081` で公開されていた（内部は8080だがホスト側は8081にマッピング済み）

**解決**：`http://172.17.0.1:8081` を指定

---

### Step 7. allowedOriginsのJSON編集ミス

**状況**：Web UIにTailscale IPからアクセスしたら `origin not allowed` エラー

**対処**：`~/.openclaw/openclaw.json` の `allowedOrigins` に `http://100.64.0.22:18789` を追加しようとした

**つまずき⑧**：nanoで直接編集したところ全角クォート（`""`）が混入してJSONパースエラー

```
JSON5 parse failed: SyntaxError: JSON5: invalid character '"' at 27:9
```

**解決**：バックアップから復元してPythonで安全に編集

```bash
cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json

cat ~/.openclaw/openclaw.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
data['gateway']['controlUi']['allowedOrigins'].append('http://100.64.0.22:18789')
print(json.dumps(data, indent=2))
" > ~/.openclaw/openclaw_new.json && mv ~/.openclaw/openclaw_new.json ~/.openclaw/openclaw.json
```

**教訓**：JSONファイルはnanoで直接編集しない。Pythonを使うのが安全。

---

### Step 8. HTTPS必須エラー

**状況**：Tailscale IP（`http://100.64.0.22:18789`）からアクセスすると `control ui requires device identity (use HTTPS or localhost secure context)` エラー

**原因**：HTTP通信では一部のブラウザAPIが使えないためHTTPSが必須

**暫定対応**：同じPC（Ubuntu）のブラウザから `http://localhost:18789` でアクセス → 成功

**今後の課題**：Tailscale経由でスマホ・別PCからアクセスするにはHTTPS設定が必要

---

### Step 9. デバイスペアリング

**状況**：トークンを入力しても `pairing required` エラー

**解決**：

```bash
docker compose -f /home/takumi/openclaw/docker-compose.yml run --rm openclaw-cli devices approve
```

コマンド実行中にブラウザで「接続」を押すとターミナル側に承認コードが表示されて完了

---

### Step 10. VRAMメモリ不足

**状況**：`glm-4.7-flash` に話しかけたら `model requires more system memory (17.6 GiB) than is available (15.9 GiB)` エラー

**原因**：glm-4.7-flashのダウンロードサイズは19GBあり、RTX 5070 Ti（VRAM 16GB）には収まらなかった

**解決**：モデルを `qwen3:14b`（9.3GB）に変更 → 動作確認OK

---

## 動作確認結果

- ✅ OpenClaw Web UI起動（localhost:18789）
- ✅ qwen3:14bで日本語・英語の応答確認
- ✅ SearXNG連携設定済み
- ✅ Ollama連携（172.17.0.1:11434）

---

## 残課題

| 課題 | 内容 |
|------|------|
| HTTPS設定 | Tailscale経由でスマホ・別PCからアクセスするために必要 |
| glm-4.7-flash | VRAM不足で使用不可。将来MacBook Air M5（24GB）導入時に再挑戦 |
| Chromiumインストール | ブラウザ操作が必要になった際にDocker内に追加 |
| コンテキスト設定 | Ollamaのコンテキストウィンドウを32K〜64Kに拡張推奨 |
| PC起動時の自動起動 | docker compose up -d をsystemdに登録する |

---

## 運用コマンド集

```bash
# 起動
docker compose -f /home/takumi/openclaw/docker-compose.yml up -d

# 停止
docker compose -f /home/takumi/openclaw/docker-compose.yml stop

# 再起動
docker compose -f /home/takumi/openclaw/docker-compose.yml restart

# ログ確認
docker compose -f /home/takumi/openclaw/docker-compose.yml logs -f openclaw-gateway

# アップデート
docker compose -f /home/takumi/openclaw/docker-compose.yml pull
docker compose -f /home/takumi/openclaw/docker-compose.yml up -d

# デバイスペアリング
docker compose -f /home/takumi/openclaw/docker-compose.yml run --rm openclaw-cli devices approve
```

---

## 重要メモ

- **トークン**：`faa7c5d4ef69868092c8f75665306ef053731ce1f7de157b7887f3a3e2ac94e5`
- **Tailscale IP**：`100.64.0.22`
- **OllamaホストIP（Docker用）**：`172.17.0.1:11434`
- **SearXNG URL（Docker用）**：`172.17.0.1:8081`
- **Web UI（ローカル）**：`http://localhost:18789`
- **設定ファイル**：`~/.openclaw/openclaw.json`
- **ワークスペース**：`~/.openclaw/workspace`

---

*作成日：2026-04-07*
