## プロジェクト名
理想のリポジトリ設定の追求


## 期間
2024年12月〜

### 2024年
- 12月: プロジェクトの発足


## 開発メンバー
| 名前 | 役割 | GitHub ユーザーID | 得意分野 | 参画期間 |
| :---- | :----: | :---- | :---- | :----: |
| 坂本 | PM, SM, De, BE, SE | [sakataku1991](https://github.com/sakataku1991) | デザイン、フロント、<br>資料作成 | 2024/12 ~ |


## これまでに設定したことのメモ

### ブランチ
- [ ] とりあえずブランチ戦略「[Gitflow](https://www.atlassian.com/ja/git/tutorials/comparing-workflows/gitflow-workflow)」に則り、以下3つのブランチを作成した
    1. `main` ブランチ（デフォルトの `master` ブランチを `main` ブランチに改名した）
    2. `develop` ブランチ（`main` ブランチから作成した）
    3. `release` ブランチ（`develop` ブランチから作成した）

### プロジェクト
- [ ] 新しいプロジェクトを作成した

### issue
- [ ] issue のテンプレートを作成した

### Wiki
- [ ] Wiki の「Home」ページを作成した

### Settings
#### General
- Template repository
    - [ ] `Template repository` にチェックを入れた（このリポジトリを、リポジトリのテンプレートとして登録する）
- Default branch
    - [ ] デフォルトブランチを `develop` に変更した
- Pull Requests
    - [ ] `Always suggest updating pull request branches` にチェックを入れた（PRのブランチの最新化を常に促す。`Update branch` ボタンを使えるようにする。）
    - [ ] `Automatically delete head branches Loading` にチェックを入れた（PRがマージされたら、そのPRのヘッドブランチを自動的に削除する）

#### Code and automation
##### Branches
- [ ] 設定することなし！
    - `Classic branch protections` は設定しない！
    - `Rulesets` でブランチの保護ルール諸々を設定する！』

##### Tags
- [ ] 設定することなし！
    - ※本来、リリースされているアプリなどではここで Release タグの設定をしたりする！

##### Rules > Rulesets
- [ ] 設定内容の詳細はこちら↓
    - [GitHubのブランチのルールセットについて - Google スプレッドシート](https://docs.google.com/spreadsheets/d/18kb63AZt6BSi_wg1Ag5luPvemvhILDEfYN2MhMn5ReY/edit?usp=sharing)
    - 参考記事: [うん。これで事故るならしょうがない。GitHub ルールセットでGitの操作ミスと無縁になる - Zenn](https://zenn.dev/kuritify/articles/github-rulesets)

##### Rules > Insights
- [ ] 設定することなし！

##### Rules > Bypass Requests
- [ ] 設定することなし！

##### Actions > General
- [ ] デフォルトのままでOK

##### Actions > Runners
- [ ] 設定することなし！

##### Webhooks
- [ ] 設定することなし！

##### Copilot (Content exclusion)
- [ ] ※ GitHub Copilot にアクセスさせないパスやファイルを指定することができる

##### Environments
- [ ] ※ GitHub Enterprise プランでのみ利用できる機能
- [ ] ※環境ごとに環境変数を設定したりできる

##### Pages (GitHub Pages)
- [ ] 設定することなし！

##### Custom properties
- [ ] ※ GitHub Enterprise プランでのみ利用できる機能
- [ ] 謎機能

#### Security
##### Code security
- [ ] xxxxxx