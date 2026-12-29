# 技術選定・設計ガイドライン

プロジェクト横断で適用する技術選定の方針と設計判断の基準をまとめたドキュメント。
新規プロジェクト立ち上げ時や、技術的な意思決定の際にここを参照する。

---

## 言語

### TypeScript を原則使用

プラットフォームによらず、コードは極力 TypeScript で記述する。
よほどの理由（プラットフォーム制約・既存資産の引き継ぎ等）がない限り、別言語を選択しない。
Unity を採用する場合の C# は例外とする（「ゲーム・3D コンテンツ」を参照）。

---

## パッケージ管理

### pnpm を使用

TypeScript / JavaScript を使うすべてのプロジェクトで pnpm を採用する。
npm・yarn は使用しない。

---

## リポジトリ構成

### 雛形リポジトリ: hinagata-next

新規プロジェクトの構成は、原則として雛形リポジトリ [fnobi/hinagata-next](https://github.com/fnobi/hinagata-next)（`templates/hinagata-next` に submodule として配置）を参照する。
Next.js フロントに限らず、**モノレポ全体の雛形**として扱う。

- ルート構成（`pnpm-workspace.yaml`・`eslint.shared.mjs`・`.prettierrc` 等）
- `packages/core`（共通の型・スキーマ・副作用のないロジック）
- `packages/functions`（Firebase Functions）
- `packages/web`（Next.js フロント）
- Firebase 設定（`firebase.json` 等）・Terraform・GitHub Actions ワークフロー

**Web フロントが不要なプロジェクトでは `packages/web` を無視してよい。** それ以外の要素（core・functions・Firebase・Terraform・CI 等）はフロントの有無によらず参考にする。

### 単一プラットフォームの場合

シンプルな単一 package 構成でよい。この場合も `eslint.shared.mjs` によるルール管理や `.prettierrc` の置き方は hinagata-next を参考にする。

### 複数プラットフォームが混在する場合（例：Webフロント + サーバー処理）

**pnpm workspace を使ったモノレポ構成**にする。基本構成は hinagata-next に準じる。

```
/
├── packages/
│   ├── core/          # 全 package 共通の型・スキーマ・副作用のないロジック
│   ├── web/           # Next.js フロント（不要なら省略）
│   ├── functions/     # Firebase Functions 等のサーバー処理
│   └── ...
├── pnpm-workspace.yaml
└── package.json
```

#### `core` package の役割

- すべての package から参照可能な共通リソースを置く
- Zod スキーマ・共通型定義・定数のほか、**複数の package から使う、副作用のないロジック**（計算・変換・検証など）が対象
- 通信・DB アクセス・DOM 操作など副作用のある処理や、1つの package でしか使わないロジックは含めない（各 package に置く）

---

## Lint

### ESLint を必ず導入

すべてのプロジェクトで ESLint を導入する。
モノレポ構成の場合はすべての package に ESLint を適用する。
設定フォーマットは **flat config（`eslint.config.mjs`）** を使用する。

#### ルール管理の方針

共通ルールをリポジトリルートの `eslint.shared.mjs` に export し、各 package の `eslint.config.mjs` で spread して継承する。

```js
// eslint.shared.mjs（ルート）
export const sharedRules = {
  // TypeScript
  "no-unused-vars": 0,
  "@typescript-eslint/no-unused-vars": 2,
  "@typescript-eslint/no-explicit-any": 2,
  "@typescript-eslint/explicit-member-accessibility": 2,
  "@typescript-eslint/no-unnecessary-type-assertion": 2,
  "@typescript-eslint/consistent-type-imports": ["error", {
    prefer: "type-imports",
    fixStyle: "inline-type-imports",
    disallowTypeAnnotations: true
  }],
  "@typescript-eslint/consistent-type-exports": "error",
  // import
  "import/consistent-type-specifier-style": ["error", "prefer-inline"],
  "import/no-duplicates": 2,
  // 相対パス import 禁止（後述。単一 package 構成では外してよい）
  "no-restricted-imports": ["error", { patterns: ["./", "../"] }]
};
```

```js
// packages/web/eslint.config.mjs（各 package）
import { sharedRules } from "../../eslint.shared.mjs";

export default [
  {
    rules: {
      ...sharedRules,
      // package 固有のルールをここに追記
    }
  }
];
```

#### Prettier との併用

フォーマットは Prettier に委ねる。`.prettierrc` をリポジトリルートに置く。
ESLint のフォーマット系ルールは設定しない（競合を避けるため）。

---

## Import

### モノレポではエイリアスを使用し、相対パス import を禁止

モノレポ構成では、すべての package で相対パスによる import（`../` `./` 等）を禁止する。
必ずエイリアスを設定して使用すること。
禁止は ESLint の `no-restricted-imports` ルール（`eslint.shared.mjs` 内で設定）によって機械的に担保する。

```ts
// NG
import { something } from '../../utils/something'
import { foo } from './foo'

// OK
import { something } from '@/utils/something'   // package 内
import { SomeType } from '@hinagata-next/core'   // core package 参照
```

#### 単一 package 構成の場合

相対パス import を許容する。`eslint.shared.mjs` の `no-restricted-imports` から相対パスの禁止を外してよい。
後からモノレポに移行するときは、エイリアスに揃える。

#### tsconfig の設定（`packages/web` の場合）

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

#### core package の参照

`packages/core` は pnpm workspace の package として定義し、package name でそのまま import する。
tsconfig の `paths` に追記する必要はなく、pnpm workspace のシンボリックリンクで解決される。

```ts
// packages/web/src/somewhere.ts
import type { SomeSchema } from '@myproject/core'
```

#### package name の命名規則

`@{プロジェクト名}/{package名}` の形式とする。
リポジトリ名には会社ルールのプレフィックス等が含まれる場合があるため、リポジトリ名ではなくプロジェクト名をベースにする。

```
@myproject/core
@myproject/web     （必要に応じて）
@myproject/functions
```

#### Next.js の場合の注意

Next.js は `tsconfig.json` の `paths` を自動的に読み取るため、`next.config` 側での alias 設定は原則不要。

---

## 納品形態

技術選定に入る前に、**最終的に何を渡すのか**を確認する。標準構成（Next.js の静的書き出し）に乗るかどうかは、ここで決まる。

| 納品形態 | 構成 |
|------|-----------|
| 自分たちでホスティングする Web ページ | 標準構成（「Web フロント」を参照） |
| 他者のページに埋め込む JS（SDK・ウィジェット等） | 独立 package にして Vite の library mode でビルドする |
| 既存システムに組み込む画面 | 組み込み先の技術に合わせる。確認用の土台と、渡すファイルをディレクトリで分ける |
| ストア等で配布するアプリ・ゲーム（Steam 等） | 「ゲーム・3D コンテンツ」を参照。Web 技術で作る場合は Vite 等を使ってよい（「Web フロント」を参照） |

### 埋め込み JS の場合

- React・emotion 等の UI フレームワークに依存させず、素の TypeScript で書く（埋め込み先の環境が不明で、配布サイズも小さい方がよいため）
- Shadow DOM 内に描画し、埋め込み先の CSS と干渉しないようにする
- 開発用のモックページは標準構成の `packages/web` で作り、SDK のソースを直接 import して呼び出す

---

## ゲーム・3D コンテンツ

### three.js / TypeScript をデフォルト採用

特に制約がなければ **three.js + TypeScript** で作る。
次のいずれかに当てはまる場合は **Unity** を採用する。

- 演出面で求められる水準（トップライン）が高い
- 使いたいライブラリ・アセット（広告 SDK 等を含む）が具体的にあり、それが Unity 向けである

Unity を採用した場合は、どちらの理由によるものかを ADR に記録する。
Godot 等、これ以外のエンジンは採用実績がない。使う場合は、試作で確かめたうえで ADR に理由を記録する。

three.js の場合の土台は、最終納品物で決まる。Web サイトとして公開するなら Next.js、Steam 等で配布するものやモックなら Vite 等でもよい（「Web フロント」を参照）。

### 仕様が固まる前に、動くモックを作る

空間の見え方・操作感・画面の向きなどは、資料だけでは決まりにくい。早い段階で動くモックを作り、触りながら決める。

- **そのモックで確かめることを、作る前に決める**（例：この操作が気持ちいいか）。確かめるのに要らない見た目や機能は後回しにする
- 本番が Unity の場合も、モックは Web（three.js 等）で作ってよい。本番のエンジンは、モックの結果を見て選び直してよい
- **捨てるモックか、本番に育てるモックかを最初に決める**
  - 捨てる場合：複数案を手早く作って比較し、採用しなかったものは残さない
  - 育てる場合：データの取得・保存など、後で差し替える部分をインタフェースで分けておく
- モックもリポジトリで管理し、push すれば関係者が見られる URL に反映される状態にする。スマホで遊ぶものは、早い段階から実機で触る
- 公開前の URL には `X-Robots-Tag: noindex, nofollow` を付ける。`robots.txt` で巡回を禁止すると、この指定自体が読まれなくなるので併用しない
  - noindex はアクセス制限ではない。見られて困るものは認証をかける

### 後から入れ直すと高くつくものは、最初に入れる

エンジンによらず、本番に育てる場合は次を最初から入れておく。

- **ロジックと描画の分離**：ゲームの状態と計算は、描画やエンジンの API に依存させない。テストもここを中心に書く
- **入力の抽象化**：キーボード・タッチ・ゲームパッドを、共通の「操作の意図」に変換してからロジックに渡す
- **シード付きの乱数**：ランダム生成があるゲームでは、同じシードで同じ結果を再現できるようにする
- **調整値の外出し**：速度や待ち時間など、遊び心地に関わる値を1か所にまとめる

### three.js を使う場合

- **three.js のバージョンは固定する。** バージョンが変わると、同じ設定でも明るさや色味が変わることがある。上げるときは見た目を比較して確認する
- three.js の import は描画を担当するディレクトリに閉じ、UI やゲームロジックからは型を介して使う
- ゲームロジック（乱数・生成・動きの計算等）は描画から切り離した純粋関数にし、単体でテストできるようにする
- 上の分離は ESLint で担保する。ロジック側のディレクトリで、`three` の import・DOM の参照・`Math.random`・`Date.now` を禁止する
- WebGL コンテキストの数を把握しておく。canvas を増やす前に、同じ canvas に描けないか検討する
- 素材の読み込みとシェーダーの準備は、演出が始まる前に済ませる
- WebGL が使えない・素材を読み込めない場合の挙動を決めておき、進行が止まらないようにする

### Unity を使う場合

立ち上げ時に以下を決める・確認する。

- Unity のバージョンと、上げるタイミングの判断者
- ビルドは GitHub Actions で行い、ビルドの仕組みをリポジトリ内に残す（「CI/CD」を参照）
- 改行コードを `.gitattributes` で揃える（Windows / macOS が混在すると、アセット周りのエラーの原因になる）
- 署名用の証明書・プロファイルの管理者と有効期限
- 使用するパッケージ・アセットのライセンス一覧（間接的に入るものも含め、後から調べると手間がかかる）

### 素材の受け渡し

- 素材の容量の目安を、制作に入る前に決めて共有する
- 受け取った素材を変換・圧縮する作業はスクリプトにしてリポジトリに置く（差し替えは何度も起きる）
- 差し替えの多いテクスチャは、モデルに埋め込まず別ファイルにする
- 3D モデルは、原点・向き・寸法・ポリゴン数の約束を文書にし、機械的に確かめられるものは検査スクリプトにする。AI に作らせる場合も、同じ文書と検査を使う
- 素材が届くまでは仮の形で動くようにし、1つずつ差し替えられるようにする
- 購入・配布素材は、改変とゲームへの組み込みが許されているかを採用前に確認し、出典とライセンスを記録する。Web で配信するモデルは取り出されやすいので、その点も確認する
- `.blend`・`.psd` 等の大きなバイナリを何度も更新する場合は、最初から Git LFS を使う（後から移すと、履歴の書き換えが必要になる）

### アプリから読み込む Web コンテンツの互換性

アプリの WebView 等から読み込むコンテンツ（Unity の WebGL ビルドを含む）は、更新しても古いアプリが使われ続ける。

- **配信パスには最初からバージョンを含める**（例：`/content/v1/index.html`）。古いアプリは古いパスを参照し続けられるようにする
- 古いアプリ × 新しいサーバー・データの組み合わせを、リリース前の確認項目に入れる
- 古いアプリが扱えないデータ（新しい種別の追加等）は、アプリが行き渡ってから反映する

---

## Web フロント

### Next.js を使用（Pages Router / 静的生成ベース）

**最終納品物が Web サイトの場合は Next.js** を採用する。
雛形は `templates/hinagata-next` の `packages/web` を参照する（リポジトリ全体の雛形については上記「リポジトリ構成」を参照）。

雛形に含まれるファイルは、プロジェクトに合わせて安易に削除しない。
特に `mock` と名のつくファイル群はプロジェクト初期構築時の利便性のために用意されているものが多く、開発序盤はそのまま使うことが多い。不要と判断できるまでは残しておく。

#### 構成方針

- **Pages Router を原則使用**（App Router は例外的な採用に留める）
- **SSR は使用しない**。`output: 'export'` による静的ファイル書き出しを基本とする
  - `pnpm build` で `dist/` 以下に静的ファイルが生成される
  - `NEXT_PUBLIC_BASE_PATH` 指定でサブディレクトリ配置に対応
- サーバー処理はフロントに混在させず、**別 package（Firebase Functions 等）として明確に分離する**

#### Next.js 以外（Vite 等）を使ってよいケース

**最終納品物が Web サイトではない場合に限り**、Vite 等を使ってよい。

- Steam 等での配布を想定したゲーム・アプリ（途中で Web の体験版やプレビューを公開する場合も含む）
- 試作・モック
- 他者のページに埋め込む JS（「納品形態」を参照）

画面全体が canvas のゲームでも、Web サイトとして公開するのが最終形なら Next.js を使う。
モックを Web サイトとして本番に育てることになったら、その時点で Next.js に移す。
Vite 等を使う場合も、pnpm・ESLint・Prettier などの共通ルールはそのまま適用する。

#### デフォルトで採用するライブラリ

| 用途 | ライブラリ |
|------|-----------|
| 状態管理 | Zustand |
| CSS-in-JS | emotion |
| テスト | Jest + Testing Library |

#### App Router を検討してよいケース

以下のような明確な要件がある場合に限り、App Router の採用を検討する。
ただし ADR に理由を記録すること。

- Server Components による細粒度なデータ取得が有効な場面
- Streaming / Suspense を活用したい場面

---

## サーバー処理・認証・データベース

### Firebase をデフォルト採用

サーバー処理・認証・データベースのいずれかの要件が発生した場合、**Firebase を第一候補**とする。

| 要件 | 採用技術 |
|------|----------|
| サーバー処理 / API | Firebase Functions |
| 認証 | Firebase Authentication |
| データベース | Firestore |

#### 採用の考え方

- これら3つは同一プラットフォームで完結するため、個別に別インフラを採用するメリットは少ない
- 要件が発生した都度、Firebase で倒せないか検討する
- **要件がないものは最初から入れない**（例：DB 要件がないのに Firestore を入れない）
- Firebase で明らかに解決できない要件（大規模バッチ・別言語ランタイムが必要 等）が生じた場合に、他の GCP サービスを検討する

#### Google スプレッドシートを使ってよいケース

人や AI がデータを直接見たり直したりする、小規模な内部ツールでは、Google スプレッドシートを保存先や入出力の窓口にしてよい。

- 件数が少なく（数百件程度まで）、同時に編集する人がほぼいないことを条件にする
- 行の並べ替えで壊れないよう、行番号ではなく ID で特定する
- Firestore が正のデータの場合、シートからの書き込みは下書き扱いにし、アプリの画面で確認してから反映する
- Firestore の代わりに保存先とする場合は、ADR に理由を記録する

---

## インフラ定義

### 極力 Terraform で表現する

クラウド上のリソースは、極力 **Terraform** で定義する。コンソールでの手作業で作ったものを正としない。
`terraform/` ディレクトリをリポジトリルートに置き、構成は hinagata-next を参考にする。

対象の例：

- API の有効化・サービスアカウント・IAM 権限
- CI/CD のキーレス認証（Workload Identity Federation 等）の設定
- データベース・ストレージ・CDN・DNS などのリソース

### サービス選定でも Terraform で表現できることを優先する

インフラやサービスを選ぶときは、**Terraform で構築・管理できるか（provider が対応しているか）を判断基準に含める**。
要件を満たす候補が複数あれば、Terraform で表現できるものを優先する。

### Firebase CLI との分担

アプリのデプロイと一緒に更新するものは、`firebase.json` と Firebase CLI で管理する。同じものを両方で管理しない。

| 管理方法 | 対象 |
|------|-----------|
| Firebase CLI | Hosting の配信設定・Functions のコード・Firestore のルールとインデックス |
| Terraform | 上記以外のリソースと権限 |

### Terraform で表現しないもの

次のものは手作業を許容する。手順を `terraform/README.md` に残す。

- プロジェクトの作成や課金設定など、Terraform を実行する前提になるもの
- シークレットの値（state に平文で残るため。入れ物の定義は Terraform でよい）
- provider が対応していない設定

---

## CI/CD

### GitHub Actions に寄せる

ビルド・テスト・デプロイは、なるべく **GitHub Actions** で完結させる。
ビルドの仕組みがリポジトリ内に残り、別プロジェクトへの流用や変更履歴の確認がしやすくなる。
Jenkins 等の外部の CI は、既存環境の引き継ぎなど明確な理由がある場合に限り、ADR に理由を記録する。

### ワークフローの構成

ワークフローは**役割ごとに1ファイル**とし、構成は雛形 hinagata-next に準じる。

| ファイル | 役割 | 起動条件 |
|------|-----------|-----------|
| `.github/workflows/check.yml` | Lint・型チェック・テスト・ビルドの確認 | プルリクエスト |
| `.github/workflows/deploy_{デプロイ先}.yml` | ビルドとデプロイ | `develop` / `main` への push |
| `.github/actions/setup` | 共通の準備（Node.js / pnpm・キャッシュ・依存パッケージのインストール） | 上の2つから呼び出す |

- デプロイ先が違うものはファイルを分ける（例：`deploy_firebase.yml`・`deploy_aws_s3.yml`）。使わないデプロイ先のファイルは削除する
- **開発用と本番用など、向き先だけが違うワークフローを複製しない。** 次の「環境の分離」に従い、1つのファイルで切り替える
- ビルドは共通の準備に含めず、ワークフローの独立したステップにする。`firebase.json` の `predeploy` など、デプロイコマンドの中に Hosting のビルドを隠さない
- `check.yml` で使う `lint` / `typecheck` / `test` / `build` は、ルートの `package.json` からまとめて実行できるようにする。`lint` は確認だけにし、`--fix` は付けない
- `check` は、GitHub のブランチ保護で必須にする

### 環境の分離は GitHub Environments で行う

開発用と本番用のデプロイ先は、**GitHub Environments** で分ける。

| ブランチ | Environment |
|------|-----------|
| `develop` | `development` |
| `main` | `production` |

- ジョブの `environment` をブランチ名から決め、環境ごとに違う値はその Environment の Variables / Secrets に置く。変数名は環境間で揃え、`DEV_` / `PROD_` のような接頭辞は付けない
- 環境ごとに違う値は、リポジトリ側の Variables / Secrets に置かない。Environment 側の設定が漏れたときに、リポジトリ側の値が使われてしまう
- Environment の値は、ワークフロー直下の `env` では参照できない。ジョブの `env` に書く
- **「Deployment branches and tags」で、デプロイを許可するブランチを必ず限定する**
- Terraform を環境ごとに apply する場合は、workspace を分けて state が混ざらないようにする

private リポジトリで Environments を使うには、GitHub の有料プランが必要。使えない場合は、代わりの分け方を ADR に記録する。

### self-hosted runner を常に選択肢に入れる

GitHub-hosted runner で足りない場合は、CI サービスを変える前に **self-hosted runner** を検討する。

向いている例：

- Unity のビルド（ライセンスやキャッシュをマシンに置きたい場合）
- iOS / macOS 向けのビルド
- 時間のかかる、または高いスペックが必要な処理

使うときのルール：

- **private リポジトリでのみ使う。** public リポジトリでは、fork からの PR で任意のコードを実行される恐れがある
- シークレットをマシンに常駐させない。ジョブごとに受け取り、書き出したファイルは `if: always()` を付けた最後のステップで消す（self-hosted runner はジョブが終わっても初期化されない）
- `runs-on` のラベルで、OS と用途（Unity 等）を指定する

### キーレス認証を強く推奨

GitHub Actions からクラウドへの認証は、**OIDC によるキーレス認証**を使う。
サービスアカウントの JSON キーや AWS のアクセスキーなど、長期間有効な鍵を発行して Secrets に置くことは避ける。

| 接続先 | 方法 |
|------|-----------|
| GCP / Firebase | Workload Identity Federation（`google-github-actions/auth`） |
| AWS | IAM の OIDC プロバイダ + IAM ロール（`aws-actions/configure-aws-credentials` の `role-to-assume`） |

- ワークフローに `permissions: id-token: write` を設定する
- 信頼する対象は、リポジトリ単位まで必ず絞る。本番用は Environment でも絞る（ジョブに `environment` を付けると、OIDC トークンの `sub` はブランチ名ではなく Environment 名になる。ブランチの制限は Environment 側で行う）
- 認証の設定と権限は Terraform で定義し、権限は必要最小限にする
- CI 以外でも同じ考え方をとる。クラウド上の処理には実行用のサービスアカウントやロールを割り当て、ローカル開発では各自のアカウントでログインする

アプリの署名など、鍵がどうしても必要な場合は Secrets に置き、Environment 等で使えるジョブを限定する。
ストアへのアップロードなど、こうした鍵を使うジョブは push では動かさず、手動実行かタグを打ったときだけにする。
キーレス認証に対応したサービスで鍵を使う場合は、ADR に理由を記録する。

### 設定値は秘匿性で Secrets / Variables を使い分ける

Workload Identity Federation のプロバイダ名（`GCP_WORKLOAD_IDENTITY_PROVIDER`）やデプロイ用サービスアカウントのメールアドレス（`GCP_SERVICE_ACCOUNT`）は秘匿情報ではないため、**Secrets ではなく Variables**（`${{ vars.XXX }}`）で渡す。
Variables にしておくと値を GitHub 上で確認でき、設定ミスに気づきやすい。

デプロイ先のバケット名やリージョン、`NEXT_PUBLIC_*` など、**プロジェクトや環境に依存する値もワークフローに直接書かず、Variables に置く**。雛形から持ち込んだワークフローを、できるだけ書き換えずに使えるようにするため。

Secrets は API キー・パスワード等、漏れると困る値にだけ使う。`NEXT_PUBLIC_FIREBASE_API_KEY` など `NEXT_PUBLIC_*` の値は、ビルド結果に含まれて公開されるため Variables でよい。

クラウドへの接続に使う変数名は、**接続先のサービス名を頭に付ける**（`GCP_`・`AWS_` 等）。キーレス認証は GCP 以外でも使うため、`WIF_PROVIDER` のように接続先が分からない名前は使わない。

雛形 hinagata-next のワークフロー・Terraform もこの方針に沿っている（GCP は上の2つ、AWS は `AWS_ROLE_ARN`・`AWS_REGION`・`AWS_S3_BUCKET`）。必要な変数の一覧は、雛形の `README.md`・`terraform/README.md`・`terraform/aws/README.md` を参照する。

---

## 判断フロー早見表

```
新規プロジェクト開始
│
├─ 納品形態は、自分たちでホスティングする Web ページか？
│   ├─ Yes → 標準構成で進める
│   └─ No  → 「納品形態」を参照して構成を決める
│
├─ ゲーム・3D コンテンツか？
│   ├─ Yes → 演出の水準が高い、または Unity 向けの使いたいライブラリがあるか？
│   │         ├─ Yes → Unity
│   │         └─ No  → three.js + TypeScript（土台は下の「Web フロント」で決める）
│   └─ No  → スキップ
│
├─ JS/TS 以外の言語が必要か？
│   ├─ Yes → 理由を明記した上で例外として採用
│   └─ No  → TypeScript で進める
│
├─ 複数プラットフォームが混在するか？
│   ├─ Yes → pnpm workspace モノレポ構成 + core package
│   └─ No  → 単一 package 構成
│
├─ Web フロントが必要か？
│   ├─ Yes → 最終納品物が Web サイトか？
│   │         ├─ Yes → Next.js (Pages Router / 静的生成ベース)
│   │         └─ No  → Vite 等も可（Steam 等での配布・モック・埋め込み JS）
│   └─ No  → スキップ
│
├─ サーバー処理 / 認証 / DB が必要か？
│   ├─ Yes → Firebase (Functions / Auth / Firestore) を第一候補
│   └─ No  → スキップ
│
├─ クラウド上のリソースが必要か？
│   ├─ Yes → Terraform で表現できるサービスを優先し、Terraform で定義
│   └─ No  → スキップ
│
└─ CI/CD が必要か？
    ├─ Yes → GitHub Actions（必要なら self-hosted runner）+ キーレス認証 + Environments で環境を分離
    └─ No  → スキップ
```

---

## 例外・逸脱の記録

このガイドラインから逸脱する場合は、プロジェクトの `docs/ADR.md`（Architecture Decision Record）に理由を記録する。

```markdown
## [日付] [決定内容の概要]

### 背景
（なぜ標準構成では対応できなかったか）

### 決定
（何をどう変えたか）

### トレードオフ
（この選択のデメリット・将来のリスク）
```
