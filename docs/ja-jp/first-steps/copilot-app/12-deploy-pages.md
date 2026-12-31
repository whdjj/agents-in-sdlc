---
title: "レッスン 12 - GitHub Pages を使ってサイトを公開する"
description: "GitHub Copilot app を使って Pages ワークフローを設定し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、誰でも利用できる Web サイトにします。Copilot はワークフローを準備し、公開を案内できますが、変更をレビューし、サイトが公開されていることを確認するのはあなたの責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages の公開設定を依頼します。
- ワークフローとプルリクエストをマージ前にレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開方法が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイムを追加せずに公開 URL で利用できるようになります。

## Copilot にデプロイ準備を依頼する

> [!WARNING]
> プルリクエストの作成では、コードをコミットしてプッシュする場合があります。このプロンプトを送る前に、承認設定と公開先リポジトリを確認してください。**Approve all** を使用する場合は、個別の確認プロンプトが表示されない可能性があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送ります。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. リポジトリに README がない場合にのみ追加されていることを確認します。
2. ワークフローのビルド、デプロイ手順、トリガー、権限など、プルリクエストの変更を確認します。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分を確認します。マージを承認する前に、必要なプルリクエスト チェックが通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストをマージし、リポジトリの Pages 設定を変更してサイトを公開することをエージェントに承認します。レビューを完了し、リポジトリとプルリクエストを確認した後にだけ送ってください。承認設定では、追加の確認プロンプトなしでこれらの操作が許可される場合があります。

レビューしたプルリクエストの番号で `<PR_NUMBER>` を置き換え、この別のプロンプトを送ります。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz プルリクエスト、Build website、Upload artifact、Deploy to Pages の各ステップを含む成功した GitHub Actions Deploy website 実行、公開された Space Quiz を示す 3 様式の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化またはプルリクエストをマージできない場合は、指示された手順に従ってください。デプロイが完了し、公開サイトが読み込まれるまで完了と扱わないでください。

## まとめと次のステップ

Space Quiz を公開サイトとして利用できるようになり、エージェントの報告だけに頼らずデプロイを確認できました。[レッスン 13: レビューと次のステップ][next-lesson] に進みます。

[next-lesson]: ../13-review/
