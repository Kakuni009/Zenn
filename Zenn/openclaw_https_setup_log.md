# OpenClaw HTTPS設定記録（Tailscale Serve編）

## 目標
スマホ・別PCからTailscale経由でHTTPSアクセスできるようにする

## 最終的な構成

```
[スマホ / 別PC ブラウザ]
        ↓ HTTPS（Tailscale Serve）
[Ubuntu WSL2: tailscale serve → 172.20.144.53:18789]
        ↓
[Docker: OpenClaw gateway（0.0.0.0:18789）]
        ↓
[Ollama: qwen3:14b]
```

---

## つまずき①：TLS証明書をOpenClawに直接設定しようとした

**試みた方法**：`openclaw.json`に`gateway.tls`セクションを追加して証明書パスを指定

```json
"tls": {
  "cert": "/home/node/.openclaw/tak1209.tailc62901.ts.net.crt",
  "key": "/home/node/.openclaw/tak1209.tailc62901.ts.net.key"
}
```

**結果**：ログに`starting HTTP server`のままで変化なし。HTTPSにならなかった。

**原因**：OpenClawのTLS設定のキー名・方式が想定と異なっていた可能性。

---

## つまずき②：Tailscale Serveをocpenclaw.jsonのtailscaleモードで設定しようとした

**試みた方法**：

```json
"tailscale": { "mode": "serve" },
"bind": "loopback"
```

**結果**：`tailscale serve/funnel requires gateway bind=loopback` エラー

**原因**：docker-compose.ymlが`--bind lan`を`OPENCLAW_GATEWAY_BIND`環境変数で強制していた

```yaml
command: ["node", "dist/index.js", "gateway", "--bind", "${OPENCLAW_GATEWAY_BIND:-lan}"]
```

**部分的解決**：`.env`に`OPENCLAW_GATEWAY_BIND=loopback`を追加 → bindは変わったが次の問題へ

---

## つまずき③：DockerコンテナにTailscaleが入っていない

**結果**：`tailscale serve failed: spawn tailscale ENOENT`

**原因**：OpenClawのDockerイメージにはtailscaleコマンドが含まれていない

**解決**：Tailscale ServeはDockerコンテナではなく**Ubuntuホスト側**で実行する方針に変更

---

## つまずき④：JSONファイルの全角クォート混入（再発）

**原因**：nanoで直接編集した際に全角クォートが混入

```
JSON5 parse failed: SyntaxError: JSON5: invalid character '"'
```

**解決**：バックアップから復元してPythonで編集

```bash
cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
cat ~/.openclaw/openclaw.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
# 変更内容をここに書く
print(json.dumps(data, indent=2))
" > ~/.openclaw/openclaw_new.json && mv ~/.openclaw/openclaw_new.json ~/.openclaw/openclaw.json
```

**教訓**：JSONファイルは絶対にnanoで直接編集しない。必ずPythonを使う。

---

## つまずき⑤：WSL2でのDockerポートバインド問題

**症状**：`127.0.0.1:18789`にバインドしてもホストのcurlで`Connection reset by peer`

**原因**：WSL2上のDockerでは`127.0.0.1`バインドがホスト側の`127.0.0.1`と同一視されない

**確認方法**：
```bash
# コンテナ内からは繋がる
docker compose exec openclaw-gateway curl http://127.0.0.1:18789  # → HTML返る

# ホストからは繋がらない
curl http://127.0.0.1:18789  # → Connection reset by peer
```

**解決**：`0.0.0.0`バインド（lan）に戻してWSL2のIPアドレスを使用

```bash
# WSL2のIPを確認
hostname -I | awk '{print $1}'
# → 172.20.144.53

# このIPでアクセス確認
curl http://172.20.144.53:18789  # → HTML返る ✅
```

---

## つまずき⑥：.envの重複行

**原因**：`OPENCLAW_GATEWAY_BIND`を追記したが既存行と重複し、最初の`lan`が有効になっていた

```
OPENCLAW_GATEWAY_BIND=lan      # こちらが有効になっていた
OPENCLAW_GATEWAY_BIND=loopback # 後から追加したが無効
```

**解決**：awkで重複行を削除

```bash
awk '!seen[$0]++' ~/openclaw/.env > ~/openclaw/.env.tmp && mv ~/openclaw/.env.tmp ~/openclaw/.env
```

---

## つまずき⑦：docker compose restartがWSL2で失敗する

**エラー**：
```
Cannot restart container: failed to create shim task: OCI runtime create failed
```

**原因**：WSL2上のDockerランタイムの既知の問題。PC再起動後などに発生しやすい。

**解決**：`restart`の代わりに`down && up`を使う

```bash
# NG
docker compose restart

# OK
docker compose down && docker compose up -d
```

---

## つまずき⑧：allowedOriginsにHTTPS URLが未登録

**症状**：`origin not allowed`エラー

**解決**：

```bash
cat ~/.openclaw/openclaw.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
origins = data['gateway']['controlUi']['allowedOrigins']
if 'https://tak1209.tailc62901.ts.net' not in origins:
    origins.append('https://tak1209.tailc62901.ts.net')
print(json.dumps(data, indent=2))
" > ~/.openclaw/openclaw_new.json && mv ~/.openclaw/openclaw_new.json ~/.openclaw/openclaw.json
```

---

## 最終的な解決手順（まとめ）

### 1. Tailscale operatorを設定（sudoなしで使えるように）

```bash
sudo tailscale set --operator=$USER
```

### 2. Tailscale ServeをWSL2のIPに向けて設定

```bash
tailscale serve --https=443 off  # 既存設定をリセット
tailscale serve --bg --https=443 http://172.20.144.53:18789
```

### 3. allowedOriginsにHTTPS URLを追加

```bash
cat ~/.openclaw/openclaw.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
data['gateway']['controlUi']['allowedOrigins'].append('https://tak1209.tailc62901.ts.net')
print(json.dumps(data, indent=2))
" > ~/.openclaw/openclaw_new.json && mv ~/.openclaw/openclaw_new.json ~/.openclaw/openclaw.json
```

### 4. 再起動

```bash
docker compose down && docker compose up -d
```

### 5. デバイスペアリング（新デバイスから初回接続時）

```bash
docker compose run --rm openclaw-cli devices approve
```
ターミナルが待機状態になったらブラウザで「接続」を押す

---

## 動作確認

- ✅ `https://tak1209.tailc62901.ts.net` からHTTPSアクセス成功
- ✅ 別PC（Windows）のブラウザからアクセス確認
- ✅ gemma4:e4bで日本語応答確認

---

## 重要メモ

| 項目 | 値 |
|------|-----|
| Tailscaleドメイン | `tak1209.tailc62901.ts.net` |
| アクセスURL | `https://tak1209.tailc62901.ts.net` |
| WSL2のIP | `172.20.144.53`（再起動で変わる可能性あり） |
| Tailscale Serve確認 | `tailscale serve status` |

---

## 注意：WSL2のIPは再起動で変わる可能性あり

WSL2のIPアドレス（`172.20.144.53`）は再起動のたびに変わる場合があります。
その場合は以下で再設定が必要：

```bash
# 新しいIPを確認
NEW_IP=$(hostname -I | awk '{print $1}')

# Tailscale Serveを更新
tailscale serve --https=443 off
tailscale serve --bg --https=443 http://$NEW_IP:18789
```

自動化したい場合はWSL2起動時に実行されるスクリプトに追加するのが便利です。

---

*作成日：2026-04-08*
