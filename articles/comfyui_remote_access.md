# ComfyUIを外部PCからTailscale経由でリモートアクセスする

> Windows上で動作しているComfyUIに、Tailscaleを使って外出先や別のPCからブラウザでアクセスできるようにする手順をまとめます。追加のサーバー構築は不要で、起動オプションの変更とTailscaleのインストールだけで実現できます。

## 構成イメージ

```
仕事用PC（ブラウザ）
└── http://100.99.109.15:8188（TailscaleのWindows IP）
        ↓ どこのネットワークからでもOK
プライベートPC（Windows）
└── ComfyUI（ポート8188）
    └── NVIDIA GeForce RTX 4050 Laptop GPU
```

---

## 前提条件

- ComfyUI（Windows版ポータブル）がインストール済み
- 仕事用PCとプライベートPCの2台がある

---

## Step 1: ComfyUIの起動オプションを変更

ComfyUIのインストールフォルダにある`run_nvidia_gpu.bat`を編集する。

**変更前：**
```bat
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build
```

**変更後：**
```bat
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --listen 0.0.0.0
```

`--listen 0.0.0.0`を追加するだけ。これでlocalhost以外からのアクセスを受け付けるようになる。

起動ログに以下が表示されればOK：
```
To see the GUI go to: http://0.0.0.0:8188
```

---

## Step 2: Windowsファイアウォールの設定

PowerShellを**管理者として起動**して実行：

```powershell
netsh advfirewall firewall add rule name="ComfyUI" dir=in action=allow protocol=TCP localport=8188
```

---

## Step 3: Tailscaleのインストール（両PC）

**プライベートPC（Windows）とアクセスする仕事用PCの両方**にTailscaleをインストールする。

1. `https://tailscale.com/download` からWindows用インストーラーをダウンロード
2. インストール後、**同じアカウント**（GoogleまたはGitHub）でログイン

### TailscaleのIPアドレス確認

タスクバーのTailscaleアイコンをクリックして`100.x.x.x`形式のIPアドレスを確認する。

```
This device: desktop-k2pr5tb-1 (100.99.109.15)
```

---

## Step 4: 仕事用PCからアクセス

仕事用PCのブラウザで：

```
http://100.99.109.15:8188
```

（`100.99.109.15`はプライベートPCのTailscale IP）

ComfyUIの画面が表示されればOK。

---

## パフォーマンスについて

| 項目 | 影響 |
|------|------|
| 画像生成速度 | 変化なし（GPU処理はローカルと同じ） |
| UI表示速度 | 初回は遅い（Tailscale経由の転送） |
| 画像表示速度 | やや遅い（画像データの転送） |

**初回アクセス後はブラウザキャッシュが効くため2回目以降は改善される。**

生成処理自体はプライベートPC側のGPUで行われるため、生成速度はローカルと変わらない。

---

## ハマりポイント

| 問題 | 原因 | 対処法 |
|------|------|--------|
| 外部からアクセスできない | `--listen 0.0.0.0`が未設定 | batファイルにオプション追加 |
| Tailscale経由で繋がらない | プライベートPC側にTailscaleが未インストール | 両PCにインストールして同じアカウントでログイン |
| ファイアウォールでブロックされる | Windowsファイアウォールの設定 | PowerShellでポート8188を開放 |
| UIが遅い | ネットワーク転送 | 2回目以降はキャッシュで改善 |

---

## まとめ

- **`--listen 0.0.0.0`** オプションを追加するだけで外部アクセスが可能になる
- **Tailscale**を両PCにインストールして同じアカウントでログインするだけでVPN接続が完成
- 生成速度はローカルと変わらないため、実用上問題なく使える
- Open WebUI（ローカルLLM）と同じTailscaleネットワーク上で動くので、一元管理が可能
