## 1. プロジェクトの概要と目的

`meal-planner` は、登録済みの料理レパートリーと設定ルールに基づき、1週間分の夕食献立および買い物リストをAI（LLM）と連携して自動生成・管理するプロジェクトです。

- **主要目的**: 献立考案と買い物リスト作成の自動化・効率化
- **主な利用形態**:
  - GitHubリポジトリ上で献立データ（`meals/` 配下のJSONファイル）とルール（[`rules.json`](rules.json)）をバージョン管理
  - 定期実行タスク（ChatGPT等のAIスケジュール実行）がGitHub上の最新生データ（raw URL）を取得し、翌週分の献立と買い物リストを自動出力

---

## 2. ディレクトリ構成と各ファイルの役割

- **[`meals/meal.schema.json`](meals/meal.schema.json)**
  - `meals/` 配下の各JSONファイルのデータ形式をバリデーションするための JSON Schema（Draft 2020-12）。
  - 各ファイル共通でルートは `{"meals": [...]}` 形式であり、各要素は `name` (string), `category` (string), `ingredients` (array of string) を必須とします。
- **[`rules.json`](rules.json)**
  - 献立計画の日数、重複回避期間、食材の使い回し優先フラグ、買い物リスト集計方法などを定義した設定ファイル。
- **`meals/meals.json`**
  - 実際に献立生成で使用される料理データのマスター
- **[`prompts/create-schedule-task.md`](prompts/create-schedule-task.md)**
  - スケジューラー（AIアシスタント）へ投入するシステムプロンプト。GitHubリポジトリの Raw URL を直接参照するよう構成されています。

---

## 3. データ構造仕様

### 3.1 メニューデータ (`meals/meals.json`)

[`meals/meal.schema.json`](meals/meal.schema.json) で定義されている構造に厳密に従う必要があります。

#### フィールド仕様
- `name` (string, 必須): 一意な料理名。
- `category` (string, 必須): 料理のジャンル（「和食」「洋食」「中華」「エスニック」等）。
- `ingredients` (string[], 必須): 必要な食材・調味料のリスト。
  - **食材・調味料を区別せず配列に含める**（プロンプト側で調味料と食材の分類・集計を行う仕様）。
  - 一般的な呼称を用い、同一食材の表記揺れ（例: 「たまねぎ」と「玉ねぎ」、「鶏肉」と「鶏もも肉」など）を最小限に抑える。

---

## 4. エージェント向け行動規範・タスク別ガイドライン

AIエージェントが本リポジトリで作業する際は、以下の原則を遵守してください。

### 4.1 メニュー追加・編集時
1. **スキーマ準拠の維持**:
   - [`meals/meal.schema.json`](meals/meal.schema.json) の要件（`additionalProperties: false` 等）を破らないこと。
   - `name`, `category`, `ingredients` の必須フィールドを必ず含めること。同じ `name` でメニューの重複登録を禁止します。
2. **表記の統一**:
   - 既存の材料名一覧（`meals/meals.json`）を確認し、同一の食材については表記揺れを避けて既存の表記に合わせること。
3. **登録メニューの整合性**:
   - 重複するメニュー名がないか確認すること。

### 4.2 ルール・プロンプト修正時
1. **GitHub Raw URL との同期**:
   - [`prompts/create-schedule-task.md`](prompts/create-schedule-task.md) 内に記載されたデータ取得用 URL（`https://raw.githubusercontent.com/pen5hu/meal-planner/main/...`）が、リポジトリのディレクトリ構成と一致していることを常に確認・維持すること。
2. **ルールの整合性**:
   - [`rules.json`](rules.json) で変更した設定値が、[`prompts/create-schedule-task.md`](prompts/create-schedule-task.md) の出力方針や制約と矛盾しないようにすること。

### 4.3 献立・買い物リストの検証・シミュレーション時
- エージェントが自律的に献立作成をテストまたは検証する場合：
  - 登録済みメニューのみを使用する（推測で料理を追加しない）。
  - 食材の使い回し（重複利用）を考慮する。
  - 出力は指定された形式（1. 今週の献立、2. 買い物リスト）に沿う。

---

## 5. コミュニケーションおよび出力ルール
- **言語**: 回答、計画、コミットメッセージ、コードのコメント等はすべて**日本語**で記述してください。
- **参照元の明示**: ファイルや外部仕様を参照した場合は、必ずそのファイルパスや参照元リンク（例: [`rules.json`](rules.json)）を明記してください。
