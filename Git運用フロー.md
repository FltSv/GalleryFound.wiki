作業タスクはIssueで管理し、Issueごとにブランチを作成・マージして開発を行う、Issueドリブン開発を基本とします。

## Issue
- タイトルは日本語名を許可します。
- 作業の内容や複雑さに応じて、適宜説明文を記載してください。
- 自分が作業する場合、 `Assignees` に自分を割り当ててください。<br>
もしくは、他者に依頼した場合は依頼した他者を割り当てます。<br>
作業者未定の場合は、空欄としておきます。

## Branch
- 作業ブランチは、Issue詳細ページ右側`Development` → `create a branch`リンクから作成してください。
- 命名は日本語やマルチバイト文字を避け、なるべく英数字で右記形式としてください：`<Issue番号>-<作業の概要>`<br>
例：`7-vscode-hosting`、`10-hp-design-fix`<br>
※`<作業の概要>`の形式は、英数字であればPascal形式やchain-case形式などの形式は任意で構いません。
- ブランチ作成後、ローカル環境でfetch、checkoutを行ってください。
   ```
   git fetch origin
   git checkout <ブランチ名>
   ```

## Commit
- 後から履歴を追いやすいよう、適当な作業の区切りごとにコミットを行うようにしてください。
- コミットメッセージの形式は右記の通りとします：`#<ブランチ番号> <作業の概要>`<br>
例：`#1 クラス図の修正`、`#10 HPデザイン修正編集`
- コミット時に自動でフォーマット・構文チェックが行われます。<br>
下記のようなエラーが表示された際は `Gitログを開く` もしくは `コマンド出力を表示する` を押下し、エラー箇所の修正を行ってください。<br>
![image](https://github.com/FltSv/GalleryFound/assets/23271500/dac01065-5f31-40a7-954c-02c2f1756eb0)


## Pull Request (PR)
- 作業が終わったら、 [Branches · FltSv/GalleryFound](https://github.com/FltSv/GalleryFound/branches) より自分の作業ブランチを探し、<br>
`New pull request` ボタンからPRを作成します。
    - タイトルの形式は右記の通りとします：`#<ブランチ番号> <ブランチ全体の作業概要>`<br>
例：「#1 クラス構造変更」、「#7 vscode hostingルート修正」
    - `Reviewers` はデフォルトでレポジトリ管理者が設定されていますが、必要に応じて他者の追加を検討してください。
    - `Assignees` は基本的に `assign yourself` で自分を設定します。
- PRの作成後、自動でプレビューチャネルがデプロイされます。<br>
詳細は [Webサイトへの自動デプロイ](https://github.com/FltSv/GalleryFound/wiki/Hosting#web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%B8%E3%81%AE%E8%87%AA%E5%8B%95%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4) を参照してください。
- 指摘がある場合、下記の順番で対応を行います。
    1. ローカルでコードを修正し、適宜コミットを行います。
    1. 指摘に関する一通りの作業が完了した後、プッシュを行い変更をリモート（Github）に反映させます
    1. 指摘コメントに対し、処置を行った旨や処置を行う必要が無い旨などの返信を行ってください。<br>
この時点ではレビュイー（レビューされる人）は指摘のresolve（解決）は行いません。
    1. レビュワーは修正内容を確認し、resolveもしくは追加の指摘を行います。
- 具体的なフローについては、下記を参照してください。<br>
[GitHub における PR レビュープロセス - conversation の活用](https://developer.mamezou-tech.com/blogs/2022/06/29/reviewing-pr-on-github/)
### 競合発生時
1. VsCodeのターミナルで下記を実行します:
    ```
    git checkout master
    git pull
    git checkout <作業ブランチ>
    git merge master
    ```
1. VsCode上でマージを解決できるようになるため、解決を行う
1. `#<issue番号> 競合解決` などのメッセージでpushを行う


## Release
- `mobile/pubspec.yaml` のバージョン更新
- ドラフトで今回のバージョンで行った変更のリリースノートを書く  
この時点ではタグ付けは行わない
- `develop` -> `master` へマージ
- Android/iOSアプリで新バージョンリリース
- マージコミットにタグを付けてリリースノート作成
- バージョニングルール  
0.1.0 < 0.2.0-alpha < 0.2.0-alpha.1 < 0.2.0-beta < 0.2.0-rc < 0.2.0 < 0.2.1