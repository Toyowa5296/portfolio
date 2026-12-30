# portfolio

豊和NKシステムのオリジナルWebサービス掲載情報を管理する公開リポジトリです。

## 更新方法

`services.json` の `services` 配列を編集してください。`version: 1` は維持します。

必須: `id`（英数字小文字とハイフンの一意な識別子）、`name`、`subtitle`、`description`。

任意: `overview`（文字列配列）、`serviceUrl`、`githubUrl`、`notes`、`features`、`users`、`stack`（いずれも文字列配列）、`purpose`、`ai`。旧ページを使う場合だけ `legacyPath`（同じフォルダのHTMLファイル名）を指定します。新規サービスには通常 `legacyPath` を指定しません。

GitHub Pagesの公開後、ロリポップの一覧・共通詳細ページがこのJSONを取得して表示します。公開情報のみ登録し、パスワード、APIキー、個人情報、顧客の非公開情報は含めないでください。

JSONデータの反映には配信キャッシュにより時間がかかることがあります。取得に失敗した場合は、初期4サービスのバックアップデータを表示します。
