# 自分のリポジトリにForkする

## リポジトリとは？

Repositoryは直訳すると貯蔵庫や倉庫の意味です。  
ITの分野では、ソースコードやドキュメントなどのファイルを保存・管理する場所を指します。  
GitHubでは、リポジトリを使ってプロジェクトのコードや関連ファイルを管理します。

## Forkとは？

Fork（フォーク）とは、他人のリポジトリを自分のGitHubアカウントにコピーすることを言います。

## Forkの手順

1. GitHubにログインした状態で、`shu-kawa/blackjack_console_python`リポジトリのページにアクセスします。

2. 画面右上の「Fork」ボタンをクリックします。

![fork手順1](image\ForkToMyRepository1.png)

3. Ownerは前の手順で登録したアカウント名が表示されていればOK。

4. `Copy the main branch only`は画像ではチェックが外れていますが、チェック付きで構いません。

5. 「Create fork」をクリックして完了です。

![fork手順2](image\ForkToMyRepository2.png)

## Forkしたリポジトリの確認

Fork完了後、 __自分のGitHubアカウント配下に__  
`[自分のGitHubID]/blackjack_console_python`リポジトリが作成されます。  
リポジトリ名の下には`forked from shu-kawa/blackjack_console_python`と表示されます。

![fork手順3](image\ForkToMyRepository3.png)

これで作成したリポジトリは自分の物になりました！！  
つまりfork元に何の影響も迷惑もかけずに、好き勝手ソースを弄ることができるようになったということです。

この後の作業の流れとしては、  
1. 自分の物になったリポジトリを修正して、  
2. fork元に対して「イカす機能を追加したから取り込んでよ！」と提案します。

## ポイント

- Forkしたリポジトリは元のリポジトリとは独立して管理できます。
- 元のリポジトリの更新内容を取り込みたい場合は、別途プルリクエストなどの操作が必要です。

次はVSCodeで持ってきたソースを表示したり修正したりする方法についてです。  
[次のページ](6_FixWithVSCode.md)に進んでください。
