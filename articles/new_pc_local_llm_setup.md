---
title: "ローカルLLM・Kaggle・趣味用に新PCを組んだ ― まずはローカルLLM環境を整える"
emoji: "🖥️"
type: "tech"
topics: ["localllm", "ollama", "openwebui", "gemma", "wsl2"]
published: true
---

# ローカルLLM・Kaggle・趣味用に新PCを組んだ ― まずはローカルLLM環境を整える

> 旧PC（RTX 4050 Laptop / VRAM 6GB）ではローカルLLMが8Bクラスで頭打ちだったので、思い切って新PCを組みました。本記事ではOllama + Open WebUIでローカルLLM環境を構築し、Gemma4を動かすまでの手順をまとめます。

---

## なぜ新PCを買ったか

主な目的は3つです。

1. **ローカルLLMの導入** ― 旧PCでは8Bクラスが限界、27Bモデルなんて夢のまた夢
2. **Kaggle** ― 公式のNotebookやGoogle Colaboratoryを使う選択肢もありましたが、せっかくならGPU学習を自宅でストレスなく回したい
3. **趣味** ― 画像生成やファイルサーバー、その他色々遊びたい

旧PCではVRAM 6GBの制約からQwen3:4bを使っていましたが、もう少し賢いモデルを動かしたくなったのが直接のきっかけです。

---

## 新PCのスペック

| 項目 | 旧PC | 新PC |
|------|------|------|
| CPU | Intel Core i9-13900H | **Intel Core Ultra 7 265K** |
| GPU | RTX 4050 Laptop（VRAM 6GB） | **RTX 5070 Ti（VRAM 16GB）** |
| RAM | 16GB | **32GB** |
| OS | Windows 11 | Windows 11 |

VRAMが6GB → 16GBになったのが一番大きな変化です。これだけで動かせるモデルの幅が一気に広がります。

---

## 構成イメージ

今回構築する環境はとてもシンプルです。

```
新PC（Windows 11）
└── WSL2 / Ubuntu 22.04
    ├── Ollama（ポート11434）
    │   └── gemma4:e4b（GPU動作）
    └── Open WebUI（ポート8080）
```

ブラウザでChatGPTライクなUIからGemma4と話せるところがゴールです。

---

## Step 1: WSL2 + Ubuntu 22.04 インストール

PowerShellを**管理者として起動**して実行します。

```powershell
wsl --install -d Ubuntu-22.04
```

インストール完了後、PCを再起動。再起動後にUbuntuが自動起動するので、ユーザー名とパスワードを設定します。

### systemdの有効化

サービスを自動起動させるために `wsl.conf` を設定します。

```bash
sudo tee /etc/wsl.conf << 'EOF'
[boot]
systemd=true
EOF
```

PowerShellでWSL2を再起動：

```powershell
wsl --shutdown
```

再度Ubuntuを起動して確認：

```bash
ps -p 1 -o comm=
# "systemd" と表示されればOK
```

---

## Step 2: GPUの認識確認

WSL2はWindows側のNVIDIAドライバをそのまま使うので追加インストール不要です。

```bash
nvidia-smi
```

`NVIDIA GeForce RTX 5070 Ti` の行が見えればOK。これでWSL2からGPUが使えます。

---

## Step 3: Ollamaのインストール

コマンド1行で完了します。

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

インストール時に自動でNVIDIA GPUを検出してGPU対応でセットアップされます。

```bash
ollama --version
# ollama version is 0.x.x
```

---

## Step 4: Gemma4の導入

今回のメインは **Gemma4**。2026年4月にGoogle DeepMindがリリースした最新のオープンモデルです。

| 特徴 | 内容 |
|------|------|
| マルチモーダル | テキスト + 画像入力対応 |
| Thinkingモード | 推論モードの切り替え可能 |
| コンテキスト長 | `e4b`は128Kトークン（上位の26B/31Bは最大256K） |
| ライセンス | Apache 2.0（商用利用可） |

VRAM 16GBで快適に動くサイズの `e4b`（9.6GB）を選びます。

```bash
ollama pull gemma4:e4b
```

「E」プレフィックスは **Effective parameters** の略で、Per-Layer Embeddings（PLE）という技術で実サイズより高いパフォーマンスが出るのがウリです。

### 動作確認

```bash
ollama run gemma4:e4b
```

```
>>> こんにちは、自己紹介してください
```

数秒で返ってきます。旧PC（VRAM 6GB）で同サイズのモデルを動かすと「考え中…」のまま分単位で待たされていたので、この速度は感動モノです。

終了するには：

```
/bye
```

---

## Step 5: Open WebUIのインストール

CLIだけだと味気ないので、ChatGPTライクなUIを建てます。

### Docker のインストール

```bash
sudo apt update
sudo apt install docker.io -y
```

> **ハマりポイント**: `apt update` を先に走らせないと、SSHやDockerのインストールで404エラーが頻発します。新規Ubuntu環境のお約束。

### nvidia-container-toolkit のインストール

DockerコンテナからGPUを使うために必要です。

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update && sudo apt install nvidia-container-toolkit -y

sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Open WebUI起動

```bash
sudo docker run -d \
  --network=host \
  --gpus all \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:cuda
```

ブラウザで `http://localhost:8080` にアクセス。初回はアカウント作成画面が出るのでメアド + パスワードを登録します。

> **ハマりポイント**: 起動直後は `docker ps` で `unhealthy` と表示されますが、1〜2分待てば `healthy` になります。慌てて再起動しなくて大丈夫。

---

## Step 6: OllamaのURL設定

Open WebUIのデフォルトでは `http://host.docker.internal:11434` を見ていますが、`--network=host` で起動しているので `localhost` に直す必要があります。

1. Open WebUI右上のアイコン → **設定** → **接続**
2. Ollama API のURLを以下に変更：

```
http://localhost:11434
```

3. 「保存」をクリック
4. モデル選択に `gemma4:e4b` が出ればOK

これでブラウザからGemma4と会話できます。

---

## VRAM 16GBで動くモデル早見表

旧PC（VRAM 6GB）との対比を兼ねて、よく使われるモデルを並べてみます。

| モデル | VRAM目安 | 旧PC（6GB） | 新PC（16GB） |
|--------|----------|------------|-------------|
| `qwen3:4b` | ~4GB | ✅ | ✅ 余裕 |
| `qwen3:8b` | ~6GB | ⚠️ ギリギリ | ✅ 快適 |
| `qwen3:14b` | ~10GB | ❌ | ✅ 快適 |
| **`gemma4:e4b`** | **~10GB** | ❌ | **✅ 快適・おすすめ** |
| `gemma3:27b-it-qat` | ~15GB | ❌ | ✅ 動作可 |
| `gemma4:26b` | ~18GB | ❌ | ⚠️ ギリギリ |

体感、旧PCで2〜3分かかっていた回答が数秒〜数十秒に短縮されました。VRAMの差はそのまま快適さに直結します。

新しいモデルを追加するときは：

```bash
ollama pull モデル名
```

---

## まとめ

- **WSL2 + Ollama + Open WebUI** の組み合わせは導入が非常にラク
- **Gemma4:e4b** は2026年4月リリースの最新オープンモデル。マルチモーダル・Thinkingモード対応で `ollama pull` 一発で使える
- **VRAM 16GB** あれば10GBクラスのモデルが快適に動く。旧PCで諦めていたモデルが一気に手の届く範囲に
- APIコストを気にせずLLMが使える環境が自宅PCで完成

---

## 次にしたいこと

ローカルLLMが動くようになっただけでも十分元は取れた気がしますが、せっかく強いPCを買ったので、ここで止めるのはもったいない。次回以降は以下のような活用も記事にしていく予定です。

- **Tailscale** で外出先のスマホやノートPCからローカルLLMにアクセス
- **Nextcloud** で自宅をファイルサーバー化、スマホ写真の自動バックアップ
- **ComfyUI** で画像生成環境を構築、生成結果をNextcloud経由でどこからでも閲覧
- **Kaggle** 用のPyTorch + JupyterLab環境（CUDA 13.2対応）

「ローカルLLMが入ったらゴール」ではなく、ここから本番です。

あと恥ずかしながら、学生時代はターミナルをほとんど触ったことがなく構築にも結構苦労したので、Linuxの基礎についてもどこかで腰を据えて記事にまとめておきたいなと思っています。
