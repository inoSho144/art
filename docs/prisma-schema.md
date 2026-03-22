# Prisma スキーマ 確定版

> 2026-03-22 確定

## 設計決定サマリー

| 項目 | 決定 |
|------|------|
| ID 型 | `cuid()` |
| RefreshToken | 別テーブル（複数デバイス対応） |
| Log ユニーク制約 | なし（同展覧会を複数回ログ可） |
| rating バリデーション | アプリ層（DTO） + DB CHECK 制約（マイグレーション手動追記） |

## schema.prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum Role {
  USER
  ADMIN
}

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  passwordHash String
  displayName  String
  role         Role     @default(USER)
  isBanned     Boolean  @default(false)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  refreshTokens RefreshToken[]
  logs          Log[]
  exhibitions   Exhibition[]   @relation("ExhibitionCreator")
  venues        Venue[]        @relation("VenueCreator")
  artists       Artist[]       @relation("ArtistCreator")
}

model RefreshToken {
  id        String   @id @default(cuid())
  tokenHash String   @unique
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  expiresAt DateTime
  createdAt DateTime @default(now())

  @@index([userId])
}

model Venue {
  id      String  @id @default(cuid())
  name    String
  address String?
  city    String?
  country String?

  // Google Maps API 補完フィールド
  googlePlaceId String?
  lat           Float?
  lng           Float?
  googleMapsUrl String?
  enrichedAt    DateTime?

  createdById String
  createdBy   User   @relation("VenueCreator", fields: [createdById], references: [id])

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  exhibitions Exhibition[]
}

model Artist {
  id          String  @id @default(cuid())
  name        String
  bio         String?
  birthYear   Int?
  deathYear   Int?
  nationality String?

  // Wikipedia / Wikimedia Commons 補完フィールド
  wikipediaUrl String?
  imageUrl     String?
  enrichedAt   DateTime?

  createdById String
  createdBy   User   @relation("ArtistCreator", fields: [createdById], references: [id])

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  exhibitions ExhibitionArtist[]
}

model Exhibition {
  id          String    @id @default(cuid())
  title       String
  description String?
  startDate   DateTime?
  endDate     DateTime?

  venueId String
  venue   Venue  @relation(fields: [venueId], references: [id])

  createdById String
  createdBy   User   @relation("ExhibitionCreator", fields: [createdById], references: [id])

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  artists ExhibitionArtist[]
  tags    ExhibitionTag[]
  logs    Log[]

  @@index([venueId])
  @@index([createdById])
}

model Tag {
  id        String   @id @default(cuid())
  name      String   @unique
  slug      String   @unique
  createdAt DateTime @default(now())

  exhibitions ExhibitionTag[]
}

model Log {
  id        String   @id @default(cuid())
  rating    Int      // 1〜5。CHECK制約はマイグレーションSQLに手動追記
  memo      String?
  visitedAt DateTime

  userId String
  user   User   @relation(fields: [userId], references: [id])

  exhibitionId String
  exhibition   Exhibition @relation(fields: [exhibitionId], references: [id])

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
  @@index([exhibitionId])
  @@index([userId, visitedAt])
}

model ExhibitionArtist {
  exhibitionId String
  artistId     String
  exhibition   Exhibition @relation(fields: [exhibitionId], references: [id], onDelete: Cascade)
  artist       Artist     @relation(fields: [artistId], references: [id], onDelete: Cascade)

  @@id([exhibitionId, artistId])
}

model ExhibitionTag {
  exhibitionId String
  tagId        String
  exhibition   Exhibition @relation(fields: [exhibitionId], references: [id], onDelete: Cascade)
  tag          Tag        @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([exhibitionId, tagId])
}
```

## マイグレーション後の手動追記

`prisma migrate dev` で生成された SQL ファイルに以下を追加：

```sql
ALTER TABLE "Log"
  ADD CONSTRAINT "Log_rating_check" CHECK (rating >= 1 AND rating <= 5);
```
