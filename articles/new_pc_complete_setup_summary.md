# RTX 5070 Ti新PCでGPU開発環境を完全構築した記録

> Intel Core Ultra 7 265K + RTX 5070 Ti（16GB VRAM）の新PCに、GPU開発環境・ローカルLLM・ファイルサーバー・画像生成環境を一から構築した全記録です。

---

## 構成概要

```
新PC（Windows 11 / RTX 5070 Ti 16GB）
├── Windows側
│   ├── ComfyUI（画像生成・ポート8188）
│   │   ├── ComfyUI Manager
│   │   └── WAS Node Suite
│   └── Tailscale（VPN）
└── WSL2 / Ubuntu 22.04
    ├── Kaggle GPU環境
    │   ├── PyTorch 2.11.0+cu128
    │   ├── JupyterLab
    │   └── Kaggle CLI
    ├── Ollama + ローカルLLM
    │   ├── qwen3:14b
    │   ├── gemma3:27b-it-qat
    │   └── gemma4:e4b / gemma4:26b
    ├── Open WebUI（ポート8080）
    │   └── SearXNG（Web検索・ポート8081）
    ├── Nextcloud（ファイルサーバー・ポート80）
    └── Tailscale（VPN）
```

---

## ハマりポイント集

### 1. PyTorchのCUDAバージョン問題（重要）

RTX 5070 TiはCUDA 13.2対応のため旧PCで使っていた`cu121`では動かない。

```bash
# ❌ 旧PCのコマンド（動かない）
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# ✅ 新PCのコマンド（正解）
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

確認方法：
```bash
nvidia-smi
# CUDA Version: 13.2 を確認してからcu128を使う
```

### 2. apt installで404エラー

```bash
# ❌ これだとエラーになる
sudo apt install openssh-server -y

# ✅ 先にupdateしてから
sudo apt update
sudo apt install openssh-server -y
```

### 3. Nextcloudの外部アクセス問題

通常のポートマッピング（`-p 8181:80`）ではTailscale経由でアクセスできない。

```bash
# ❌ 外部からアクセスできない
sudo docker run -d \
  --name nextcloud \
  -p 8181:80 \
  nextcloud

# ✅ --network=hostを使う
sudo docker run -d \
  --name nextcloud \
  --network=host \
  --restart always \
  -e NEXTCLOUD_TRUSTED_DOMAINS="localhost 100.x.x.x" \
  -v ~/nextcloud/data:/var/www/html \
  nextcloud
```

`--network=host`の場合アクセスURLはポート指定なし：
```
http://100.x.x.x（TailscaleのIP）
```

### 4. Nextcloudのtrusted_domains設定

外部IPを信頼済みドメインに追加する：

```bash
sudo docker exec --user www-data nextcloud php occ config:system:set trusted_domains 1 --value=100.x.x.x
```

### 5. conda利用規約エラー

```
CondaToSNonInteractiveError: Terms of Service have not been accepted
```

以下で解決：
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

---

## 旧PC（RTX 4050 6GB）との比較

| 項目 | 旧PC | 新PC |
|------|------|------|
| VRAM | 6GB | 16GB |
| LLM応答速度 | 2〜3分 | 数秒〜数十秒 |
| 最大モデルサイズ | 8B | 27B以上 |
| VRAM枯渇 | 頻繁に発生 | ほぼなし |
| 同時起動 | 1モデルが限界 | 複数可能 |

---

## ローカルLLMモデル選定（RTX 5070 Ti 16GB）

| モデル | VRAM | 用途 |
|--------|------|------|
| `qwen3:14b` | ~10GB | 汎用・AtCoder解説 |
| `gemma3:27b-it-qat` | ~15GB | 日記・壁打ち |
| `gemma4:e4b` | ~10GB | 最新・マルチモーダル |
| `gemma4:26b` | ~18GB | 高性能・256Kコンテキスト |

---

## ComfyUI画像保存先をNextcloudに変更

batファイルに`--output-directory`を追加：

```
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --fast fp16_accumulation --listen 0.0.0.0 --output-directory C:\cloud\Photos\AI\output
```

**ハマりポイント：**
Save Imageノードの`filename_prefix`に同じパスを2回貼り付けるとネストしたフォルダ構造になる。1回だけ設定すること。

---

## アクセス方法まとめ

| サービス | URL | 用途 |
|---------|-----|------|
| Open WebUI | `http://100.x.x.x:8080` | ローカルLLMチャット |
| SearXNG | `http://100.x.x.x:8081` | Web検索 |
| Nextcloud | `http://100.x.x.x` | ファイルサーバー |
| ComfyUI | `http://100.x.x.x:8188` | 画像生成 |
| JupyterLab | `http://100.x.x.x:8888` | Kaggle・ML開発 |

全てTailscale経由でスマホ・外出先PCからアクセス可能。

---

## まとめ

- **RTX 5070 Ti（16GB）**で旧PCでは動かなかった27B・26Bモデルが快適動作
- **Tailscale**でVPN構築すればどこからでも全サービスにアクセス可能
- **Nextcloud**でファイルサーバーとスマホ自動バックアップを実現
- **ComfyUI → Nextcloud連携**で画像生成結果をどこからでも確認可能
- **Gemma4**（2026年4月リリース）はOllamaで即座に導入可能
