---
title: "RTX 5070 Ti で PyTorch が動かなかった原因は cu128 が必要だったこと"
emoji: "🔧"
type: "tech"
topics: ["pytorch", "cuda", "rtx5070ti", "blackwell", "conda"]
published: false
---

:::message
この記事で話さないこと
- Windows 11 や Miniconda のインストール方法
- NVIDIA ドライバーの更新手順
- conda 環境の基本操作
:::

## 前提

### 環境
- Windows 11
- NVIDIA RTX 5070 Ti（16GB VRAM、Blackwell アーキテクチャ）
- Miniconda
- conda 環境名: `kaggle`、Python 3.11

### やりたかったこと
Kaggle コンペ用に GPU を使える PyTorch 環境を構築したかった。

## エラーの内容

PyTorch 公式サイトの案内に従い、`cu121` 版をインストールしたところ、GPU が認識されなかった。

```python
import torch
print(torch.cuda.is_available())
# False
```

また、実際に GPU を使おうとすると以下のような警告が出ていた（メッセージの細部は正確には残していない）。

```
NVIDIA GeForce RTX 5070 Ti with CUDA capability sm_120 is not compatible
with the current PyTorch installation. The current PyTorch install supports
CUDA capabilities sm_50 sm_60 sm_70 sm_75 sm_80 sm_86 sm_90.
```

## 原因

RTX 5070 Ti は Blackwell アーキテクチャの GPU で、CUDA の compute capability は `sm_120`。
一方、PyTorch の通常ビルド（`cu121` など）に含まれるコンパイル済みカーネルは `sm_90`（Ada Lovelace、RTX 40xx 世代）までしか対応していない。

そのため、デバイス自体は認識されていても、実際の演算を実行しようとするとカーネルが見つからずに失敗する。この問題は Blackwell GPU 全般（RTX 5070 / 5070 Ti / 5080 / 5090）で報告されている。

## 対策

PyTorch の `cu128` 版（CUDA 12.8 対応）をインストールする必要があった。
自分の環境では conda 環境を使っていたので、`conda install` で入れた。

```bash
conda activate kaggle
conda install pytorch torchvision torchaudio pytorch-cuda=12.8 -c pytorch -c nvidia
```

インストール後に確認:

```python
import torch
print(torch.cuda.is_available())
# True
print(torch.cuda.get_device_name(0))
# NVIDIA GeForce RTX 5070 Ti
```

動作することを確認できた。

:::message
pip 派の場合は `pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128` の形で nightly ビルドを指定する方法が広く使われている。自分は conda 環境の一貫性を優先して `conda install` を選んだ。
:::

## まとめ

- RTX 50 系（Blackwell）は `sm_120` で、PyTorch の通常ビルドには含まれていない
- `cu128` 版の PyTorch を入れることで解決する
- 新しい GPU を使うときは、PyTorch 側の対応状況を事前に確認したほうが早い

## 参考

https://gist.github.com/Keven1894/9a8f3b1a2ac44614c2b922e25041b05c

https://discuss.pytorch.org/t/nvidia-geforce-rtx-5070-ti-with-cuda-capability-sm-120/221509

https://github.com/ultralytics/ultralytics/issues/21162
