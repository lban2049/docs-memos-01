# 開発ガイド

**前提条件**：[アーキテクチャ概要](/architecture) - Memos の技術アーキテクチャを理解する

本ドキュメントは、Memos の開発環境設定、コントリビューションフロー、コーディング規約の基本ガイドを提供します。

## 環境要件

### バックエンド開発

- **Go**：1.25 以上
- **Git**：バージョン管理用
- **Make**：ビルドコマンド用(オプション)

### フロントエンド開発

- **Node.js**：18 以上
- **pnpm**：推奨のパッケージマネージャー

### データベース(オプション)

- **MySQL**：8.0+(MySQL テスト用)
- **PostgreSQL**：13+(PostgreSQL テスト用)

## クイックスタート

### 1. リポジトリのクローン

```bash
git clone https://github.com/usememos/memos.git
cd memos
```

### 2. バックエンド開発サーバーの起動

```bash
# SQLite を使用(デフォルト)
go run ./cmd/memos --mode dev --port 8081

# MySQL を使用
DRIVER=mysql DSN="user:pass@tcp(localhost:3306)/memos" \
  go run ./cmd/memos --mode dev --port 8081

# PostgreSQL を使用
DRIVER=postgres DSN="postgres://user:pass@localhost:5432/memos" \
  go run ./cmd/memos --mode dev --port 8081
```

バックエンドサービスは `http://localhost:8081` で起動します。

### 3. フロントエンド開発サーバーの起動

```bash
cd web
pnpm install
pnpm dev
```

フロントエンド開発サーバーは `http://localhost:3000` で起動し、API リクエストは自動的にバックエンドにプロキシされます。

### 4. アプリケーションへのアクセス

ブラウザで `http://localhost:3000` を開きます。

## 開発コマンド

### バックエンドコマンド

```bash
# すべてのテストを実行
go test ./...

# 特定のパッケージのテストを実行
go test ./store/...
go test ./server/router/api/v1/...

# コードフォーマット
go fmt ./...
goimports -w .

# コード検査
golangci-lint run

# バイナリファイルのビルド
go build -o memos ./cmd/memos
```

### フロントエンドコマンド

```bash
cd web

# 依存関係のインストール
pnpm install

# 開発サーバーの起動
pnpm dev

# 型チェック
pnpm lint

# lint 問題の自動修正
pnpm lint:fix

# コードフォーマット
pnpm format

# 本番ビルド
pnpm build

# ビルドしてバックエンドにコピー
pnpm release
```

### Protocol Buffers コマンド

`.proto` ファイルを修正した後、コードを再生成する必要があります：

```bash
cd proto
buf generate

# proto ファイルのチェック
buf lint

# 破壊的変更のチェック
buf breaking --against .git#main
```

これにより以下が生成されます：
- Go コード：`proto/gen/api/v1/`
- TypeScript コード：`web/src/types/proto/api/v1/`

## プロジェクト構造

```
memos/
├── cmd/                    # エントリーポイント
│   └── memos/              # メインプログラム
├── server/                 # サーバーコード
│   ├── router/             # ルーティングと API
│   │   ├── api/v1/         # API v1 実装
│   │   ├── frontend/       # フロントエンド静的ファイルサービス
│   │   └── fileserver/     # ファイルサービス
│   ├── auth/               # 認証
│   └── runner/             # バックグラウンドタスク
├── store/                  # データストレージ層
│   ├── db/                 # データベースドライバー
│   │   ├── sqlite/         # SQLite 実装
│   │   ├── mysql/          # MySQL 実装
│   │   └── postgres/       # PostgreSQL 実装
│   └── migration/          # データベースマイグレーション
├── proto/                  # Protocol Buffers 定義
│   └── api/v1/             # API v1 定義
├── plugin/                 # プラグインシステム
│   ├── scheduler/          # タスクスケジューリング
│   ├── email/              # メール
│   ├── webhook/            # Webhook
│   └── storage/s3/         # S3 ストレージ
├── internal/               # 内部パッケージ
└── web/                    # フロントエンドコード
    ├── src/
    │   ├── components/     # React コンポーネント
    │   ├── contexts/       # React Context
    │   ├── hooks/          # React Hooks
    │   ├── pages/          # ページコンポーネント
    │   └── lib/            # ユーティリティライブラリ
    ├── public/             # 静的アセット
    └── package.json        # フロントエンド依存関係
```

## 開発フロー

### 新しい API エンドポイントの追加

1. **Protocol Buffer の定義**

`proto/api/v1/*_service.proto` を編集：

```protobuf
service MemoService {
  rpc GetMemoStats(GetMemoStatsRequest) returns (GetMemoStatsResponse) {
    option (google.api.http) = {get: "/api/v1/{name=memos/*}:getStats"};
  }
}

message GetMemoStatsRequest {
  string name = 1;
}

message GetMemoStatsResponse {
  int32 view_count = 1;
  int32 comment_count = 2;
}
```

2. **コード生成**

```bash
cd proto && buf generate
```

3. **サービスの実装**

`server/router/api/v1/memo_service.go` で実装：

```go
func (s *MemoService) GetMemoStats(ctx context.Context, req *apiv1.GetMemoStatsRequest) (*apiv1.GetMemoStatsResponse, error) {
    // 実装ロジック
    return &apiv1.GetMemoStatsResponse{
        ViewCount: 100,
        CommentCount: 5,
    }, nil
}
```

4. **公開エンドポイントの場合、ホワイトリストに追加**

`server/router/api/v1/acl_config.go` を編集：

```go
var methodsAllowedWithoutAuth = []string{
    // ...
    "/memos.api.v1.MemoService/GetMemoStats",
}
```

5. **フロントエンドでの呼び出し**

`web/src/hooks/useMemoQueries.ts` を作成または更新：

```typescript
export const useMemoStats = (memoName: string) => {
  return useQuery({
    queryKey: memoKeys.stats(memoName),
    queryFn: () => memoService.getMemoStats({ name: memoName }),
  });
};
```

### データベーススキーマの変更

1. **マイグレーションファイルの作成**

各データベース用のマイグレーションファイルを作成：

```
store/migration/sqlite/0.29/1__add_stats_column.sql
store/migration/mysql/0.29/1__add_stats_column.sql
store/migration/postgres/0.29/1__add_stats_column.sql
```

サンプル内容：

```sql
-- SQLite
ALTER TABLE memo ADD COLUMN view_count INTEGER DEFAULT 0;
```

2. **LATEST.sql の更新**

各データベースの `LATEST.sql` ファイルも更新：

```
store/migration/sqlite/LATEST.sql
store/migration/mysql/LATEST.sql
store/migration/postgres/LATEST.sql
```

3. **Store インターフェースの更新(必要な場合)**

新しいクエリメソッドが必要な場合は、`store/driver.go` を更新します。

4. **マイグレーションのテスト**

```bash
go test ./store/test/...
```

### フロントエンドページの追加

1. **ページコンポーネントの作成**

`web/src/pages/` に新しいコンポーネントを作成：

```typescript
// NewPage.tsx
import { useQuery } from '@tanstack/react-query';

export const NewPage = () => {
  const { data, isLoading } = useQuery(...);
  
  return (
    <div>
      {/* ページコンテンツ */}
    </div>
  );
};
```

2. **ルートの追加**

`web/src/App.tsx` にルートを追加します。

3. **React Query を使用したデータ取得**

```typescript
import { useMemos } from '@/hooks/useMemoQueries';

const { data, isLoading } = useMemos({ filter: '...' });
```

## コーディング規約

### Go コード規約

1. **Go 標準に従う**
   - `go fmt` でコードをフォーマット
   - `goimports` でインポートを管理

2. **命名規約**
   - パッケージ名：小文字の単語、例：`store`、`server`
   - エクスポート関数：大文字で始まる、例：`CreateMemo`
   - プライベート関数：小文字で始まる、例：`validateMemo`

3. **エラー処理**
   - `github.com/pkg/errors` を使用してエラーをラップ
   - gRPC ステータスエラーを返す：`status.Errorf(codes.NotFound, "...")`

4. **コメント**
   - エクスポート関数にはコメントが必要(golangci-lint で強制)
   - `//` 単行コメントを使用

### TypeScript コード規約

1. **Biome を使用**
   - `pnpm lint` でコードをチェック
   - `pnpm lint:fix` で自動修正

2. **命名規約**
   - コンポーネント：PascalCase、例：`MemoCard`
   - 関数/変数：camelCase、例：`getMemoList`
   - 型/インターフェース：PascalCase、例：`MemoData`

3. **コンポーネント規約**
   - 関数コンポーネントと Hooks を使用
   - Props 型定義：`interface Props { ... }`

4. **状態管理**
   - サーバー状態：React Query を使用
   - クライアント状態：React Context を使用
   - useState でサーバーデータを管理しない

### Git コミット規約

セマンティックコミットメッセージを使用：

```bash
# フォーマット
<type>(<scope>): <subject>

# 例
feat(api): add memo stats endpoint
fix(store): correct memo filter logic
docs(readme): update installation guide
refactor(auth): simplify token validation
test(memo): add memo creation tests
```

**タイプ(type)：**
- `feat`：新機能
- `fix`：バグ修正
- `docs`：ドキュメント
- `refactor`：リファクタリング
- `test`：テスト
- `chore`：ビルド/ツール

## テスト

### バックエンドテスト

**テストの実行：**
```bash
# すべてのテスト
go test ./...

# 特定のパッケージ
go test ./store/...

# カバレッジ付き
go test -cover ./...

# 詳細な出力
go test -v ./store/...
```

**異なるデータベースのテスト：**
```bash
# SQLite(デフォルト)
go test ./store/...

# MySQL
DRIVER=mysql DSN="user:pass@tcp(localhost:3306)/memos_test" go test ./store/...

# PostgreSQL
DRIVER=postgres DSN="postgres://user:pass@localhost:5432/memos_test" go test ./store/...
```

**テストの作成：**
```go
func TestMemoCreation(t *testing.T) {
    ctx := context.Background()
    store := test.NewTestingStore(ctx, t)
    
    user := createTestUser(ctx, store, t)
    
    memo, err := store.CreateMemo(ctx, &store.Memo{
        CreatorID: user.ID,
        Content:   "Test memo",
    })
    
    require.NoError(t, err)
    assert.NotNil(t, memo)
    assert.Equal(t, "Test memo", memo.Content)
}
```

### フロントエンドテスト

フロントエンドは主に TypeScript 型チェックに依存します：

```bash
cd web
pnpm lint
```

## コントリビューションフロー

### 1. リポジトリのフォーク

GitHub で `usememos/memos` リポジトリをフォークします。

### 2. ブランチの作成

```bash
git checkout -b feature/my-new-feature
```

### 3. 開発とテスト

- コードを書く
- テストを追加
- テストが通ることを確認
- コーディング規約に従う

### 4. 変更のコミット

```bash
git add .
git commit -m "feat: add my new feature"
git push origin feature/my-new-feature
```

### 5. Pull Request の作成

GitHub で PR を作成し、変更内容を説明します。

### 6. コードレビュー

メンテナーがコードをレビューし、修正提案を行う場合があります。

### 7. マージ

レビューが承認されると、コードがメインブランチにマージされます。

## よくある質問

### Q: バックエンドコードをデバッグするには？

A: VS Code の Go デバッグ機能を使用するか、コード内に `fmt.Println` でデバッグ出力を追加します。

### Q: フロントエンドで API 呼び出しをデバッグするには？

A: ブラウザ開発者ツールの Network タブを使用するか、React Query DevTools を使用します(開発モードで自動的に有効)。

### Q: データベースをリセットするには？

A: データファイルを削除して再起動：
```bash
rm -rf ~/.memos
go run ./cmd/memos --mode dev
```

### Q: Proto ファイルを変更してもフロントエンドの型が更新されない？

A: `cd proto && buf generate` を実行したことを確認し、その後フロントエンド開発サーバーを再起動します。

## コミュニティ

- **GitHub Issues**：バグレポートと機能リクエスト
- **GitHub Discussions**：ディスカッションと質問
- **Discord**：リアルタイムコミュニケーション
- **Twitter/X**：[@usememos](https://x.com/usememos)

## ライセンス

Memos は MIT ライセンスを採用しており、自由に使用・コントリビューションできます。

---

**関連トピック**：
- [アーキテクチャ概要](/architecture) - システムアーキテクチャを理解する
- [API リファレンス](/api) - API の設計と使用