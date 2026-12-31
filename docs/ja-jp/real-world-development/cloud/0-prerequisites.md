---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な準備を整えます。Tailspin Toys リポジトリの自分用コピーを作成し、指示ファイルを編集して cloud agent の作業を確認できる [codespace][codespaces] を準備します。

## ラボ用リポジトリを設定する

新しいリポジトリを作成するには、[テンプレート][tailspin-template]からコピーを作成します。新しいリポジトリには演習に必要なファイルがすべて含まれます。

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template**、続いて **Create a new repository** を選択して、自分用のリポジトリを作成します。
3. GitHub または Microsoft が主催するイベントの一環として参加している場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilot を利用できる organization にリポジトリを作成します。
4. 後で参照するため、作成したリポジトリ パス（`organization-or-user-name/repository-name`）を記録します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログが自動的に作成されます。ワークショップ全体を通してこの backlog を使用します。

## Codespace を作成する

新しく作成したリポジトリへ移動し、緑色の **Code** ボタンを選択します。**Codespaces** タブを開き、**Create codespace on main** を選択します。

[GitHub Codespaces][codespaces] は、ブラウザーからコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。

> [!CAUTION]
> 後続の演習で Codespace を再度使用します。いまはブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できます。どちらの環境でも必要な前提条件が導入されます。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、表示されたら **Reopen in Container** を選択します。

## まとめ

ラボ用リポジトリのコピーを作成し、Copilot cloud agent と作業するための Codespace を準備できました。次は [演習 1: カスタム指示][next-lesson] で、cloud agent が従う指示を追加します。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces クイックスタート][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
