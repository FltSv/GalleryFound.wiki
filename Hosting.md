/Hosting ディレクトリは、Firebase Hostingを使用したWebページの開発を行うファイルを格納しています。<br>
このWebページは以下の機能を提供します。
- ランディングページを兼ねたトップページ
- クリエイターがマイページにログインし、アプリに表示する情報をデータベースから入出力

> [!NOTE]
> CUI操作は、特機無き限り /Hosting にて実行するものとします。

## ローカルにおけるWebページ（＋JavaScript）のビルドおよびテスト
- 下記のコマンドを実行することでローカルでWebページがホストされ、<br>
またJavaScriptなどの変更が反映されるようになります。（Webページ要リロード）
    ```
    npm run start
    ```
    実行を停止する場合、 `Ctrl + C` を押します。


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

## 命名規則

> [!NOTE]
> 検討中  
> 以下は大半がAIの書き写し

DDD（ドメイン駆動設計）を採用したReact/TypeScriptプロジェクトでは、各レイヤーごとに役割が明確になっているため、ファイル名の命名規則もそれに合わせたルールを設定すると可読性や保守性が向上します。以下に、レイヤーごとに大文字・小文字の使い分けやファイル名のケースについての一般的なガイドラインを示します。  

### 1. ドメイン層 Domain Layer

ビジネスルールやエンティティ、値オブジェクト、ドメインサービスなど、ドメインの概念そのものを扱います。

- **ファイル名・クラス名：PascalCase**  
  エンティティや値オブジェクトは、クラス名とファイル名をPascalCase（例：`User.ts`、`Order.ts`、`Money.ts`）にすることで、重要なドメインオブジェクトであることを明示します。
- **ドメインサービス・リポジトリインターフェースも同様に**  
  例：`UserService.ts`、`OrderRepository.ts`など。

PascalCaseはクラスやコンストラクタ関数の命名に一般的であり、ドメイン層の概念を強調できます。

### 2. アプリケーション層 Application Layer

ユースケースやアプリケーションサービスなど、ドメイン層とインフラ層をつなぐ役割を果たします。

- **ユースケースやサービス：PascalCase**  
  ユースケースは、`CreateUserUseCase.ts`、`UpdateOrderStatusUseCase.ts`のように、アクションが明示される名前にします。
- **関数やメソッド名はcamelCase**  
  ファイル内の実装としては、ロジックを持つ関数名やメソッド名はcamelCase（例：`execute()`、`validateInput()`）で記述します。

ユースケースやサービスは、プロジェクト内での主要な業務ロジックを担うため、PascalCaseによってファイル単位でも視認性を高め、内部実装ではcamelCaseを用いて一般的なJavaScript/TypeScriptのコーディング規約に従います。

### 3. インフラストラクチャ層 Infrastructure Layer

データベースアクセス、APIクライアント、外部サービスとの連携など、具体的な技術的実装部分を担当します。

- **クラスやサービス：PascalCase**  
  例：`UserRepositoryImpl.ts`、`HttpClient.ts`など。
- **補助的なユーティリティや設定ファイル：kebab-caseまたはcamelCase**  
  例：設定ファイルは`api-config.ts`、ユーティリティは`formatDate.ts`など、内容や用途に応じた命名を行います。

実装クラスやサービスは重要なモジュールであるためPascalCaseとし、設定やユーティリティはファイル単位で見分けやすいようにkebab-caseやcamelCaseを採用します。これにより、コードベース内で役割の違いを一目で把握しやすくなります。

### 4. プレゼンテーション層 Presentation Layer

Reactコンポーネント、ページ、スタイル、フックなど、ユーザーインターフェースに直接関わる部分を担当します。

- **Reactコンポーネント：PascalCase**  
  例：`Header.tsx`、`UserProfile.tsx`、`LoginForm.tsx`など。コンポーネントは常に大文字で始め、直感的にコンポーネントであるとわかるようにします。
- **フック：camelCase（`use`プレフィックス）**  
  例：`useAuth.ts`、`useFetchData.ts`など。Reactのカスタムフックは一般的にcamelCaseで記述し、`use`から始めることでフックであることを明示します。
- **CSS/スタイル関連：kebab-case**  
  スタイルファイルやCSSモジュールは、`header.module.css`、`user-profile.module.scss`のようにkebab-caseで記述するのが一般的です。

Reactのコンポーネントは見た目の構造として非常に重要な役割を持つため、PascalCaseを採用して区別しやすくします。また、フックは規約上`use`から始めるため、camelCaseで命名することで関数であることが明確になります。スタイルシートは複数の単語を含むことが多いため、kebab-caseで視認性と整合性を保ちます。
