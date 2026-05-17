# WSL2 + CUDA + Kaggle GPU開発環境構築ガイド

> ノートPC（Windows 11）上にWSL2を使ってGPU対応のKaggle開発環境を構築し、外部PCからVS Code Remoteで接続できるようにするまでの手順をまとめます。

## 環境・スペック

| 項目 | 内容 |
|------|------|
| OS | Windows 11 |
| CPU | Intel Core i9-13900H（20コア） |
| RAM | 16GB |
| GPU | NVIDIA GeForce RTX 4050 Laptop GPU（VRAM 6GB） |
| CUDA | 13.1 |

---

## 構成イメージ

```
仕事用PC（VS Code）
└── Tailscale + SSH接続（インターネット経由）
        ↓
プライベートPC（このノートPC）
└── Windows 11
    └── WSL2 / Ubuntu 22.04
        ├── Miniconda（kaggle環境）
        ├── PyTorch（GPU対応）
        ├── JupyterLab
        └── Kaggle CLI
```

---

## Step 1: WSL2 + Ubuntu 22.04 インストール

PowerShellを**管理者として起動**して実行：

```powershell
wsl --install -d Ubuntu-22.04
```

インストール完了後、PCを**再起動**する。

再起動後にUbuntuが自動起動するので、ユーザー名とパスワードを設定する。

### 動作確認

```bash
lsb_release -a
# Description: Ubuntu 22.04.x LTS が表示されればOK
```

---

## Step 2: NVIDIA Driver / CUDA確認

WSL2はWindows側のNVIDIAドライバーをそのまま使うため、追加インストール不要。

```bash
nvidia-smi
```

以下のように表示されればOK：

```
NVIDIA-SMI 590.44.01   Driver Version: 591.44   CUDA Version: 13.1
| NVIDIA GeForce RTX 4050 ...   809MiB / 6141MiB |
```

---

## Step 3: Minicondaインストール

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

インストール中の確認事項：
- 規約：`q`でスキップ → `yes`で同意
- インストール先：デフォルトのままEnter
- `conda init`：`yes`

ターミナルを再起動してプロンプトに`(base)`が表示されればOK。

### Anaconda利用規約への同意（初回のみ必要な場合あり）

```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

---

## Step 4: Kaggle用conda環境の構築

```bash
conda create -n kaggle python=3.11 -y
conda activate kaggle
```

### PyTorch（GPU対応版）インストール

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

### GPU認識確認

```bash
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
# True
# NVIDIA GeForce RTX 4050 Laptop GPU
```

### その他パッケージインストール

```bash
pip install numpy pandas matplotlib scikit-learn jupyterlab kaggle
```

---

## Step 5: JupyterLab動作確認

```bash
jupyter lab
```

ブラウザで`http://localhost:8888/lab`が開けばOK。

---

## Step 6: Tailscale + SSH設定（異なるネットワークからの接続）

### なぜTailscaleか？

| 方法 | 難易度 | 問題点 |
|------|--------|--------|
| ポート開放（直接SSH） | 難 | セキュリティリスク大、固定IP必要 |
| VPN自前構築 | かなり難 | 設定複雑 |
| **Tailscale** | 簡単 | ほぼなし |

### Ubuntu側：Tailscaleインストール

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

表示されたURLをブラウザで開いてGoogleまたはGitHubアカウントでログイン。

### Ubuntu側：SSHサーバー設定

```bash
sudo apt install openssh-server -y
sudo service ssh start
sudo systemctl enable ssh
```

### WSL2起動時のSSH自動起動設定

```bash
echo '[boot]
command="service ssh start"' | sudo tee /etc/wsl.conf
```

### Windows側：Tailscaleインストール

`https://tailscale.com/download` からWindows用インストーラーをダウンロードし、同じアカウントでログイン。

### TailscaleのIPアドレス確認

```bash
tailscale ip
# 100.x.x.x が表示される
```

---

## Step 7: VS Code Remote SSH設定

仕事用PC側のVS Codeで：

1. 拡張機能「Remote Development」（Microsoft製）をインストール
2. `Ctrl + Shift + P` → `Remote-SSH: Connect to Host`
3. `+ Add New SSH Host` を選択
4. 以下を入力：

```
ssh taku@100.x.x.x
```

（`100.x.x.x`はTailscaleのIPアドレス）

接続後、VS Codeの左下に`>< SSH: 100.x.x.x`と表示されればOK。

---

## Step 8: Kaggle CLI設定

### ⚠️ ハマりポイント（重要）

Kaggle CLIで`401 Unauthorized`エラーが出る場合、**電話番号認証が未完了**の可能性が高い。
`https://www.kaggle.com/settings` の `Phone Verification` を先に完了させること。

### APIトークン取得

1. `https://www.kaggle.com/settings` にアクセス
2. `API` セクション → `Create New Token`
3. 表示されたトークンをコピー（画面を閉じると二度と見られない）

### 環境変数で設定（推奨）

新しいKaggle APIは`kaggle.json`よりも環境変数方式が安定している。

```bash
# 一時的に設定
export KAGGLE_API_TOKEN=KGAT_xxxxxxxxxxxxxxxx

# 永続化
echo 'export KAGGLE_API_TOKEN=KGAT_xxxxxxxxxxxxxxxx' >> ~/.bashrc
source ~/.bashrc
```

### 動作確認

```bash
conda activate kaggle
kaggle competitions list
```

コンペ一覧が表示されればOK。

---

## 日常的な使い方

```bash
# kaggle環境の起動
conda activate kaggle

# JupyterLab起動
jupyter lab

# kaggle環境の終了
conda deactivate

# WSL2のシャットダウン（PowerShellで）
wsl --shutdown
```

---

## まとめ・ハマりポイント一覧

| ポイント | 対処法 |
|---------|--------|
| Kaggle CLI 401エラー | 電話番号認証を先に完了させる |
| `kaggle.json`が効かない | 環境変数`KAGGLE_API_TOKEN`を使う |
| SSHが毎回切れる | `/etc/wsl.conf`でboot時自動起動を設定 |
| conda環境でkaggleコマンドが見つからない | `conda activate kaggle`を忘れずに |
| Anaconda利用規約エラー | `conda tos accept`コマンドで同意 |
