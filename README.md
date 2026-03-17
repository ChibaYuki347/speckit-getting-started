# Spec Kit Getting Started デモ

GitHub Spec Kit を使った**仕様駆動開発（Spec-Driven Development）**の一連のフローを体験するデモプロジェクトです。

## 概要

Spec Kit は、GitHubが提供するオープンソースの仕様駆動開発ツールキットです。  
「コードを先に書く」のではなく、**仕様を先に定義し、AIエージェントがそれを実装する**というアプローチを取ります。

## 前提条件

- **Python 3.11+**
- **[uv](https://docs.astral.sh/uv/)** （パッケージマネージャー）
- **Git**
- **VS Code** + **GitHub Copilot** 拡張機能

## セットアップ

```bash
# 1. specify-cli をインストール
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# 2. プロジェクトの初期化（このリポジトリは初期化済み）
# 新規の場合:
# specify init my-project --ai copilot
```

## デモの実行手順（一連のフロー）

VS Code のチャット（Copilot Chat）で、以下のスラッシュコマンドを**順番に**実行します。

---

### Phase 1: Constitution（プロジェクト原則の策定）

チャットで以下を入力:

```
/speckit.constitution シンプルさを重視し、テスト駆動開発を必須とする。TypeScript + Node.js をメイン技術スタックとし、REST API はOpenAPI仕様に準拠する。
```

**結果**: `.specify/memory/constitution.md` にプロジェクトの原則が書き込まれます。

---

### Phase 2: Specify（仕様の定義）

チャットで以下を入力:

```
/speckit.specify タスク管理アプリを作成する。ユーザーはタスクの作成・編集・削除ができる。タスクにはタイトル、説明、期限、優先度（高/中/低）、完了ステータスがある。タスク一覧はフィルタリングとソートが可能。
```

**結果**: `features/` ディレクトリに仕様ファイル（`spec.md`）が生成されます。

---

### Phase 3: Plan（技術的な実装計画）

チャットで以下を入力:

```
/speckit.plan Express.js でREST APIを構築し、SQLiteでデータを永続化する。フロントエンドはバニラHTML/CSS/JavaScriptで最小限のUIを構築する。
```

**結果**: `plan.md` が生成され、技術スタック・アーキテクチャ・ファイル構成などが計画されます。

---

### Phase 4: Tasks（タスク分解）

チャットで以下を入力:

```
/speckit.tasks
```

**結果**: `tasks.md` が生成され、実装計画が具体的なタスクに分解されます。

---

### Phase 5: Implement（実装の実行）

チャットで以下を入力:

```
/speckit.implement
```

**結果**: タスクリストに基づいて、AIエージェントがコードを自動生成・実装します。

---

## オプションコマンド

| コマンド | タイミング | 説明 |
|---|---|---|
| `/speckit.clarify` | Plan の前 | 仕様の曖昧な部分を質問形式で明確化 |
| `/speckit.analyze` | Tasks の後、Implement の前 | 成果物間の一貫性を分析 |
| `/speckit.checklist` | Plan の後 | 品質チェックリストを生成 |

## フロー図

```
Constitution → Specify → (Clarify) → Plan → (Checklist) → Tasks → (Analyze) → Implement
     │            │                    │                     │                     │
     ▼            ▼                    ▼                     ▼                     ▼
  原則策定    仕様定義            技術計画             タスク分解            コード実装
```

## プロジェクト構成

```
speckit-gettingstarted/
├── .github/
│   ├── agents/          # Copilot エージェント定義（各speckit.*コマンド）
│   └── prompts/         # プロンプトテンプレート
├── .specify/
│   ├── memory/          # constitution.md など永続データ
│   ├── scripts/         # セットアップ用シェルスクリプト
│   └── templates/       # 各成果物のテンプレート
├── .vscode/
│   └── settings.json    # Copilot Chat 設定
└── README.md
```

## 参考リンク

- [github/spec-kit](https://github.com/github/spec-kit) - 公式リポジトリ
- [Spec-Driven Development Methodology](https://github.com/github/spec-kit/blob/main/spec-driven.md) - 詳細な方法論
