---
title: "WSL2再起動後にOllama・Docker・Tailscaleが起動しなくなった話" # 記事のタイトル
emoji: "😸" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア記事
topics: [] # タグ。["markdown", "rust", "aws"]のように指定する
published: false # 公開設定（falseにすると下書きに保存されます。）
---




> PCを再起動したらローカルLLM環境が全て使えなくなった。原因はWSL2のsystemd設定の抜け漏れだった。同じ症状で困っている人のための記録。

---

## 症状

PCを再起動した後、Open WebUIにアクセスできなくなった。Ubuntuターミナルで確認すると以下のエラーが出た。

```bash
$ sudo systemctl status ollama
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to connect to bus: Host is down

$ sudo docker ps
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?

$ tailscale status
failed to connect to local tailscaled; it doesn't appear to be running
```

Ollama・Docker・Tailscaleが全て止まっている状態。

---

## 原因

`/etc/wsl.conf`に`systemd=true`の設定が抜けていた。

```bash
$ cat /etc/wsl.conf
[boot]
command="service ssh start"   ← systemd=true が抜けている！
```

WSL2はデフォルトではsystemdを使わない。`systemd=true`を明示的に設定しないと、再起動後にsystemdが起動せず、systemd管理下のサービス（Ollama・Docker・Tailscale）が全て自動起動しない。

**なぜ最初は動いていたのか？**

環境構築時に一度手動で各サービスを起動していたため動いていた。しかし`systemd=true`がないと再起動後は自動起動されない。

---

## 解決手順

### Step 1: wsl.confにsystemd=trueを追加

```bash
sudo tee /etc/wsl.conf << 'EOF'
[boot]
systemd=true
command="service ssh start"
EOF
```

### Step 2: WSL2を再起動

PowerShellで：

```powershell
wsl --shutdown
```

その後Ubuntuを再起動する。

### Step 3: サービスの自動起動を確認

```bash
sudo systemctl status ollama
sudo systemctl status docker
tailscale status
sudo docker ps
```

全て`active (running)`になればOK。

---

## 正しい/etc/wsl.confの内容

```ini
[boot]
systemd=true
command="service ssh start"
```

---

## systemdが有効かどうかの確認方法

```bash
ps -p 1 -o comm=
```

`systemd`と表示されれば有効、`init`と表示されれば無効。

---

## 再起動後の動作確認チェックリスト

PCを再起動した後、以下を順番に確認する：

```bash
# 1. systemdの確認
ps -p 1 -o comm=

# 2. Ollamaの確認
sudo systemctl status ollama

# 3. Dockerの確認
sudo systemctl status docker

# 4. Open WebUIの確認
sudo docker ps

# 5. Tailscaleの確認
tailscale status
```

全て正常であればOpen WebUI（`http://100.103.145.2:8080`）にアクセスできる。

---

## 手動復旧手順（systemd=trueを設定済みでも起動しない場合）

```bash
sudo systemctl start ollama
sudo systemctl start docker
sudo docker start open-webui
sudo tailscale up
```

---

## まとめ

| 原因 | 対処法 |
|------|--------|
| `/etc/wsl.conf`に`systemd=true`がない | `systemd=true`を追加してWSL2を再起動 |
| 再起動後にsystemdが起動しない | `ps -p 1 -o comm=`でsystemdの状態を確認 |
| 各サービスが自動起動しない | `systemctl enable`で自動起動を有効化 |

WSL2でsystemdを使うサービス（Ollama・Docker・Tailscaleなど）を運用する場合は、**最初に`systemd=true`を設定しておくことが必須**。環境構築時に設定しておけば再起動後も全サービスが自動起動する。
