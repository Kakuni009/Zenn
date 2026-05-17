# 新PC（RTX 5070 Ti）でGPU開発環境 + ファイルサーバーを構築した話

> Intel Core Ultra 7 265K + RTX 5070 Ti（16GB VRAM）の新PCにWSL2 + CUDA + Kaggle環境 + ローカルLLM + Nextcloudファイルサーバーを構築した手順と、旧PC（RTX 4050 6GB）との比較をまとめます。

---

## スペック

| 項目 | 旧PC | 新PC |
|------|------|------|
| CPU | Intel Core i9-13900H | Intel Core Ultra 7 265K |
| GPU | RTX 4050 Laptop 6GB | RTX 5070 Ti 16GB |
| RAM | 16GB | 32GB |
| OS | Windows 11 | Windows 11 |

---

## ハマりポイント1：PyTorchのCUDAバージョン

RTX 5070 TiはCUDA 13.2対応のため、旧PCで使っていた`cu121`では動作しない。

**旧PCのコマンド（動かない）：**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

**新PCのコマンド（正解）：**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

CUDA 13.2に対応した`cu128`を使う必要がある。

### 確認方法

```bash
nvidia-smi
# CUDA Version: 13.2 が表示されることを確認
```

動作確認：

```bash
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
# 2.11.0+cu128
# True
# NVIDIA GeForce RTX 5070 Ti
```

---

## ハマりポイント2：apt-getで404エラー

SSHサーバーインストール時に404エラーが発生：

```
E: Failed to fetch .../openssh-server_8.9p1-3ubuntu0.13_amd64.deb  404  Not Found
```

**原因：** パッケージリストが古い

**対処法：**
```bash
sudo apt update
sudo apt install openssh-server -y
```

`apt update`を先に実行してからインストールする。

---

## ローカルLLMの性能向上

VRAMが6GB→16GBになったことで動かせるモデルが大幅に拡張された。

| モデル | 旧PC（6GB） | 新PC（16GB） |
|--------|------------|-------------|
| qwen3:8b | ✅ ギリギリ | ✅ 快適 |
| qwen3:14b | ❌ 不可 | ✅ 快適・高速 |
| gemma3:27b-it-qat | ❌ 不可 | ✅ 快適 |

**体感速度：** 旧PCで2〜3分かかっていた回答が数秒〜数十秒に短縮。

---

## Nextcloudファイルサーバーの構築

### インストール

```bash
mkdir -p ~/nextcloud/data

sudo docker run -d \
  --name nextcloud \
  --network=host \
  --restart always \
  -e NEXTCLOUD_TRUSTED_DOMAINS="localhost 100.x.x.x" \
  -v ~/nextcloud/data:/var/www/html \
  nextcloud
```

ブラウザで`http://localhost`にアクセスして初期設定。

### ハマりポイント：trusted_domainsの設定

外部からアクセスする際に「ホストを見つけられません」エラーが出る場合：

```bash
# 設定確認
sudo docker exec --user www-data nextcloud php occ config:system:get trusted_domains

# IPを追加
sudo docker exec --user www-data nextcloud php occ config:system:set trusted_domains 1 --value=100.x.x.x
```

### ハマりポイント：ポートマッピングvsネットワークホスト

通常のポートマッピング（`-p 8181:80`）ではTailscale経由で外部からアクセスできない場合がある。

**解決策：** `--network=host`を使う。

```bash
# ✅ 外部からアクセスできる設定
sudo docker run -d \
  --name nextcloud \
  --network=host \
  --restart always \
  -e NEXTCLOUD_TRUSTED_DOMAINS="localhost 100.x.x.x" \
  -v ~/nextcloud/data:/var/www/html \
  nextcloud
```

この場合アクセスURLはポート指定なし：
```
http://100.x.x.x
```

### アクセス方法

| 方法 | URL | 用途 |
|------|-----|------|
| ブラウザ | `http://100.x.x.x` | どこからでも |
| スマホアプリ | Nextcloudアプリ → `http://100.x.x.x` | カメラバックアップ等 |
| デスクトップアプリ | nextcloud.com/install | 自動同期 |
| WebDAV | `http://100.x.x.x/remote.php/dav/files/ユーザー名/` | エクスプローラーからマウント |

---

## 新PCの最終構成

```
新PC（Windows 11）
└── WSL2 / Ubuntu 22.04
    ├── Kaggle GPU環境
    │   ├── PyTorch 2.11.0+cu128
    │   ├── JupyterLab
    │   └── Kaggle CLI
    ├── Ollama
    │   ├── qwen3:14b（汎用・AtCoder解説）
    │   └── gemma3:27b-it-qat（日記・壁打ち）
    ├── Open WebUI（ポート8080）
    ├── Nextcloud（ポート80）
    └── Tailscale（リモートアクセス）
```

---

## まとめ

- **CUDA 13.2対応**：RTX 5070 Tiは`cu128`が必要。旧環境のコマンドをそのまま使うと動かない
- **apt updateは必須**：パッケージインストール前に必ず実行
- **16GB VRAMの恩恵**：27Bモデルが快適に動作。旧PCで発生していたVRAM枯渇問題が解消
- **Nextcloudの外部アクセス**：`--network=host`でTailscale経由のアクセスが安定する
- **Tailscaleで統一管理**：スマホ・外出先PCからNextcloud・Open WebUI全てにアクセス可能
