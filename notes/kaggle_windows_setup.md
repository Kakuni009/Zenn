# Windows での Kaggle 環境構築ガイド
## SSH + Claude Code リモート実行対応

---

## 概要

Windows PC 上に Kaggle 開発環境を構築し、SSH 経由でリモートから Claude Code で実行可能にする手順を記録します。

**環境：**
- Windows 11
- Miniconda（Python 3.11）
- Kaggle CLI
- OpenSSH サーバー

---

## Step 1: OpenSSH サーバーのセットアップ

### 1-1. SSH サーバーをインストール

管理者権限の PowerShell で実行：

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### 1-2. SSH サーバーを起動・自動化

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
```

**Status が "Running" なら成功。**

### 1-3. Windows の IP アドレス確認

```powershell
ipconfig
```

`IPv4 Address` または `Tailscale` の IP を記録。

**例：**
```
Tailscale:     100.121.45.105
Local Network: 192.168.0.14
```

---

## Step 2: Miniconda のインストール

### 2-1. ダウンロード

[Miniconda 公式サイト](https://docs.conda.io/projects/miniconda/en/latest/) から Windows 64-bit 版をダウンロード。

### 2-2. インストール時の重要設定

インストーラーを実行して、**以下にチェック**：

- ☑ `Add installation to my PATH environment variable`
- ☑ `Register Miniconda3 as my default Python`

### 2-3. インストール確認

PowerShell を新しく開き直して：

```powershell
conda --version
```

バージョンが表示されたら成功。

---

## Step 3: Kaggle 専用環境の構築

### 3-1. conda 利用規約に同意

```powershell
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
```

### 3-2. Kaggle 環境を作成

```powershell
conda create -n kaggle python=3.11 -y
```

### 3-3. 環境を有効化

```powershell
conda activate kaggle
python --version
```

**Python 3.11.x が表示されたら成功。**

---

## Step 4: 必要なパッケージをインストール

```powershell
conda activate kaggle
pip install kaggle pandas numpy scikit-learn torch torchvision pytorch-lightning xgboost lightgbm matplotlib seaborn jupyter
```

**インストール完了まで数分待ちます。**

---

## Step 5: Kaggle API 認証設定

### 5-1. Kaggle から新しい API トークンを取得

1. [Kaggle 設定ページ](https://www.kaggle.com/account) にログイン
2. 「API」セクションで「Create New Token」をクリック
3. `kaggle.json` がダウンロードされる（またはトークンを記録）

### 5-2. PowerShell プロファイルに環境変数を設定

**理由：** 毎回トークンを設定しなくて済む

```powershell
# PowerShell プロファイルファイルを作成
New-Item -Path $PROFILE -Type File -Force

# メモ帳で編集
notepad $PROFILE
```

以下を貼り付け、保存：

```powershell
# Kaggle API Token
$env:KAGGLE_API_TOKEN = "KGAT_xxxxx"  # 自分のトークンに置き換え

# conda 初期化
conda init powershell
```

**注：** 実行ポリシーエラーが出たら：

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 5-3. 認証確認

PowerShell を再起動して：

```powershell
conda activate kaggle
python -m kaggle.cli competitions list
```

**Kaggle コンペ一覧が表示されたら成功。**

---

## Step 6: Claude Code でのリモート実行設定

### 6-1. Windows SSH 情報をメモ

- **IP アドレス：** `100.121.45.105` (Tailscale) または `192.168.0.14` (ローカルネット)
- **ユーザー名：** `Tau009`
- **ディレクトリ：** `C:\cloud\AI\claude_code\kaggle-workspace`

### 6-2. Claude Code CLI で実行

デスク上で：

```powershell
cd C:\cloud\AI\claude_code\kaggle-workspace
claude code --working-dir .
```

プロンプト例：

```
kaggle competitions list を実行してください
```

### 6-3. スマホアプリから遠隔実行（今後の実験）

スマホアプリ Claude Code で：

```
Windows Kaggle 環境で python --version を実行
```

と指示 → SSH 経由で実行可能（実装確認待ち）

---

## Step 7: PyTorch の GPU 設定確認

```powershell
conda activate kaggle
python -c "import torch; print('CUDA available:', torch.cuda.is_available()); print('CUDA version:', torch.version.cuda)"
```

**cu128 が表示されたら、RTX 5070 Ti で正しく動作します。**

---

## 使用例

### Kaggle コンペデータのダウンロード

```powershell
conda activate kaggle
kaggle competitions download -c [competition-name] -p ./data
```

### Jupyter Lab の起動

```powershell
conda activate kaggle
jupyter lab --ip=0.0.0.0 --port=8888
```

ブラウザで `http://localhost:8888` にアクセス。

---

## トラブルシューティング

### `kaggle: command not found`

**原因：** KAGGLE_API_TOKEN が設定されていない

**対処：**

```powershell
$env:KAGGLE_API_TOKEN = "KGAT_xxxxx"
python -m kaggle.cli competitions list
```

### `401 Unauthorized`

**原因：** API トークンが無効または期限切れ

**対処：** Kaggle 設定ページで新しいトークンを生成

### `PowerShell スクリプト実行ポリシーエラー`

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## まとめ

| ステップ | 内容 |
|---------|------|
| 1 | OpenSSH サーバー有効化 |
| 2 | Miniconda インストール |
| 3 | conda 環境作成 |
| 4 | パッケージインストール |
| 5 | Kaggle API トークン設定 |
| 6 | Claude Code リモート実行対応 |
| 7 | PyTorch GPU 確認 |

これで、Windows Kaggle 環境が完成し、Claude Code でリモート実行可能になります。

