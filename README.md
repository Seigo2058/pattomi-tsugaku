# パッと見通学

授業のコマによって通学時間が変わる北海道情報大学の学生が、時間割に合わせた通学ルートと時間をすぐ確認できるWebアプリです。

- デモURL: https://pattomi-tsugaku.vercel.app/

<p align="center">
  <img src="docs/screenshots/patto-schedule.jpg" alt="時間割からのルート計算" width="250">
  <img src="docs/screenshots/patto-route.jpg" alt="ルート検索" width="250">
  <img src="docs/screenshots/patto-timetable.jpg" alt="時刻表" width="250">
</p>

## 概要・背景

- ターゲット: 北海道情報大学の学生
- 解決する課題: 大学生は授業が入るコマによって通学時間が違い、変則的な予定も入りやすいため、JRやバスの時間を全て記憶できません。特に本学は本数の限られたバスでの通学が必須です
- 主な機能:
  - 時間割を入力すると、毎日の通学時間を自動で計算
  - 乗り場と行き先を選んでルートを検索し、Myルートに登録
  - 駅や停留所と路線名を選んで時刻表を表示し、Myルートに登録
- 開発体制: デザイナー×2、エンジニア×2（2026年4月〜7月の4ヶ月）
- 私の担当: 企画・技術選定・要件定義・コーディング

## 技術スタック・選定理由

- フロントエンド: Next.js (v16.2) — 開発期間が短いため、Vercelと相性が良く構築が簡単なことから採用。React 19、TypeScript 5.9
- スタイリング: Tailwind CSS (v4.2) — Next.jsのServer Componentsと相性が良いため
- バックエンド / DB: Cloud Firestore（Firebase v12.16）— 時刻表・時限のデータを保存。乗換経路の検索にはTransitAPIを利用
- インフラ: Vercel — 構築が簡単に完了するため

## 構成図

### システム構成

```mermaid
flowchart LR
  API["TransitAPI<br>乗換経路の検索"]
  APP["Next.js / React / TypeScript<br>Tailwind CSS（Vercel）"]
  DB[("Cloud Firestore<br>時刻表・停留所・時限")]
  DB -->|時刻表データ| APP
  APP -->|経路を検索| API
  API -->|経路の候補| APP
```

### データ構造（Cloud Firestore）

```mermaid
erDiagram
  timetables {
    string routeId PK "ドキュメントID"
    string transportType
    string agencyName
    string routeName
    string direction
    string dayType
    array stops "停車順"
    array columns
    array departures "便ごとの時刻"
  }
  schoolPeriods {
    number period PK "時限"
    string startTime
    string endTime
  }
```

## 工夫した点・苦労した点

- 既存の乗換アプリでは時間割に基づく設定が難しい → 時間割からのルート登録を主な機能に実装。ホーム画面で時間割・Myルート・時刻表を一覧表示し、新たに検索する手間をなくした
- TransitAPIが情報大近郊の交通機関すべてには対応していない → 周辺の駅や停留所・時刻表の情報を自力で収集
- TransitAPIと自力で集めた情報の統合 → 矛盾がない形でルートを表示するロジックの設計に苦労した
- 成果: アプリの完成度から、2026年度のゼミ紹介資料に掲載

## ローカル起動手順

```bash
git clone https://github.com/Seigo2058/pattomi-tsugaku.git
cd pattomi-tsugaku
```

前提: Node.js 20.9 以上、npm（`package-lock.json` 管理。pnpm / yarn は不可）

```bash
npm install
npm run dev   # http://localhost:3000
```

時刻表・停留所・時限のデータは Firestore から読み込みます。同梱の `.env.local` があればそのまま動きます。無い場合は `.env.example` をコピーして `NEXT_PUBLIC_FIREBASE_*` を設定してください（未設定でも画面は開きますが、データは空になります）。

Firestore が空の場合は `data/csv` の CSV を投入します（サービスアカウント鍵を配置して `npm run seed`。詳細は [`docs/DEPLOY.md`](docs/DEPLOY.md)）。

| コマンド | 内容 |
| --- | --- |
| `npm run dev` | 開発サーバー |
| `npm run build` / `npm run start` | 本番ビルド / 起動 |
| `npm run lint` | ESLint |
| `npm run seed` | `data/csv` を Firestore へ投入（`-- --dry-run` で確認のみ） |

## 今後の展望

- 対応する駅・停留所・路線を増やす
- 時刻表の改正に合わせてデータを更新しやすい仕組みを作る
