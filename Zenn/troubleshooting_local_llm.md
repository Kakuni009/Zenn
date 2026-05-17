# ローカルLLM環境のトラブルシューティング記録

> 2026年3月20日に発生したOllama + Open WebUI環境の障害と、Tailscale接続不能の原因・対処法をまとめます。

---

## 障害1: Open WebUIのUIが更新されなくなった

### 症状
- チャットの回答が完了しているのにUIがくるくるしたまま止まらない
- 新しいメッセージが送れなくなる

### 原因
複数の重いモデル（qwen3:8b、qwen2.5-coder:7b）を切り替えながら使用したことでVRAMが枯渇し、Ollamaが500エラーを返した。

```
Mar 20 17:09:50 ollama[8667]: [GIN] 500 | 23.534s | POST "/api/chat"
```

OllamaのログにVRAMの再確保処理も記録されていた：
```
ggml_backend_cuda_device_get_memory: utilizing NVML...
```

### 対処法

```bash
sudo systemctl restart ollama
sudo docker restart open-webui
```

この2コマンドで復旧。

### 予防策
- 複数の重いモデルを短時間で切り替えない
- 使い終わったモデルはOllamaから明示的にアンロードする

```bash
# モデルのアンロード
ollama stop qwen3:8b
```

---

## 障害2: 仕事用PCからOpen WebUIに接続できなくなった

### 症状
- `http://100.103.145.2:8080` にアクセスできない
- Tailscaleのステータスが`offline`または`-`になっている

### 原因（最初の仮説）
障害1の対処でOllamaとDockerを再起動した際に、Tailscaleのデーモンも影響を受けて接続が切れた。

確認したステータス：
```
100.103.145.2   desktop-k2pr5tb    linux    offline  ← Ubuntu側が切れていた
100.99.109.15   desktop-k2pr5tb-1  windows  active
```

さらに調整サーバーへの接続エラーも発生：
```
Unable to connect to the Tailscale coordination server to synchronize 
the state of your tailnet.
```

### ⚠️ 真の原因：WiFiを切り替えたから

色々と再起動を試みた後に気づいたのだが、**本当の原因はWiFiを別のネットワークに切り替えたことだった。**

```
WiFiを変更
└── PCのIPアドレスが変わる
    └── TailscaleがIPの変更を検知・再同期が必要になる
        └── 一時的にofflineになる
```

Tailscaleは通常WiFi切り替え後に自動で再接続するが、タイミングによっては手動で再接続が必要になる。

**つまりOllamaもDockerも再起動する必要はなかった。**

### 本当に必要だった対処法

```bash
sudo tailscale up
```

**これだけで復旧する。**

### 対処法（念のため順番に試す場合）

**Step 1: まずこれだけ試す（WiFi切り替え後はこれで十分）**
```bash
sudo tailscale up
```

**Step 2: それでも繋がらない場合**
```bash
sudo systemctl restart tailscaled
sudo tailscale up
```

**Step 3: 最終手段**
```bash
sudo tailscale up --reset
```

**Step 4: ステータス確認**
```bash
tailscale status
```

### Tailscaleステータスの見方

| 表示 | 意味 |
|------|------|
| `active` | 最近通信あり、正常 |
| `idle` | しばらく通信なし、でも接続可能 |
| `-` | 通信履歴なし、でも接続は可能な場合あり |
| `offline` | 接続切れ、要再起動 |

**重要：** ステータスが`-`でも実際には接続できる場合がある。ステータスだけで判断せず、実際にブラウザでアクセスして確認すること。

---

## 障害3: UIのストリーミングが止まらない

### 症状
- 回答は完了しているのに、UIのくるくるが止まらない
- Tailscale経由でアクセスしている時に発生しやすい

### 原因
Tailscale経由のネットワーク遅延により、ストリーミングの終了シグナルがOpen WebUIに届かないことがある。

### 対処法

**一時的な対処：**
ページをリロード（F5）

**恒久的な対処：**
Open WebUIのストリーミングをオフにする。

1. Open WebUI右上のアイコン → 設定
2. **インターフェース** → **応答のストリーミング** をオフ
3. 保存

回答が一括で返ってくるようになるのでくるくるが発生しなくなる。

---

## 障害まとめ・復旧手順チートシート

```bash
# 1. Ollamaの再起動
sudo systemctl restart ollama

# 2. Open WebUIの再起動
sudo docker restart open-webui

# 3. Tailscaleの再起動
sudo systemctl restart tailscaled
sudo tailscale up

# 4. 全部まとめて再起動（最終手段）
sudo systemctl restart ollama
sudo docker restart open-webui
sudo systemctl restart tailscaled
sudo tailscale up
```

---

## 根本的な原因と教訓

| 教訓 | 対策 |
|------|------|
| VRAM 6GBは複数モデルの同時ロードに対応できない | 1モデルずつ使う、使い終わったらアンロード |
| **WiFiを切り替えるとTailscaleが一時的にofflineになる** | **`sudo tailscale up`だけで復旧できる** |
| ステータス表示が不安定でも実際は繋がっている場合がある | ブラウザで実際にアクセスして確認する |
| 焦って色々再起動すると本当の原因が見えにくくなる | まず原因を特定してから対処する |

---

## 後記：結局WiFiのせいだった

今回の障害対応を振り返ると、かなり遠回りをしてしまった。

Ollamaのログに500エラーが出ていたこと、Tailscaleのステータスがofflineだったことから「サービスが壊れた」と判断して次々と再起動を試みた。しかし本当の原因は**WiFiを別のネットワークに切り替えたこと**だった。

Tailscaleを使っていると「どこのネットワークからでも繋がる」という安心感があるが、**WiFi切り替え直後は一時的に再同期が必要になる**ことがある。

```bash
# これだけで良かった
sudo tailscale up
```

エンジニアあるあるの「複雑な原因を疑って、シンプルな原因を見落とす」パターンそのものだった。トラブルシューティングの際は、まず直前に何をしたか（WiFiを変えた、PCを再起動した等）を確認するのが先決だと改めて学んだ。
