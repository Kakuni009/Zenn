# Kaggle Windows 環境構築 + Ubuntu クリーンアップガイド
## SSH + Claude Code 対応版

---

## 概要

本ガイドは以下を記録します：

- **Windows**: Kaggle 開発環境の構築（Miniconda、Python、Kaggle CLI）
- **Ubuntu**: 不要な Miniconda 環境の削除・クリーンアップ
- **統合**: SSH リモートアクセス + Claude Code でのリモート実行

**最終構成：**
```
Windows:  Kaggle 環境（競技プログラミング用）
Ubuntu:   LLM 環境（Ollama, Open WebUI など）
```

---

## Part 1: Windows OpenSSH サーバー設定

### Step 1-1: OpenSSH サーバーをインストール

管理者権限 PowerShell で実行：

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### Step 1-2: OpenSSH サーバーを起動・自動化

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
```

**Status が "Running" なら成功。**

### Step 1-3: Windows IP アドレスを確認

```powershell
ipconfig
```

記録：
- Tailscale IP: `100.121.45.105`
- ローカル IP: `192.168.0.14`

---

## Part 2: Windows Miniconda インストール

### Step 2-1: ダウンロード

[Miniconda 公式](https://docs.conda.io/projects/miniconda/en/latest/) から Windows 64-bit をダウンロード。

### Step 2-2: インストール時の重要設定

- **Installation type**: "Just Me"
- ☑ **Add Miniconda to my PATH**
- **Install location**: `C:\Users\[username]\miniconda3`（デフォルト推奨）

### Step 2-3: インストール確認

新しい PowerShell で：

```powershell
conda --version
```

バージョンが表示されたら成功。

---

## Part 3: Windows Kaggle 環境構築

### Step 3-1: conda 利用規約に同意

```powershell
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
```

### Step 3-2: Kaggle 環境を作成

```powershell
conda create -n kaggle python=3.11 -y
```

### Step 3-3: 環境を有効化

```powershell
conda activate kaggle
python --version
```

**Python 3.11.x が表示されたら成功。**

### Step 3-4: 必要なパッケージをインストール

```powershell
conda activate kaggle
pip install kaggle pandas numpy scikit-learn torch torchvision pytorch-lightning xgboost lightgbm matplotlib seaborn jupyter
```

**インストール完了まで数分待ちます。**

### Step 3-5: GPU（cu128）の確認（オプション）

```powershell
conda activate kaggle
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
python -c "import torch; print('CUDA available:', torch.cuda.is_available())"
```

**CUDA available: True が表示されたら成功。**

---

## Part 4: Kaggle API 認証設定

### Step 4-1: Kaggle API トークンを取得

1. [Kaggle 設定ページ](https://www.kaggle.com/account) にログイン
2. 「API」セクションで「Create New Token」をクリック
3. トークンをコピー（例：`KGAT_xxxxx`）

### Step 4-2: PowerShell プロファイルに設定

```powershell
notepad $PROFILE
```

以下を貼り付け：

```powershell
# Kaggle API Token
$env:KAGGLE_API_TOKEN = "KGAT_xxxxx"  # 自分のトークンに置き換え

# Miniconda PATH（必要に応じて）
$env:Path += ";C:\Users\[username]\miniconda3\Scripts"
```

保存して PowerShell を再起動。

### Step 4-3: 認証確認

```powershell
conda activate kaggle
kaggle competitions list
```

**Kaggle コンペ一覧が表示されたら成功。**

---

## Part 5: 作業フォルダ構成

### Step 5-1: フォルダを作成

```powershell
cd C:\cloud\AI\claude_code\kaggle-workspace
mkdir data notebooks scripts models config
```

### Step 5-2: フォルダ構成

```
C:\cloud\AI\claude_code\kaggle-workspace\
├── data/          ← Kaggle データセット
├── notebooks/     ← Jupyter notebooks
├── scripts/       ← Python スクリプト
├── models/        ← 学習済みモデル
└── config/        ← 設定ファイル
```

---

## Part 6: Ubuntu クリーンアップ

### Step 6-1: Ubuntu に接続

VS Code Remote SSH または Tailscale + SSH：

```bash
ssh user@ubuntu-host
```

### Step 6-2: Miniconda を削除

```bash
# Miniconda 環境を削除
rm -rf ~/.anaconda
rm -rf ~/.conda
rm -rf ~/miniconda3

# Miniconda インストーラーも削除
rm ~/Miniconda3-latest-Linux-x86_64.sh
```

### Step 6-3: 削除確認

```bash
ls -la ~ | grep -E "anaconda|conda|miniconda"
```

**何も出なければ削除完了。**

### Step 6-4: .bashrc から conda 初期化ブロックを削除

```bash
# バックアップを作成
cp ~/.bashrc ~/.bashrc.backup

# 編集
nano ~/.bashrc
```

以下のブロックを探して削除：

```bash
# >>> conda initialize >>>
...
# <<< conda initialize <<<
```

削除方法（nano）：
- **Ctrl+V**: Page Down（末尾付近に conda ブロックがある）
- **Ctrl+K**: 行削除（複数行は繰り返す）
- **Ctrl+X**: 保存して終了

### Step 6-5: 復元が必要な場合

```bash
cp ~/.bashrc.backup ~/.bashrc
```

### Step 6-6: クリーンアップ確認

新しいターミナルセッションで：

```bash
echo $CONDA_DEFAULT_ENV
```

**何も出なければ成功。**

---

## Part 7: Claude Code でのリモート実行（Windows）

### Windows Claude Code CLI で実行

```powershell
cd C:\cloud\AI\claude_code\kaggle-workspace
claude code --working-dir .
```

プロンプト例：

```
kaggle competitions list を実行してください
```

Claude Code が自動的に Kaggle 環境でコマンド実行。

---

## Part 8: トラブルシューティング

### エラー: `conda: command not found`

**原因**: PowerShell プロファイルの初期化に失敗

**対処**:

```powershell
conda init powershell
# PowerShell を完全に再起動
```

### エラー: `KAGGLE_API_TOKEN: Unauthorized`

**原因**: API トークンが無効または期限切れ

**対処**: Kaggle 設定ページで新しいトークンを生成

```powershell
$env:KAGGLE_API_TOKEN = "KGAT_新しいトークン"
```

### エラー: `Could not find conda environment: kaggle`

**原因**: kaggle 環境が作成されていない

**対処**:

```powershell
conda create -n kaggle python=3.11 -y
conda activate kaggle
pip install kaggle pandas numpy ...
```

### エラー: `CUDA available: False`（GPU を使いたい場合）

**原因**: PyTorch が CPU 版でインストールされた

**対処**:

```powershell
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

---

## Part 9: ファイル操作リファレンス

### PowerShell

```powershell
# ディレクトリ作成
mkdir folder1 folder2 folder3
# または
@('folder1', 'folder2', 'folder3') | ForEach-Object { mkdir $_ }

# ディレクトリ移動
cd C:\path\to\directory

# 再帰的に削除
rm -r folder_name

# ファイル確認
dir
ls -la

# 環境変数設定（一時的）
$env:VAR_NAME = "value"

# 環境変数設定（永続的）
notepad $PROFILE
# ファイルに追記して保存
```

### Bash（Ubuntu）

```bash
# ディレクトリ作成
mkdir folder1 folder2 folder3

# ディレクトリ移動
cd ~/path/to/directory

# 再帰的に削除
rm -rf folder_name

# ファイル確認
ls -la

# テキストエディタ
nano ~/.bashrc
# または
vim ~/.bashrc

# バックアップ
cp original_file backup_file

# 復元
cp backup_file original_file
```

---

## Part 10: 最終構成図

```
┌─────────────────────────────────────────┐
│           インターネット / Tailscale    │
└──────────────┬──────────────────────────┘
               │
        ┌──────┴──────┐
        │             │
    ┌───▼────┐   ┌───▼─────┐
    │ Windows│   │ Ubuntu  │
    │ (SSH)  │   │ (SSH)   │
    └───┬────┘   └───┬─────┘
        │             │
    ┌───▼─────────┐   │
    │ Kaggle Env  │   │
    │ - Python    │   │
    │ - Kaggle CLI│   │
    │ - PyTorch   │   │
    └─────────────┘   │
                 ┌────▼──────────┐
                 │ LLM Env       │
                 │ - Ollama      │
                 │ - Open WebUI  │
                 │ - SearXNG     │
                 └───────────────┘
```

---

## まとめ

| ステップ | 内容 |
|---------|------|
| 1 | Windows OpenSSH サーバー有効化 |
| 2 | Windows Miniconda インストール |
| 3 | Windows Kaggle 環境作成 |
| 4 | Kaggle API トークン設定 |
| 5 | 作業フォルダ構成 |
| 6 | Ubuntu Miniconda 削除 |
| 7 | Claude Code リモート実行設定 |

これで、Windows Kaggle 環境が完成し、Ubuntu は LLM 環境に特化した構成になりました。

