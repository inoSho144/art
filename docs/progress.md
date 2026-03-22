# 展覧会ログアプリ - 進捗管理

## プロジェクト概要

美術館・展覧会の体験を記録・管理するバックエンドAPIサービス。
仕様詳細は [../init.md](../init.md) を参照。

## 現在のフェーズ

**Month 1 Week 1-2：基盤設計**（進行中）

---

## 完了済み作業

### 設計フェーズ

| 日付 | 作業内容 | 成果物 |
|------|---------|--------|
| 2026-03-22 | SUDOモデリング作成（S/U/D/O 4図） | [../sudo-model.drawio](../sudo-model.drawio) |
| 2026-03-22 | Prisma スキーマ設計確定（全エンティティ・インデックス・制約） | [prisma-schema.md](./prisma-schema.md) |
| 2026-03-22 | NestJS プロジェクト初期セットアップ（Prisma 7 + dotenv）| `package.json`, `prisma/schema.prisma`, `prisma.config.ts` |

---

## 設計決定事項（Decision Log）

| # | 決定内容 | 理由 |
|---|---------|------|
| 1 | 展覧会・アーティスト・会場の登録を一般ユーザーにも開放 | コミュニティ的な使い方で面白みが増す |
| 2 | 管理者（ADMIN）はモデレーション・BAN・統計集計に特化 | 一般ユーザーとの差別化を明確に |
| 3 | Exhibition/Artist/Venue に `createdBy` フィールドを追加 | 登録者のみ編集・削除可の権限チェックのため |
| 4 | 集約境界を明示（DDDアプローチ） | ポートフォリオとして設計の意図を見せるため |
| 5 | RefreshToken を別テーブルに分離 | 複数デバイス対応・ポートフォリオとして設計の深さを見せるため |
| 6 | Log のユニーク制約なし（複数回訪問OK） | visitedAt で区別。同展覧会を複数回訪問するユースケースを許容 |
| 7 | ID 型は cuid() | 短くてURL-safe。Prisma のデフォルト的な選択 |
| 8 | rating バリデーション：アプリ層 + DB CHECK 制約の二重防御 | migrate 後のSQLに手動追記（`CHECK (rating >= 1 AND rating <= 5)`） |

---

## エンティティ一覧（確定）

| エンティティ | 日本語名 | 集約 | 備考 |
|-------------|---------|------|------|
| User | ユーザー | User集約 | role: USER \| ADMIN |
| Exhibition | 展覧会 | Exhibition集約 | createdBy あり |
| Venue | 会場 | Venue集約 | Google Maps API で補完 |
| Artist | アーティスト | Artist集約 | Wikipedia API で補完 |
| Log | 訪問ログ | Log集約 | rating(1-5), memo |
| Tag | タグ | Tag集約 | slug あり |
| ExhibitionArtist | 展覧会-作家 中間 | Exhibition集約内 | 多対多 junction |
| ExhibitionTag | 展覧会-タグ 中間 | Exhibition集約内 | 多対多 junction |

---

## 次のアクション

- [x] NestJS プロジェクト初期セットアップ（`nest new`）
- [x] Prisma 導入・PostgreSQL 接続設定（prisma.config.ts + .env）
- [x] Prisma スキーマ作成（確定版を `prisma/schema.prisma` に配置）
- [ ] `prisma migrate dev` 実行 + rating の CHECK 制約を手動追記
- [ ] Railway 初期デプロイ設定

---

## スケジュール

| 期間 | 目標 |
|------|------|
| Month 1 Week 1-2 | DB設計・Prismaスキーマ確定、NestJS初期設定 |
| Month 1 Week 3-4 | JWT認証実装、基本CRUD API、Railway デプロイ |
| Month 2 Week 5-6 | 展覧会・アーティスト・会場 API |
| Month 2 Week 7-8 | RabbitMQ + Wikipedia API 非同期ワーカー |
| Month 3 Week 9-10 | Google Maps API 連携・会場情報補完 |
| Month 3 Week 11-12 | 集計・統計エンドポイント |
| Month 4 Week 13-14 | パフォーマンスチューニング・インデックス最適化 |
| Month 4 Week 15-16 | ドキュメント整備・ポートフォリオ仕上げ |
