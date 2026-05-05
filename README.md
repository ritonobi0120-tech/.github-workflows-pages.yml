# 山田部品 SEO Notion承認ワーカー

このリポジトリは、山田部品SEO記事を Notion で承認し、承認済みの記事だけを microCMS へ下書き投入するための自動化専用リポジトリです。

## 重要

- 公開はしません。microCMSへ投入する場合も `draft` を使います。
- Notionで `Status = OK` になった記事だけを対象にします。
- `Publish at` が到来していない記事は対象外です。
- 初期状態では `AUTO_PUBLISH_ENABLED=false` を推奨します。

## Notion承認DB

- Database URL: https://www.notion.so/8a352fa9019b48d18567bd81c942122f
- Data source ID: `df8dc7fc-94a6-4538-a8c4-2db3433d4643`
- Status: `レビュー中`, `OK`, `公開済み`, `停止`

## GitHub Secrets

以下を repository secrets に設定してください。値はチャットやMarkdownに貼らないでください。

- `NOTION_TOKEN`
- `MICROCMS_SERVICE_DOMAIN`
- `MICROCMS_ENDPOINT`
- `MICROCMS_API_KEY`

## GitHub Variables

以下を repository variables に設定してください。

- `NOTION_DATABASE_ID=df8dc7fc-94a6-4538-a8c4-2db3433d4643`
- `SITE_BASE_URL=https://yamada-buhin.netlify.app`
- `AUTO_PUBLISH_ENABLED=false`
- `MICROCMS_CONTENT_STATUS=draft`
- `MAX_PUBLISH_PER_RUN=1`
- `MIN_BODY_CHARS=1800`

## 運用

1. Notionで記事本文を確認する。
2. 問題なければ `Status` を `OK` にする。
3. `Publish at` が到来すると、GitHub Actionsが対象記事を検出する。
4. `AUTO_PUBLISH_ENABLED=true` のときだけ、microCMSへ下書き投入する。

まずは `AUTO_PUBLISH_ENABLED=false` のまま手動実行して、対象記事の検出だけ確認してください。
