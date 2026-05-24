---
title: "Tailscaleで自宅のローカルLLMをどこからでも使う" # 記事のタイトル
emoji: "🌏" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア記事
topics: ["locaLLM","tailscale","ollama","openwebui","vpn"] # タグ。["markdown", "rust", "aws"]のように指定する
published: true # 公開設定（falseにすると下書きに保存されます。）
---

# Tailscaleで自宅のローカルLLMをどこからでも使う

> 自宅PCで動かしているOllama + Open WebUIに、外出先からでもブラウザでアクセスできるようにします。Tailscaleを使えば、ルーターの設定変更もポート開放も不要。アカウント登録とインストールだけで完結します。

## 前提

この記事では、自宅PCにすでにOllama + Open WebUIが構築済みであることを前提にしています。まだの方は先に以下を参照してください。

- [WSL2上にローカルLLM環境を構築してどこからでもアクセスする]（前回記事）

| 項目 | 内容 |
|------|------|
| OS | Windows 11 + WSL2 / Ubuntu 22.04 |
| GPU | NVIDIA RTX 4050 Laptop（VRAM 6GB） |
| LLM | Ollama + Qwen3:4b |
| UI | Open WebUI（ポート8080） |

---

## Tailscaleとは

Tailscaleは、複数のデバイスを**同じプライベートネットワーク上にいるかのように繋ぐ**ツールです。

一言でいうと「インストールして同じアカウントでログインするだけで使えるVPN」です。

| 普通のVPN | Tailscale |
|-----------|-----------|
| サーバーを自前で立てる必要がある | サーバー不要 |
| ルーターのポート開放が必要 | ポート開放不要（NAT越え対応） |
| 設定が複雑 | インストールとログインだけ |
| 通信がサーバー経由になり遅い | デバイス間直接通信で高速 |

内部的にはWireGuardというモダンなVPNプロトコルを使っています。無料プランで最大100台まで接続できます。

> VPNやNASの概念については、改めて「そもそも論」記事でまとめる予定です。

---

## 構成イメージ

```
外出先のPC・スマホ（ブラウザ）
    │
    │ Tailscaleネットワーク（100.x.x.x）
    │ ← どこのネットワークからでもOK
    ↓
自宅PC（Ubuntu / WSL2）
├── Open WebUI（ポート8080）  ← ブラウザで操作
└── Ollama（ポート11434）
    └── Qwen3:4b（GPU動作）
```

---

## Step 1: Tailscaleアカウント作成

[tailscale.com](https://tailscale.com) にアクセスしてGoogleまたはGitHubアカウントでサインアップします。

---

## Step 2: 自宅PC（Ubuntu / WSL2）にTailscaleをインストール

WSL2のUbuntu上でインストールします。

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

インストール後、起動してログイン：

```bash
sudo tailscale up
```

表示されたURLをブラウザで開き、Step 1で作成したアカウントでログインします。

```
To authenticate, visit:
https://login.tailscale.com/a/xxxxxxxxxx
```

認証が完了するとターミナルに戻ります。

### TailscaleのIPアドレス確認

```bash
tailscale ip
# 100.x.x.x が表示される
```

この `100.x.x.x` が自宅PCのTailscale上のIPアドレスです。メモしておきます。

```bash
tailscale status
# 接続済みのデバイス一覧が表示される
```

---

## Step 3: アクセスする側のPCにもTailscaleをインストール

外出先で使うPC（WindowsでもMacでも）にもTailscaleをインストールします。

- Windowsの場合：[tailscale.com/download](https://tailscale.com/download) からインストーラーをダウンロード
- Macの場合：App StoreまたはHomebrew（`brew install tailscale`）

インストール後、**同じアカウント**でログインします。

---

## Step 4: 外部からOpen WebUIにアクセス

外出先のPCのブラウザで以下のURLを開きます。

```
http://100.x.x.x:8080
```

（`100.x.x.x`はStep 2で確認した自宅PCのTailscale IP）

Open WebUIの画面が表示されればOKです。

---

## Open WebUIを自動起動させる

毎回 `docker start` するのが面倒な場合は、WSL2起動時に自動でOpen WebUIが立ち上がるよう設定します。

Docker起動コマンドに `--restart always` を付けていれば、Dockerデーモンと一緒に自動起動します。

```bash
# Dockerの自動起動を確認
sudo systemctl is-enabled docker
# enabled と表示されればOK

# 無効の場合は有効化
sudo systemctl enable docker
```

WSL2自体の自動起動については、別途設定が必要です（Windowsのタスクスケジューラ等）。

---

## ハマりポイント

| 問題 | 原因 | 対処法 |
|------|------|--------|
| `tailscale up` でエラーが出る | sudoが必要 | `sudo tailscale up` で実行 |
| IPアドレスは表示されるが繋がらない | Open WebUIが起動していない | `sudo docker ps` で確認、`sudo docker start open-webui` で起動 |
| 外出先のPCから見えない | アクセスする側にTailscaleが未インストール or 別アカウント | 同じアカウントでログイン |
| WSL2を再起動するとTailscaleが切れる | WSL2はシャットダウン時にプロセスが落ちる | `sudo tailscale up` を再実行 |

---

## パフォーマンスについて

| 項目 | 影響 |
|------|------|
| LLMの生成速度 | 変化なし（GPU処理は自宅PCのまま） |
| UIの表示速度 | 初回は少し遅い、2回目以降はキャッシュで改善 |
| 回答のストリーミング | Tailscale経由でも問題なく動作 |

生成処理は自宅PCのGPUが担うため、ネットワーク越しでも生成速度は落ちません。テキストの転送量は小さいので、体感的にはほぼローカルと変わらない使い心地です。

---

## まとめ

- **Tailscale**はインストールして同じアカウントでログインするだけ。ルーター設定不要
- WSL2のUbuntu上にインストールすれば、Open WebUIにそのまま外部からアクセスできる
- 生成速度はローカルと変わらないため、外出先でもフルに使える

自宅PCが「どこからでも使えるプライベートAIサーバー」になります。
今回はローカルLLMを使いたいという動機でしたが、どんどんできることが増えそうな感覚になりました。

---

## 次回予告

これからも色々tailscaleを使っていきたいですね！！
ということで次回は **Tailscale + Nextcloud** でNASサーバーを構築しようかと思います。最近は画像生成もしていて（今後記事にしたいですね）自宅PCのストレージをクラウドストレージのように外から使えるようにしたいと思っています。

また後日、「そもそもVPNとNASって何？」という概念的な話をまとめた記事も書く予定です。
