# パッと見通学

時間割に合わせて、毎日の通学ルートと時間を表示するWebアプリです。大学の授業で制作しました。

**公開URL:** https://pattomi-tsugaku.vercel.app/

<p align="center"><img src="https://raw.githubusercontent.com/Seigo2058/portfolio/main/src/assets/works/thumbs/patto-card.webp" alt="パッと見通学の時間割画面・ホーム画面・時刻表画面" width="640"></p>

## 概要

| 項目 | 内容 |
| --- | --- |
| 制作期間 | 4ヶ月（2026年4月〜7月） |
| 開発人数 | デザイナー×2、エンジニア×2 |
| 私の担当 | 企画・技術選定・要件定義・コーディング |

## 制作背景・課題

大学生は授業が入るコマによって通学時間が違い、変則的な予定も入りやすいため、毎日の通学で使うJRやバスの時間を全て記憶できません。特に北海道情報大学は、本数の限られたバスでの通学が必須なため、授業に合わせて通学時間を確認する必要があります。

## 主な機能

- **時間割からのルート計算:** 時間割を入力すると、自動で毎日の通学時間が計算されます
- **ルートの検索・登録:** 乗り場と行き先の駅や停留所を選択してルートを検索・Myルート登録できます
- **時刻表の表示・登録:** 駅や停留所と路線名を選択して、時刻表を表示・Myルート登録できます

## 技術選定の理由

Webアプリの開発が前提だったため、いくつかのフレームワークを候補に挙げました。開発期間が短いことから、構築が簡単に完了するVercelと、相性の良いNext.jsを採用しました。また、Tailwind CSSは、Next.jsのメリットであるServer Componentsと相性が良いため採用しました。

```mermaid
flowchart LR
  API["TransitAPI<br>乗換経路の検索"]
  APP["Next.js / React / TypeScript<br>Tailwind CSS（Vercel）"]
  DB[("Cloud Firestore<br>時刻表・停留所・時限")]
  DB -->|時刻表データ| APP
  APP -->|経路を検索| API
  API -->|経路の候補| APP
```

## 工夫した点・こだわり

既存の乗換アプリでは設定することが難しい、時間割に基づいたルート登録を主な機能として実装しました。ホーム画面では、登録した時間割やMyルート・時刻表を一覧で確認できるようにし、新たに検索する必要をなくしました。

## 課題と解決方法

**外部API制約への対処**
全国の交通機関の情報を無料で取得できるTransitAPIを採用しましたが、情報大近郊の交通機関すべてには対応していませんでした。そこで、北海道情報大学周辺の駅や停留所・時刻表の情報を自力で集めました。

**データの統合とルートの表示**
TransitAPIと自力で集めた交通情報を統合し、矛盾がない形でルートを表示させるためのロジック設計に苦労しました。

## 成果・振り返り

アプリの完成度から、2026年度のゼミ紹介資料に掲載されました。

短期間の開発だったため、AIに頼りきりな開発になってしまいました。一方で、初めてのアプリ開発ながら、開発方法を学びながらNext.jsからデータベースを使っての一連のアプリ開発を学ぶことができました。

## セットアップ

前提: Node.js 20.9 以上、npm（`package-lock.json` 管理。pnpm / yarn は不可）

```bash
npm install
npm run dev   # http://localhost:3000
```

時刻表・停留所・時限のデータは Firestore から読み込みます。同梱の `.env.local` があればそのまま動きます。無い場合は `.env.example` をコピーして `NEXT_PUBLIC_FIREBASE_*` を設定してください（未設定でも画面は開きますが、データは空になります）。

Firestore が空の場合は `data/csv` の CSV を投入します（サービスアカウント鍵を配置して `npm run seed`。詳細は [`docs/DEPLOY.md`](docs/DEPLOY.md)）。

## コマンド

| コマンド | 内容 |
| --- | --- |
| `npm run dev` | 開発サーバー |
| `npm run build` / `npm run start` | 本番ビルド / 起動 |
| `npm run lint` | ESLint |
| `npm run seed` | `data/csv` を Firestore へ投入（`-- --dry-run` で確認のみ） |

## 構成

| パス | 内容 |
| --- | --- |
| `src/app` | 画面（ホーム / 時間割 / ルート / 時刻表） |
| `src/components` | 画面をまたぐ共通コンポーネント |
| `src/lib` | Firestore アクセス、経路探索、時刻表・時間割のロジック |
| `data/csv` | Firestore への投入元データ（実行時には読みません） |
| `scripts/seed-firestore.mjs` | 投入スクリプト |
| `docs/DEPLOY.md` | Vercel / Firebase へのデプロイ手順 |

スマートフォン向けの画面設計です（幅 600px を超える環境では中央寄せ表示）。
