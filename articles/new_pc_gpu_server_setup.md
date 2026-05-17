---
title: "# 新PC GPU開発環境構築手順書" # 記事のタイトル
emoji: "😸" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア記事
topics: [] # タグ。["markdown", "rust", "aws"]のように指定する
published: false # 公開設定（falseにすると下書き）
---

# 新PC GPU開発環境構築手順書

## 対象環境

| 項目 | スペック |
|------|---------|
| CPU | Intel Core Ultra 7 265K |
| GPU | NVIDIA GeForce RTX 5070 Ti |
| RAM | 32GB |
| OS | Windows 11 |

---

## 構成イメージ

```
MacBook Air M5（ローカルLLM）
└── Tailscale + SSH
        ↓
新PC（Windows 11）← このPCのセットアップ
└── WSL2 / Ubuntu 22.04
    ├── Kaggle GPU環境（PyTorch + CUDA）
    ├── JupyterLab
    └── Tailscale（リモートアクセス）
```

---

## Step 1: NVIDIA Driverの確認・更新

1. `https://www.nvidia.com/drivers` にアクセス
2. RTX 5070 Ti用の最新ドライバをダウンロード・インストール
3. 再起動

---

## Step 2: WSL2 + Ubuntu 22.04 インストール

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

## Step 3: WSL2のsystemd有効化（重要）

再起動後にサービスが自動起動するために必須の設定。

```bash
sudo tee /etc/wsl.conf << 'EOF'
[boot]
systemd=true
command="service ssh start"
EOF
```

PowerShellでWSL2を再起動：

```powershell
wsl --shutdown
```

Ubuntuを再起動して確認：

```bash
ps -p 1 -o comm=
# "systemd" と表示されればOK
```

---

## Step 4: NVIDIA Driver / CUDA確認

WSL2はWindows側のNVIDIAドライバをそのまま使うため追加インストール不要。

```bash
nvidia-smi
```

以下のように表示されればOK：

```
NVIDIA-SMI xxx   Driver Version: xxx   CUDA Version: xx.x
| NVIDIA GeForce RTX 5070 Ti ...
```

---

## Step 5: Minicondaインストール

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

インストール中の確認事項：
- 規約：`q`でスキップ → `yes`で同意
- インストール先：デフォルトのままEnter
- `conda init`：`yes`

ターミナルを再起動してプロンプトに`(base)`が表示されればOK。

### Anaconda利用規約への同意（初回のみ）

```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

---

## Step 6: Kaggle用conda環境の構築

```bash
conda create -n kaggle python=3.11 -y
conda activate kaggle
```

### PyTorch（GPU対応版）インストール

RTX 5070 TiはCUDA 12.x対応なので以下でインストール：

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

### GPU認識確認

```bash
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
# True
# NVIDIA GeForce RTX 5070 Ti
```

### その他パッケージインストール

```bash
pip install numpy pandas matplotlib scikit-learn jupyterlab kaggle
```

---

## Step 7: JupyterLab動作確認

```bash
jupyter lab
```

ブラウザで`http://localhost:8888/lab`が開けばOK。

---

## Step 8: Kaggle CLI設定

### APIトークン取得

1. `https://www.kaggle.com/settings` にアクセス
2. `API` セクション → `Create New Token`
3. 表示されたトークンをコピー

### ⚠️ 事前に電話番号認証を完了させること（必須）

`https://www.kaggle.com/settings` の `Phone Verification` を先に完了させる。
未完了だと401エラーが発生する。

### 環境変数で設定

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

## Step 9: SSHサーバー設定

```bash
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
```

---

## Step 10: Tailscaleインストール（Ubuntu側）

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

表示されたURLをブラウザで開いてGoogleまたはGitHubアカウントでログイン。

### Windows側にもTailscaleをインストール

`https://tailscale.com/download` からWindows用インストーラーをダウンロードし、**同じアカウント**でログイン。

### TailscaleのIPアドレス確認

```bash
tailscale ip
# 100.x.x.x が表示される
```

---

## Step 11: VS Code Remoteの設定（MacBook Air側）

MacBook Air側のVS Codeで：

1. 拡張機能「Remote Development」（Microsoft製）をインストール
2. `Ctrl + Shift + P` → `Remote-SSH: Connect to Host`
3. 以下を入力：

```
ssh ユーザー名@100.x.x.x
```

（`100.x.x.x`はTailscaleのIPアドレス）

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

## 再起動後の動作確認チェックリスト

```bash
# 1. systemdの確認
ps -p 1 -o comm=

# 2. SSHの確認
sudo systemctl status ssh

# 3. Tailscaleの確認
tailscale status
```

---

## 旧PCとの違い・注意点

| 項目 | 旧PC（RTX 4050） | 新PC（RTX 5070 Ti） |
|------|-----------------|---------------------|
| VRAM | 6GB | 16GB以上（大幅に余裕） |
| RAM | 16GB | 32GB |
| 同時モデル数 | 1つが限界 | 複数同時可能 |
| 大規模モデル | 8Bまで | 30B以上も可能 |

VRAMが大幅に増えるため、旧PCで発生していたVRAM枯渇問題はほぼ解消される。

---

## ハマりポイント一覧

| ポイント | 対処法 |
|---------|--------|
| systemd未設定で再起動後にサービスが止まる | Step 3の`wsl.conf`設定を必ず行う |
| Kaggle CLI 401エラー | 電話番号認証を先に完了させる |
| `kaggle.json`が効かない | 環境変数`KAGGLE_API_TOKEN`を使う |
| conda環境でkaggleコマンドが見つからない | `conda activate kaggle`を忘れずに |
| Anaconda利用規約エラー | `conda tos accept`コマンドで同意 |
