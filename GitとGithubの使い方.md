# GitとGithubの使い方
## 基本
### Githubからローカルに
- Githubのリポジトリを自分のローカルに持ってくる
`git clone <url>`  

### ローカルからGithubに
#### 編集ファイルをステージング
- `git add <file_name of directory_name>`

#### ステージングしたファイルをコミット
- `git commit -m "<commit message>"`

#### Githubにpush
- `git push origin <branch名>`

### ブランチの切り替え
#### すでにあるブランチに切り替える場合
- `git checkout <branch_name>`

#### 新しいブランチを作る場合
- `git checkout -b <new_branch_name>`

※ ブランチネームは空白とかは使わない，できるだけ特殊文字も使わない

### ローカルのファイルにリモートの最新情報を持ってくる
- `git pull origin <branch_name>`

## このリポジトリのルール
### ブランチルール
- masterブランチ
  - 安定ブランチ，本番用ブランチ
- developブランチ
  - 開発用ブランチ，開発段階での安定ブランチ，これを公開するときに安定ブランチにマージ
- dev/issue{num}
  - 開発ブランチ，issue{num}にissueの番号を入れる．

## このリポジトリのコミットメッセージルール
### コミットルール
- コミットメッセージはissue{num}を載せる
- コミットメッセージラベルを付ける
  - [add] file or directory の追加
  - [mod] file or directory の編集
  - [fix] file or directory のバグや軽微な修正
  - [del] file or directory の削除
  - [otr] その他
- EX  
`git commit -m "[add] hogehoge.rb (issue#01)"`  
`git commit -m "[fix] fugafuga.vue (issue#02)"`  
`git commit -m "[mod] test.rb (issue#03)"`
