---
title: "WSL2上にローカルLLM環境を構築してどこからでもアクセスする" # 記事のタイトル
emoji: "" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア記事
topics: ["locaLLM",] # タグ。["markdown", "rust", "aws"]のように指定する
published: false # 公開設定（falseにすると下書きに保存されます。）
---

# WSL2上にローカルLLM環境を構築してどこからでもアクセスする

> Ollama + Qwen3 + Open WebUIを使って、自宅PCをローカルLLMサーバーとして運用する手順をまとめます。Tailscale経由で外出先からもブラウザでChatGPTライクなUIが使えます。APIコストゼロ。

## 環境

| 項目 | 内容 |
|------|------|
| OS | Windows 11 + WSL2 / Ubuntu 22.04 |
| GPU | NVIDIA GeForce RTX 4050 Laptop GPU（VRAM 6GB） |
| LLM | Qwen3:4b |
| ネットワーク | Tailscale（VPN） |

---

## 構成イメージ

```
仕事用PC（ブラウザ）
└── http://100.x.x.x:8080（Tailscale IP）
        ↓ どこのネットワークからでもOK
プライベートPC（Ubuntu / WSL2）
├── Open WebUI（ポート8080）
└── Ollama（ポート11434）
    └── Qwen3:4b（GPU動作）
```

---

## Step 1: Ollamaインストール

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

```bash
ollama --version
# ollama version is 0.x.x
```

インストール時に自動でNVIDIA GPUを検出してGPU対応でセットアップされる。

---

## Step 2: Qwen3モデルのダウンロードと起動

```bash
ollama run qwen3:4b
```

初回はモデル（約2.5GB）をダウンロードする。完了するとチャット待機状態になる。

```
>>> Send a message (/? for help)
```

### Qwen3のthinking modeについて

Qwen3はデフォルトでthinking modeが有効になっており、回答前に思考プロセスを表示する。

```
Thinking...        ← 思考プロセス
...done thinking.
はじめまして！... ← 実際の回答
```

無効化したい場合：
```
/set parameter think false
```

終了するには：
```
/bye
```

---

## Step 3: PythonからOllama APIを呼び出す

OllamaはOpenAI互換のAPIサーバーとして`http://localhost:11434`で動作する。

```python
import requests

url = "http://localhost:11434/api/chat"

payload = {
    "model": "qwen3:4b",
    "messages": [
        {"role": "user", "content": "Pythonでフィボナッチ数列を書いてください"}
    ],
    "stream": False,
    "options": {
        "think": False  # 思考プロセス非表示
    }
}

response = requests.post(url, json=payload)
result = response.json()
print(result["message"]["content"])
```

**ポイント：** OpenAI互換なので、将来的にAPIキーを切り替えるだけで本番環境（OpenAI / Anthropic等）にも移行できる。

---

## Step 4: nvidia-container-toolkitのインストール

DockerコンテナからGPUを使うために必要。

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
```

```bash
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

```bash
sudo apt update && sudo apt install nvidia-container-toolkit -y
```

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

---

## Step 5: Open WebUIのインストール

```bash
sudo apt install docker.io -y
```

```bash
sudo docker run -d \
  --network=host \
  --gpus all \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:cuda
```

動作確認：

```bash
sudo docker ps
# open-webui が Up と表示されればOK
```

ブラウザで`http://localhost:8080`にアクセスして画面が表示されればOK。

---

## Step 6: OllamaのURL設定

Open WebUIのデフォルト設定では`http://host.docker.internal:11434`になっているが、`--network=host`を使っているため`localhost`に変更する必要がある。

1. Open WebUI右上のアイコン → 設定 → 接続
2. Ollama APIのURLを以下に変更：

```
http://localhost:11434
```

3. 「保存」をクリック
4. モデル選択に`qwen3:4b`が表示されればOK

---

## Step 7: 外部からアクセス（Tailscale経由）

Tailscaleが設定済みであれば追加設定不要。仕事用PCのブラウザから：

```
http://100.x.x.x:8080
```

（`100.x.x.x`はプライベートPCのTailscale IP）

どこのネットワークからでもOpen WebUIにアクセスできる。

---

## ハマりポイント

| 問題 | 原因 | 対処法 |
|------|------|--------|
| DockerでGPUが使えない | nvidia-container-toolkitが未インストール | Step 4の手順を実行 |
| Open WebUIにモデルが表示されない | OllamaのURLが`host.docker.internal`になっている | `localhost:11434`に変更 |
| コンテナが`unhealthy`になる | 起動直後は正常、1〜2分待てばOK | しばらく待ってからアクセス |

---

## モデル選定の目安（VRAM 6GBの場合）

| モデル | VRAM目安 | 用途 |
|--------|----------|------|
| Qwen3:0.6b | ~1GB | 超軽量、応答速度重視 |
| Qwen3:1.7b | ~2GB | 軽量 |
| **Qwen3:4b** | **~4GB** | **バランス最良・おすすめ** |
| Qwen3:8b | ~6GB | 高性能（量子化版推奨） |

新しいモデルを追加する場合：

```bash
ollama pull モデル名
```

---

## まとめ

- **Ollama**：コマンド1行でLLMのダウンロード〜APIサーバー起動まで完結
- **Qwen3:4b**：VRAM 6GBでも快適に動作、thinking modeで推論精度が高い
- **Open WebUI**：ChatGPTライクなUIをセルフホストできる
- **Tailscale**：追加設定なしで外部ネットワークからもアクセス可能

APIコストを気にせずLLMを開発に組み込める環境が自宅PCで完成する。
