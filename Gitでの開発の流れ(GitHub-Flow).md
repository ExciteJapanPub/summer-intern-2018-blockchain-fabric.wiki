# GitHub Flowとは
Git Flowと並ぶ有名ブランチモデルで、その名の通りGitHubで採用されています

## ルール
masterブランチを常にリリース可能な状態にしておくこと

そのために

* masterブランチでは作業しない
* masterにmergeする前にレビュー・テストを必ず行う

というのが最低限のルールです  
(なので細かいルールはチーム毎に異なります)

## 手順
* 変更が必要になったらブランチを切る(ブランチ名は説明的に)
* 作成したブランチ上で作業する(定期的にpush)
* Pull Requestする(リリース可能な状態でなく途中で見てもらいたい場合は[WIP]などをつける)
* レビューされたらmerge
* mergeしたらすぐにリリース

## 詳しく

### git cloneしてコードを取得

```sh
% git clone リポジトリを移動させたらURL転記
```

### ブランチを切る

```sh
# ブランチ作成
% git branch add/user-profile-page

# 作成されたブランチを確認
% git branch -v
* master            fcaf001 improve readme.
  add/user-profile-page fcaf001 improve readme.

# ブランチの切り替え
% git checkout add/user-profile-page
Switched to branch 'add/user-profile-page'
```

ブランチ作成-ブランチ切り替えはひとつのコマンドでもできます。

```sh
git checkout -b add/user-profile-page
```

ブランチ名を見て、なんのためのブランチなのかわかるように説明的な名前をつけましょう。
明確なルールは弊社内でも決まっておらず、世の中を見ても諸説あるので、
なんとなく何やりたいか分かるくらいで大丈夫です。(迷っている時間ももったいないので)  


この記事を書いた人が使っているものとしては

* feature/*(新機能開発)
* bugfix/*(バグ修正)
* hotfix/*(急ぎの修正 バグ、デザイン、機能問わず)
* fix/*(コメントなどの軽微な修正)
* add/*(何かの追加)
* remove/*(何かを削除)
* rename/*(名前変更)
* modify/*(機能修正)
* issue11/(＃11のissueへの対応)

等を使っています。
アスタリスクの部分に機能やAPIのパスなど入れています。  
(あくまで一例なのでどれが正解というのはあまりないです。
チームで伝わればOK)

### ファイルを編集してコミット

ファイルを編集します。
ここでは仮に1ファイルを追加(user-profile-page.php)、別の1ファイル(README.md)を編集したことにします。

```sh
% touch user-profile-page.php
% echo 'Profile page is available.' >> README.md
```
変更したファイルはこのままではcommit対象になりません。
gitは次回のcommit対象を入れておくstageという状態を持っています。
変更したファイルやどのファイルがcommitされているのか調べるには
git statusコマンドを使用します。

```sh
% git status
# On branch add/user-profile-page
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#   modified:   README.md
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#   user-profile-page.php
no changes added to commit (use "git add" and/or "git commit -a")
```
statusを見ると既存ファイルは"not staged"、追加ファイルは"untracked"と言われています。
どちらもcommitの対象に加えます。

```sh
% git add README.md user-profile-page.php
% git status
# On branch add/user-profile-page
# Changes to be committed:
#   (use "git reset HEAD <file>..." to unstage)
#
#   modified:   README.md
#   new file:   user-profile-page.php
#
```
"Changes to be committed"に加えられました。
この状態からコミット対象から外す、などの操作も可能ですがここでは割愛します。
変更内容の区切りのいいところでコミットします。
(テンプレート追加した、設定ファイル整えた等。
これも明確にどこで区切ってコミットというルールはないので
見返したときに変更内容がわかりやすい区分で大丈夫です)

```
% git commit -m'[add]user-profile-page.php追加'
2 files to edit
[add/user-profile-page aaeff89] [add]user-profile-page.php追加
 2 files changed, 1 insertion(+)
 create mode 100644 user-profile-page.php
```
上記の様に-mを付けるとコミットメッセージをコマンドライン上で指定できます。
-mをつけない場合はエディタが開いてコミットメッセージを編集できます。

#### コミットメッセージについて

コミットメッセージはまず一行目に完結に変更内容を書き、
一行空白を開けて3行目移行に詳しい変更内容を記述するのが良いとされています。
普通にコミットログを表示した場合には一行目に書かれた内容だけが表示されるので、
そこだけ見てある程度内容が想像付くような書き方をしておくと良いです。

コミットログが空であるとか"update"、"fix"だけなど意味を成さないメッセージは避けましょう。

これも伝わればOKですが、
自分はこのページを参考にしています。
http://qiita.com/itosho/items/9565c6ad2ffc24c09364

### リモートにプッシュ

```sh
%git push origin add/user-profile-page
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 383 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
remote: Updating references: 100% (1/1)
To https://github.com/hogehoge/sample.git
 * [new branch]      add/user-profile-page -> add/user-profile-page
```

これでGitHub上でbranchを確認できる様になります。
(画像つきじゃなくてゴメンなさい、リポジトリトップのプルダウンから切り替えられます)


### Pull Requestする

以降はGitHub上での操作です

1. pushしたブランチをリポジトリTOPのプルダウンから選択
2. 変更したブランチの左側のリサイクルマークみたいなアイコンを押す
3. 「Create Pull Request」ボタンを押す
4. プルリクエストのタイトルとコメントを記載
5. 「Create Pull Request」ボタンを押す

プルリクエストの書き方の基本は

* タイトルはコミットメッセージと同じ様な書き方でOK
* コメントは変更内容がわかる様に書き最後にレビューしてもらいたい相手のメンション(@user名)を入れる

メンションを入れる相手は基本的には同じチームのメンバーやCollabolatorになりますが、  
今回は他のインターン生とチューターを入れておくと良いです。
メンションを入れると登録メールアドレス宛に通知が飛ぶので気づいてもらいやすくなります。  
(今回は同じ部屋で開発しているので声をかけた方がレスポンスは早いと思いますが)


※軽微な変更(リネームやコメント修正など)などであれば、  
次のレビューを待たずに自分でマージ(セルフマージ)してもOKですが、  
その場合も共有のためにメンションを入れセルフマージする旨と簡単に理由を書いておくとベターです。  
(「コメント直しだけなのでセルフマージしますー」など)  
これも扱っているコードの重要性次第だったりもするので、    
弊社でも部署によってはレビュー必須だったりもします


### レビュー(実装者以外)

以下の手順で進めます。

* GitBucket 上で差分が確認できるので、
気になった箇所にコメントを入れましょう。
* また、ソースコードをgit checkout (該当ブランチ)及びgit pullで取得し、
動作に問題がないか確認しましょう
* 特に問題なければLGTM(Looks Good To Me)のコメントと共に
LGTM画像を貼りましょう 。
(レビューを楽しくするための手法)
[ここで探すと楽です](http://lgtm.in/)

### masterにマージ(実装者)

* チームによって全員だったり一人だったり二人だったりしますが、決まった人数のLGTMがついたら、
実装者がプルリクエスト画面の下の方にあるボタンでマージします。
(今回は時間も限られているので一人でいいかなと思います、メンバーが見ても分からないようならチューターに見てもらうとか)
* マージしたらブランチを削除します。
  (復元はできるので消しちゃっていいです。残しておくと、どれが今使っているものわからなくなって混乱します)


コンフリクトが発生していてマージ出来なかったら下の記事を参考に解消してみましょう。
http://qiita.com/mapyo/items/a3ab9ef0c011b6757d49
レビュアーがやってもレビュイー(実装者)がやっても良いですが
後者の方が変更点をよく把握しているので、声をかけてやってもらうとスムーズです。

レビューの基準ですが、
今回に関してはあまり細かく指摘し合っても時間がかかってしまうので、
挙げること自体は問題ないですが、
実際に修正を行う箇所は明らかなバグや、簡単に直せて可読性や速度が上がりそうな部分、デザイン部分
などに止めた方がいいかもしれません。

ただ、他の人のソースを見るのは大変勉強になるので、
作業に余裕があればフィードバックはせずとも見ておくと良いです。


ちなみに
自分はプルリクエスト及びフィードバックやレビューをするときはこれを参考にしています
http://qiita.com/umanoda/items/93aec41213f8e3ce14c8


実際の開発ではここからテストにかけたり、ステージ環境にあげて最終確認を行なった上でデプロイします。


GitHub Flowではリリースされているコードと
masterブランチの差異が生まれないようにするのが原則なので、
masterにマージしたら、なるべく早くデプロイします。

## 余談

masterと開発用に新しく作るbranchの間に
developという開発中の機能を入れておくbranchを用意する
Git Flow という開発フローもあり弊社内ではGitHub Flowと併用しています。

Git Flowに関して詳しい説明は行いませんが、調べてみると勉強になるかと思います。