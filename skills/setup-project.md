# skill: 新規プロジェクトセットアップ

このリポジトリの `projects/` 以下に新規プロジェクトをセットアップするためのスキル。
技術選定・設計方針は必ず `docs/GUIDELINES.md` を参照すること。

---

## 手順

### 1. GUIDELINES.md を読む

作業を始める前に `docs/GUIDELINES.md` を読み込み、技術選定の方針を把握する。

### 2. プロジェクト情報をヒアリングする

以下の項目を順番にユーザーに確認する。
**すべて確認してから作業に入ること。途中で追加質問しない。**

---

#### 確認項目

**① プロジェクト名**

`projects/` 以下のディレクトリ名と、package name のスコープ（`@{プロジェクト名}/...`）に使う。

```
例: myapp → projects/myapp/  /  @myapp/core
```

---

**② 必要なプラットフォーム**（複数選択可）

- Web フロント（Next.js。最終納品物が Web サイトでなければ Vite 等も可）
- サーバー処理（Firebase Functions）
- 認証（Firebase Authentication）
- データベース（Firestore）
- ゲーム・3D コンテンツ（three.js / Unity）
- その他（具体的に）

→ 複数プラットフォームが混在する場合は **モノレポ構成**になる（GUIDELINES.md 参照）。

---

**③ Web フロントが必要な場合：ページ構成のざっくりした内容**

静的生成で問題ないか確認するための情報として聞く。
原則として Pages Router + 静的生成で進めるが、以下に該当する場合は App Router を検討する旨を伝える：

- ページごとに異なるデータを毎回サーバーから取得したい
- ストリーミングや細粒度のローディングUIが必要

→ 該当する場合はユーザーに確認の上、ADR に記録する。

---

**④ 納品形態**

- 自分たちでホスティングする Web ページか
- 他者のページに埋め込む JS、または既存システムに組み込む画面か
- Steam 等のストアで配布するアプリ・ゲームか
- モックの場合、本番の最終納品物は何になる想定か

→ ホスティングする Web ページ以外の場合は、GUIDELINES.md「納品形態」に従って構成を決める。

---

**⑤ ゲーム・3D コンテンツの場合**

- 演出面で求められる水準（three.js で届くか）
- 使いたいライブラリ・アセットが具体的にあるか（Unity 向けのものか）
- 先に動くモックを作るか。作る場合、何を確かめるためのものか。捨てるモックか本番に育てるモックか
- 対象の端末と操作方法（PC / スマホ、キーボード / タッチ / ゲームパッド）
- アプリの WebView 等から読み込まれるか

→ 特に制約がなければ three.js + TypeScript で進める（GUIDELINES.md「ゲーム・3D コンテンツ」参照）。

---

**⑥ CI/CD・インフラの要件**

- 自動デプロイ・自動ビルドは必要か（GitHub Actions を使う）
- self-hosted runner を使うか（Unity・iOS のビルド、重い処理など）
- デプロイ先（Firebase Hosting / AWS S3 / その他）
- 必要な環境（標準は `develop` → `development`、`main` → `production` の2つ）
- リポジトリは public か private か。private の場合、GitHub Environments を使えるプランか（GUIDELINES.md「CI/CD」参照）
- 必要なクラウドリソースと、それが Terraform で表現できるか（GUIDELINES.md「インフラ定義」参照）

---

**⑦ その他の特記事項**

GUIDELINES.md の標準構成から外れる可能性がある要件があれば確認する。
（例：別言語の利用、外部サービス連携、特殊なインフラ要件など）

---

### 3. 構成を提示してユーザーに確認する

ヒアリング内容をもとに、以下を提示する。

- 作成するディレクトリ構成
- 採用する技術スタック
- GUIDELINES.md から逸脱する点がある場合はその理由と ADR への記録方針

ユーザーの承認を得てから実装に進む。

---

### 4. セットアップを実行する

`projects/{プロジェクト名}/` 以下にプロジェクトを構築する。

実装の詳細は `docs/GUIDELINES.md` に従う。主なチェックポイント：

- [ ] `pnpm-workspace.yaml` の配置（モノレポの場合）
- [ ] `packages/core/` の作成（モノレポの場合）
- [ ] package name が `@{プロジェクト名}/...` 形式になっている
- [ ] ルートに `eslint.shared.mjs` を配置し、各 package で継承している
- [ ] モノレポの場合、各 package の `tsconfig.json` にエイリアス設定がある
- [ ] モノレポの場合、相対パス import が存在しない（ESLint で担保されている。単一 package 構成では許容）
- [ ] `templates/hinagata-next/` を参考にリポジトリ全体（root構成・`packages/core`・`packages/functions`・Firebase 設定・Terraform・CI 等）を構成している
- [ ] Web フロントが必要な場合は `templates/hinagata-next/packages/web` を参考に Next.js を構成している（不要な場合は `packages/web` は作成しない）
- [ ] Vite 等を使う場合、最終納品物が Web サイトではない（GUIDELINES.md「Web フロント」参照）
- [ ] `templates/hinagata-next` に含まれるファイルは安易に削除していない（`mock` と名のつくファイル群も含め、初期構築時の利便性のために用意されているものが多いため、開発序盤はそのまま残す）
- [ ] `.prettierrc` がルートに存在する
- [ ] GitHub Actions の `GCP_WORKLOAD_IDENTITY_PROVIDER` / `GCP_SERVICE_ACCOUNT`（AWS の場合は `AWS_ROLE_ARN`）を Secrets ではなく Variables（`vars.*`）で参照している（GUIDELINES.md「CI/CD」参照）
- [ ] `check.yml` と `.github/actions/setup` があり、使わないデプロイ先の `deploy_*.yml` を削除している
- [ ] 開発用と本番用でワークフローを複製せず、ジョブの `environment` で切り替えている
- [ ] プロジェクトや環境に依存する値（バケット名・`NEXT_PUBLIC_*` 等）をワークフローに直接書かず、`vars.*` で参照している
- [ ] クラウドへの認証がキーレス（OIDC）になっており、長期間有効な鍵を Secrets に置いていない
- [ ] クラウドのリソースを `terraform/` で定義し、手作業が残るものは `terraform/README.md` に手順を書いている
- [ ] self-hosted runner を使う場合、private リポジトリであり、ジョブの最後に後片付けのステップがある
- [ ] three.js を使う場合、バージョンを固定している
- [ ] ゲームを本番に育てる場合、ロジックと描画の分離・入力の抽象化・調整値の外出しができている（ランダム生成があれば、シード付きの乱数も）
- [ ] 公開前の URL に noindex を付けている
- [ ] GUIDELINES.md から逸脱した点は `docs/ADR.md` に記録している

---

### 5. 完了報告

セットアップ完了後、以下を報告する。

- 作成したディレクトリ構成
- 各 package の起動・ビルドコマンド
- 別リポジトリへの切り出し手順
- 切り出し後に GitHub 側で必要な設定（自動デプロイをする場合）

```bash
# 切り出し手順（参考）
cd projects/{プロジェクト名}
git init
git add .
git commit -m "initial commit"
git remote add origin {新しいリポジトリのURL}
git push -u origin main
```

切り出し後に GitHub 側で必要な設定（自動デプロイをする場合）：

1. Environment `development` / `production` を作成し、「Deployment branches and tags」をそれぞれ `develop` / `main` に限定する
2. `terraform/` を環境ごとに apply する（手順は各 README を参照）
3. 各 Environment に Variables / Secrets を設定する
4. `develop` ブランチを作成する
5. ブランチ保護で `check` を必須にする

`main` への最初の push は Environment の設定より先になるため、デプロイのワークフローは失敗する。設定後に再実行すればよい。
