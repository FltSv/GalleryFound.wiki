/Hosting ディレクトリは、Firebase Hostingを使用したWebページの開発を行うファイルを格納しています。<br>
このWebページは以下の機能を提供します。
- ランディングページを兼ねたトップページ
- クリエイターがマイページにログインし、アプリに表示する情報をデータベースから入出力

> [!NOTE]
> CUI操作は、特機無き限り /Hosting にて実行するものとします。

## ローカルにおけるWebページ（JavaScript）のビルドおよびテスト
- 下記のコマンドを実行し、CUIに表示されたURLにアクセスすることで、<br>
本番環境をローカルでエミュレートできます。
    ```
    npx firebase emulators:start
    ```
- 変更したJavaScriptファイルを反映させるには、下記のコマンドを実行してください。
    ```
    npx webpack --mode development
    ```
    自動的に変更を適用したい場合、下記を実行してください。
    ```
    npx webpack --watch --mode development
    ```


## Webサイトへの自動デプロイ
GithubリポジトリへのPR作成時、またはmasterブランチへのPRマージ時に、自動的にデプロイが行われます。<br>
設定はGithub Actionsから行います。

- PR作成時は、有効期限7日間のプレビューチャネルとしてURLが生成されます。<br>
生成されるURLはActions実行時ログおよび自動配信メールに記載されます。

- masterブランチへのマージ時は、有効期限30日間のalphaチャネルが更新されます。<br>
更新毎に有効期限も更新されます。<br>
現時点でのURLは https://gallery-found--alpha-n59y62vk.web.app/ ですが、ハッシュ値が変化することがあるようです。<br>
アクセスできない場合、下記を実行します：
    ```
    npx firebase hosting:channel:open alpha
    ```