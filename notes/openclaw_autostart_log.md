# OpenClaw 自動起動設定記録

## 概要

WSL2再起動のたびに手動でTailscale ServeとDockerを起動する手間を省くため、
`.bashrc`に自動起動スクリプトを設定した。

---

## 背景・課題

### 課題①：WSL2のIPアドレスが再起動で変わる

WSL2のIPアドレス（例：`172.20.144.53`）は再起動のたびに変わる可能性がある。
Tailscale ServeはこのIPを指定しているため、再起動後に手動で再設定が必要だった。

### 課題②：Docker・Tailscale Serveが再起動後に止まる

WSL2再起動後、毎回以下を手動実行する必要があった：

```bash
docker compose -f ~/openclaw/docker-compose.yml up -d
tailscale serve --bg --https=443 http://<WSL2_IP>:18789
```

---

## 解決策

### Step 1. Tailscale Serve自動設定スクリプトの作成

```bash
mkdir -p ~/scripts
cat > ~/scripts/openclaw-serve.sh << 'EOF'
#!/bin/bash
WSL_IP=$(hostname -I | awk '{print $1}')
echo "WSL2 IP: $WSL_IP"
tailscale serve --https=443 off 2>/dev/null
tailscale serve --bg --https=443 http://$WSL_IP:18789
echo "完了: https://tak1209.tailc62901.ts.net -> http://$WSL_IP:18789"
EOF
chmod +x ~/scripts/openclaw-serve.sh
```

**ポイント**：
- `hostname -I | awk '{print $1}'` で毎回最新のWSL2 IPを取得
- 既存のServe設定を`off`でリセットしてから再設定（重複防止）

---

### Step 2. .bashrcへの自動起動設定追加

```bash
echo '
# OpenClaw Tailscale Serve自動設定
if ! tailscale serve status 2>/dev/null | grep -q "18789"; then
    ~/scripts/openclaw-serve.sh
fi

# OpenClaw Docker自動起動
if ! docker compose -f ~/openclaw/docker-compose.yml ps 2>/dev/null | grep -q "healthy"; then
    docker compose -f ~/openclaw/docker-compose.yml up -d
fi' >> ~/.bashrc
```

**ポイント**：
- 既にServeが設定済みの場合は再設定しない（`grep -q "18789"`で確認）
- 既にDockerが起動済みの場合は再起動しない（`grep -q "healthy"`で確認）
- 冪等性を持たせることで何度実行しても安全

---

## つまずき：mkdirとcatの順番

**失敗例**：ディレクトリ作成前にスクリプトファイルを作成しようとしてエラー

```bash
# NG: ディレクトリがないのにファイルを作成しようとしてエラー
cat > ~/scripts/openclaw-serve.sh << 'EOF'
...
EOF
mkdir -p ~/scripts  # 遅すぎる
```

```
-bash: /home/takumi/scripts/openclaw-serve.sh: No such file or directory
```

**解決**：`mkdir -p`を先に実行する

```bash
# OK: 先にディレクトリを作成
mkdir -p ~/scripts
cat > ~/scripts/openclaw-serve.sh << 'EOF'
...
EOF
```

---

## 動作確認

WSL2を再起動して確認：

```bash
wsl.exe --shutdown
```

再起動後に `https://tak1209.tailc62901.ts.net` にアクセスして
OpenClawのダッシュボードが表示されれば成功。

---

## 最終的な.bashrc追記内容

```bash
# OpenClaw Tailscale Serve自動設定
if ! tailscale serve status 2>/dev/null | grep -q "18789"; then
    ~/scripts/openclaw-serve.sh
fi

# OpenClaw Docker自動起動
if ! docker compose -f ~/openclaw/docker-compose.yml ps 2>/dev/null | grep -q "healthy"; then
    docker compose -f ~/openclaw/docker-compose.yml up -d
fi
```

---

## スクリプトファイル一覧

| ファイル | 役割 |
|---------|------|
| `~/scripts/openclaw-serve.sh` | Tailscale Serve自動設定スクリプト |
| `~/.bashrc` | WSL2起動時の自動実行設定 |

---

## 運用メモ

- Tailscale Serveの状態確認：`tailscale serve status`
- 手動でServeを再設定：`~/scripts/openclaw-serve.sh`
- OpenClaw手動起動：`docker compose -f ~/openclaw/docker-compose.yml up -d`
- OpenClaw停止：`docker compose -f ~/openclaw/docker-compose.yml down`

---

*作成日：2026-04-08*
