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

## 技術的な工夫点

### 1. Resultモナドによる型安全なエラーハンドリング

ドメイン層では例外をスローせず、`Result<T>`型で成功/失敗を表現しています。これにより、呼び出し側でエラーハンドリングの漏れをコンパイル時に検出できます。

```typescript
// 例外ではなくResult型で失敗を表現
const result = DiaryContent.create(rawInput);
if (result.isFailure()) {
    // コンパイラがエラーパスの処理を強制
    return { status: 'skipped', reason: result.getError() };
}
```

### 2. イミュータブルなドメインオブジェクト

Entity（`DiaryEntry`）とValue Object（`DiaryContent`, `Result`）は生成後に`Object.freeze()`で凍結し、不変性を保証しています。外部からの意図しない状態変更を防ぎ、バグの原因を排除します。

### 3. ファクトリメソッドによるバリデーション内包

`DiaryContent.create()`や`DiaryEntry.create()`のように、コンストラクタをprivateにしファクトリメソッド経由でのみ生成可能にしています。不正な状態のオブジェクトが存在できない設計です。

### 4. Repositoryパターンによるストレージの抽象化

`DiaryRepository`インターフェースにより、保存先の実装を分離しています。現在はObsidian Vault（ファイルシステム）ですが、インターフェースを実装するだけでデータベースやクラウドストレージなど別の保存先に差し替え可能です。

### 5. 依存性注入（DI）

`DiaryHandler`はコンストラクタでrepositoryを受け取るため、テスト時にモックへの差し替えが容易です。アプリケーション層とインフラストラクチャ層の結合度を低く保っています。

### 6. セキュリティ対策

- **パストラバーサル防止**: ファイル名のサニタイズと、Vault外への書き込み禁止チェックを実装
- **ファイル名の正規表現バリデーション**: `YYYY-MM-DD.md`形式のみ許可
- **環境変数の検証**: 起動時に必須設定が未設定の場合は即座にエラー終了

### 7. テスト容易性

クリーンアーキテクチャにより、ドメインロジックは外部依存なしで単体テスト可能です。Value Objectのバリデーション、Entityの出力フォーマット、セキュリティチェックをそれぞれ独立してテストしています。

## セットアップ

### 前提条件

- Node.js v20以上
- Discord Bot Token（[Discord Developer Portal](https://discord.com/developers/applications)で取得）

### インストール

```bash
git clone https://github.com/Ide-Motohiro/diary-bot.git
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
