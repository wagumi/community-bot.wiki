和組 Bot プロジェクトでコードを更新するための手順を説明します。


## サマリ

本リポジトリでは Fork と Pull Request (PR) を利用してコード更新する方法で運用されています。
このドキュメントでは GitHub の UI を使った方法を説明していきます。

## 手順

1. リポジトリのフォークして自分の作業用リポジトリを作る
2. 自分のリポジトリで開発ブランチを作る
3. コードを変更する
4. 自分のリポジトリから和組のリポジトリへ PR を送る
5. PR がマージされたら自分のリポジトリを更新する

## 手順の説明

### リポジトリのフォークして自分用の作業用リポジトリを作る

[wagumi/community-bot](https://github.com/wagumi/community-bot) にアクセスし、 `Fork` ボタンをクリックします。

<img width="420" alt="fork-1" src="https://user-images.githubusercontent.com/6182830/155624347-d757829a-ea02-43f8-b820-05e9cb641200.png">

Fork してリポジトリを作成するアカウントのリストが表示されますので、ご自身のアカウントをクリックします。

<img width="420" alt="fork-2" src="https://user-images.githubusercontent.com/6182830/155624460-42a8f8a7-9c16-40d0-8de3-b368952f8beb.png">

Fork が成功すると自分用のリポジトリに自動的に移動します。

<img width="420" alt="fork-3" src="https://user-images.githubusercontent.com/6182830/155624684-05d0e301-7b63-4b2a-a9bd-8cdac4708899.png">

### 自分用のリポジトリで開発ブランチを作る

自分用のリポジトリができたら、開発ブランチを作成します。

リポジトリトップページのブランチ選択プルダウンをクリックします。
<img width="420" alt="branch-1" src="https://user-images.githubusercontent.com/6182830/155624817-76ab7e72-bb6e-4031-b518-bf989e1c9db7.png">

ブランチ名を入力したら、 `Create branch:...` の部分をクリックしてブランチを作成します。
<img width="420" alt="branch-2" src="https://user-images.githubusercontent.com/6182830/155625104-cf537c2a-3921-46d0-adad-ddea189ac386.png">

ブランチが作成されました。
※URL やブランチ選択プルダウンの表示が変更されています。
<img width="1354" alt="branch-3" src="https://user-images.githubusercontent.com/6182830/155625130-3d5c211e-6e43-4487-97e6-2e973b4b1ab5.png">

### コードを変更する

開発ブランチでコードを変更します。
今回の例では、トップページにある README.md を変更してみます。

<img width="420" alt="edit-1" src="https://user-images.githubusercontent.com/6182830/155625543-6160f9d7-e328-4550-924e-33e96f211f56.png">

Edit ボタンをクリックして編集モードに移動します。

<img width="420" alt="edit-2" src="https://user-images.githubusercontent.com/6182830/155625606-41c845e0-5e19-473e-9186-bb130695d849.png">

編集が完了したらコミットメッセージを入力してコミットします。
この時、先ほど作成した開発ブランチが選択されていることをご確認ください。

<img width="420" alt="edit-3" src="https://user-images.githubusercontent.com/6182830/155625759-7023c0af-47d2-4fb1-af76-7027a69dad22.png">

### 自分のリポジトリから和組のリポジトリへ PR を送る

コミットが成功したら、自分用リポジトリのトップページ移動します。
`Compare & Pull request` をクリックして PR 作成ページに移動します。

<img width="420" alt="pr-1" src="https://user-images.githubusercontent.com/6182830/155625905-41ab5a29-d54a-47f9-b9dd-e91518715f90.png">

PR ページで、タイトル、変更内容を日本語もしくは、英語で入力してください。
その後、Asignees の `Assign yourself` をクリックして担当者を自分にセットします。

<img width="420" alt="pr-2" src="https://user-images.githubusercontent.com/6182830/155626277-dc65ee98-e834-4368-846b-71b167b69683.png">

最後に、PR を送る先のリポジトリとブランチを選択します。

<img width="420" alt="pr-3-1" src="https://user-images.githubusercontent.com/6182830/155627019-5809d208-9023-4d3d-98c1-9b0dece07a3c.png">
<img width="292" alt="pr-3-2" src="https://user-images.githubusercontent.com/6182830/155627041-044f03cf-55b9-454a-96bf-96bc7f411ffe.png">
<img width="314" alt="pr-3-3" src="https://user-images.githubusercontent.com/6182830/155627068-e8dfc7ac-2c77-4c1f-a48b-9114920b9447.png">
<img width="420" alt="pr-3-4" src="https://user-images.githubusercontent.com/6182830/155627162-41d2d371-0b4d-4248-9609-92aab948a8dc.png">

最後に、 `Create Pull Request` ボタンをクリックすると、和組 Bot リポジトリに向けた PR が作成されます。

<img width="420" alt="pr-4" src="https://user-images.githubusercontent.com/6182830/155627276-dc126b72-23e9-46e7-bdef-5cd8caab0868.png">

### PR がマージされたら自分のリポジトリを更新する

TODO