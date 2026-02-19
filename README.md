# diary-bot

Discordの指定チャンネルに投稿されたメッセージを、Obsidian Vaultにmarkdownファイルとして自動保存するBotです。

## 機能

- 指定チャンネルのメッセージを監視し、日記として保存
- 1日1ファイル（`YYYY-MM-DD.md`）に時刻付きで追記
- 保存成功時に📝リアクションで通知
- Bot自身やWebhookのメッセージは自動スキップ

## 出力フォーマット

```markdown
## 21:30

今日はカレーを作った

---

## 23:15

明日は早起きしないと

---
```

## アーキテクチャ

クリーンアーキテクチャ + DDDを採用しています。

```
src/
├── domain/           # ビジネスロジック（純粋、外部依存なし）
│   ├── diary-entry.ts      # Entity: 日記エントリ
│   ├── diary-content.ts    # Value Object: コンテンツのバリデーション
│   ├── diary-repository.ts # Repositoryインターフェース
│   └── result.ts           # エラーハンドリング用Resultモナド
├── application/      # ユースケース
│   └── diary-handler.ts    # Discordメッセージの処理・振り分け
├── infrastructure/   # 外部実装
│   └── obsidian-diary-repository.ts  # ファイルシステムへの保存
├── config.ts         # 環境変数ローダー
└── index.ts          # エントリーポイント
```

## セットアップ

### 前提条件

- Node.js v20以上
- Discord Bot Token（[Discord Developer Portal](https://discord.com/developers/applications)で取得）

### インストール

```bash
git clone https://github.com/yzksy-st/diary-bot.git
cd diary-bot
npm install
```

### 環境変数の設定

プロジェクトルートに`.env`ファイルを作成：

```env
DISCORD_BOT_TOKEN=your_bot_token
DIARY_CHANNEL_ID=your_channel_id
OBSIDIAN_VAULT_PATH=/path/to/your/vault
```

### ビルドと実行

```bash
# ビルド
npm run build

# 実行
npm start

# 開発モード
npm run dev
```

### テスト

```bash
npm test
```

## pm2でのデーモン化（サーバー運用）

```bash
npm install -g pm2

# 起動
pm2 start dist/index.js --name diary-bot

# サーバー再起動時の自動起動設定
pm2 startup
pm2 save
```

## Obsidian Vaultの準備

日記の保存先として、Obsidian Vault用のプライベートリポジトリを別途作成してください。

1. GitHubで新しい**プライベートリポジトリ**を作成（例: `obsidian-vault`）
2. ローカルにクローンし、`.env`の`OBSIDIAN_VAULT_PATH`にそのパスを設定
3. [Obsidian Git](https://github.com/denolehov/obsidian-git)プラグインを使えば、複数デバイス間で自動同期が可能

## 関連リポジトリ

- [sinchoku-manager](https://github.com/yzksy-st/sinchoku-manager) - 定期リマインダーBot
