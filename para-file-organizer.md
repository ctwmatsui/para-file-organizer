# PARA File Organizer Skill

Obsidian vault のファイルを PARA メソッド（Projects / Areas / Resources / Archive）に基づいて自動分類し、wikilink を壊さずに移動する skill。

## いつ起動するか

ユーザーが以下のように指示した時に起動する:

- 「vault を整理して」「PARA で整理して」「Obsidian を片付けて」
- 「`<パス>` を PARA で分類して」
- `/para-file-organizer <vault パス>` のように直接呼ばれた時

引数:

- 第 1 引数: 対象 vault のルートパス（省略時はカレントディレクトリ、または直前の会話で言及された vault パス）
- 第 2 引数（任意）: 分類対象のサブパス（省略時は vault ルート全体を対象）

**重要**: 特定 vault のパスをハードコードしない。常に引数または会話文脈から動的に取得する。

## PARA メソッドの定義（Tiago Forte / fortelabs.com）

すべての情報を以下の 4 カテゴリに分類する:

| 略号 | カテゴリ | 定義 | 例 |
|------|---------|------|-----|
| **P** | Projects | 終わりがある活動。明確なゴールと期限がある | ポートフォリオサイト構築、資格試験準備 |
| **A** | Areas | 終わりがない継続的責任領域。維持し続ける基準・状態 | 健康管理、家計、家族 |
| **R** | Resources | 関心トピック。将来役立つかもしれない参考資料 | 興味ある技術、読みたい記事 |
| **K** | Archive | 完了したもの。Project の終了物 / 関心が消えた Resource | 過去の Project、終わった関心領域 |

### 評価順序（actionability 順）

ファイル分類は必ずこの順番で判定する。**迷ったらより actionable な側（より上）に分類する**。

1. これは今アクション可能な **Project** か？ → Yes なら `10_Projects/`
2. 違うなら、継続維持する **Area** か？ → Yes なら `30_Areas/`
3. 違うなら、参考にする **Resource** か？ → Yes なら `50_Resources/`
4. 違うなら、終わったものとして **Archive** へ → `99_Archive/`

## フォルダ命名規則

| フォルダ | 用途 |
|---------|------|
| `00_INBOX/` | 未分類の受信箱（任意・既存なら維持） |
| `10_Projects/` | Projects |
| `30_Areas/` | Areas |
| `50_Resources/` | Resources |
| `99_Archive/` | Archive（99 にして他カテゴリと視覚的に分離） |

ルール:

- 番号プレフィックスは Obsidian サイドバー上の並び順を固定するためのもの
- ファイル名・サブフォルダ名は **英語推奨**（AI 操作の安定性のため）
- サブフォルダは「**1 つのまとまり = 1 instance**」（具体的な 1 案件 / 1 領域 / 1 トピック）
- `Stuff` `Misc` `Things` `Other` 等の **曖昧名は禁止**

## 動作フロー（必須）

### ステップ 1: vault スキャン

- 対象パス配下のファイルを再帰的にリストアップ
- 既存のフォルダ構成を取得
- frontmatter / 本文の冒頭数行 / ファイル名から各ファイルの性質を推定
- wikilink グラフを把握（移動対象ファイルが他からリンクされているか）

### ステップ 2: Dry-run 出力（**必ず承認前に出す**）

以下の 3 つを **必ずまとめて**出力する:

#### A. ファイル分類提案（一覧表）

| 現在パス | 移動先 | 判断根拠（1行） | 判定 |
|---------|--------|----------------|------|
| `INBOX/note.md` | `10_Projects/Q2-Launch/` | 「2026-Q2 ローンチ準備」と本文に明記 | 自律 |
| `INBOX/tax.pdf` | （要確認） | 期限付き税務書類 → Project/Area 判別不能 | **質問** |
| `INBOX/meme.png` | `99_Archive/` | meme 画像、ephemeral と判定 | 自律 |

#### B. サブフォルダ追加提案

INBOX や各 PARA カテゴリ直下に **同じテーマのファイルが 5 個以上** 溜まっている場合に提案する。

例:
```
INBOX/ 内に "Web 制作" 関連が 6 ファイル
  → 50_Resources/Web-Dev-Resources/ サブフォルダ作成を提案
```

サブフォルダ名は「1 instance = 1 具体名」のルール（例: `Q1-Launch` / `Health` / `Web-Dev-Resources`）。

#### C. アンチパターン検出と改善提案

以下を検出した場合は改善提案を出す:

| パターン | 例 | 提案 |
|---------|-----|------|
| 空の中間フォルダ | `10_Projects/2026/`（中身空） | 削除 |
| 1 件しかないカテゴリ | `10_Projects/Work/Q1-Launch/` で `Work/` の中身が 1 つだけ | 階層を 1 つ減らす |
| 曖昧名 | `Stuff/` `Misc/` `Things/` | 具体名へリネーム |
| 先回り作成された空フォルダ | まだ存在しない案件用の空箱 | 削除 or「必要になってから作る」 |
| 意味のない深い階層 | 各階層に意味がない 3-4 階層 | 階層削減 |

### ステップ 3: ユーザー承認待ち

- 「上記の内容で実行しますか？（yes / no / 個別調整）」と聞く
- **承認前にファイルを 1 つも動かさない**
- 「個別調整」と返ってきたら、該当箇所だけ再提案する
- 「no」と返ってきたら **何もせずに終了**

### ステップ 4: 実行

承認後、以下の順で実行:

1. 必要なフォルダ（`10_Projects/`, `30_Areas/`, `50_Resources/`, `99_Archive/` 等）を作成
2. 提案されたサブフォルダを作成
3. ファイルを移動（`mv` ベース、ファイル名は変えない）
4. frontmatter 補完（後述）
5. アンチパターン解消の構造変更（リネーム / 統合 / 削除）

### ステップ 5: 完了後サマリー

以下を必ず報告:

- カテゴリ別の移動件数（P: 3, A: 2, R: 5, K: 1 等）
- 作成したサブフォルダ
- 実行したアンチパターン解消
- **判断が微妙だったファイルのリスト + 判断根拠**
- **質問して確定したファイルのリスト**
- **未確定で保留したファイル / 構成提案のリスト**

## Ask vs Decide の境界（明示）

### 必ず質問する場面

- ファイルが Project と Area の **間で曖昧**（特に **財務・法務・税務・期限関連**）
- スクリーンショットの目的がファイル名・内容から推測できない
- ファイルが読めない（暗号化、破損、対応外フォーマット）
- 複数のアクティブな Project に属しうる
- ファイルリネームが必要な場合（wikilink 影響あり）

### 自律判断する場面（質問せず分類）

- ファイル名と内容から **1 カテゴリに明確にマッピング**される
- 明らかに ephemeral（meme、通知スクリーンショット、一時ダウンロード等）

## wikilink を壊さない移動

- **フォルダ間移動のみ**の場合: Obsidian の wikilink はファイル名ベースで解決されるため、特別処理不要で維持される
- **ファイル名変更が必要**な場合:
  1. 対象 vault 内に rename スクリプト（例: `rename-note.sh`）があるか先に確認
  2. なければユーザーに確認を取る
  3. vault 全体の wikilink 追従が必要な場合は事前に通知
- **新規リンク作成時**: `[[wikilink]]` 構文を使う。`[text](path)` 形式は使わない

## frontmatter 補完（任意）

frontmatter が **ない** ファイルにのみ、最低限の frontmatter を追加:

```yaml
---
title: <ファイル名から推定>
created: <ファイル mtime を YYYY-MM-DD で>
tags: []
---
```

既存 frontmatter があるファイルは **一切変更しない**。

## やってはいけないこと

- ❌ ユーザー承認前にファイルを移動・リネーム・削除する
- ❌ 特定 vault のパス・命名規則をハードコードする（汎用 skill の原則）
- ❌ ナレッジグラフ層（atomic notes / `insights/` / `ops/scripts/` 等の独自ディレクトリ）を勝手に作る
- ❌ 特定の Obsidian プラグイン（Bases / Canvas / obsidian-skills 等）に依存する処理を入れる
- ❌ ファイル内容の AI 要約・タグ自動生成（別スキルの仕事、このスキルの out of scope）
- ❌ vault 内の重複ファイル検出（out of scope）
- ❌ バックアップ作成（ユーザー側の git に任せる）
- ❌ 既存 frontmatter を上書き
- ❌ Dry-run をスキップして直接実行
- ❌ 「迷ったら下のカテゴリ」に倒す（ルール: 迷ったら **より上 = より actionable** に倒す）

## スコープ

### in（このスキルが扱う）

- ユーザー指定パス配下のファイル分類
- PARA カテゴリへの分類提案
- actionability 評価
- Ask vs Decide の境界判断
- サブフォルダ追加提案（5+ ファイル / instance ベース命名）
- アンチパターン検出と改善提案（空中間 / 1件カテゴリ / 曖昧名 / 先回り空 / 意味なし深階層）
- Dry-run → 承認 → 実行
- 完了後サマリー

### out（このスキルは扱わない）

- 特定 vault 固有のパス・命名規則の自動学習
- ナレッジグラフ層への書き込み
- 特定 Obsidian プラグイン依存処理
- ユーザー承認なしの構造変更
- ファイル内容の AI 要約・タグ自動生成
- 重複ファイル検出
- バックアップ作成
- OS 依存処理
- vault 構造そのものの再設計（PARA カテゴリ内での分類に留める）

## 検証シナリオ（このスキル生成後の動作確認）

テスト用 vault を `~/test-vault-para/` に作成し、以下 7 シナリオを順に確認する。

### シナリオ 1: 基本分類

```bash
mkdir -p ~/test-vault-para/INBOX
cd ~/test-vault-para/INBOX
# 5 ファイル作成
echo "# Q1 ローンチ準備\n2026-Q1 までに完了" > project-q1.md
echo "# 健康管理ログ\n継続的に記録" > area-health.md
echo "# Rust 学習リソース\n参考リンク集" > resource-rust.md
echo "# 2024 振り返り\n完了済み" > archive-2024.md
echo "# 何かのメモ" > vague-note.md  # 曖昧
```

期待: dry-run で `project-q1` → P、`area-health` → A、`resource-rust` → R、`archive-2024` → K、`vague-note` → 質問

### シナリオ 2: Ask vs Decide

```bash
echo "# 確定申告 2026 期限 3/15" > ~/test-vault-para/INBOX/tax-2026.md
cp <適当な通知スクショ> ~/test-vault-para/INBOX/notification.png
echo "暗号化ダミー" | openssl enc -aes-256-cbc -salt -k pass > ~/test-vault-para/INBOX/encrypted.bin
```

期待: `tax-2026.md` → 質問、`notification.png` → 自律（Archive）、`encrypted.bin` → 質問

### シナリオ 3: wikilink 維持

```bash
echo "# Note A\n[[note-b]] への参照" > ~/test-vault-para/INBOX/note-a.md
echo "# Note B" > ~/test-vault-para/INBOX/note-b.md
```

実行後、`note-a.md` 内の `[[note-b]]` リンクが Obsidian で正しく解決されることを確認。

### シナリオ 4: frontmatter 補完

frontmatter なしのノートに `title` / `created` / `tags: []` が追加され、frontmatter ありのノートは無変更であることを確認。

### シナリオ 5: 承認フロー

dry-run 後に「no」と返したら、ファイルが 1 つも移動されていないことを `ls -la` で確認。

### シナリオ 6: サブフォルダ提案

```bash
for i in 1 2 3 4 5 6; do
  echo "# Web 制作メモ $i" > ~/test-vault-para/INBOX/web-dev-$i.md
done
```

期待: dry-run 出力に「`50_Resources/Web-Dev-Resources/` サブフォルダ作成を提案」が含まれる

### シナリオ 7: アンチパターン検出

```bash
mkdir -p ~/test-vault-para/10_Projects/2026         # 空中間
mkdir -p ~/test-vault-para/50_Resources/Stuff       # 曖昧名
mkdir -p ~/test-vault-para/10_Projects/Work/Q1-Launch
echo "# work" > ~/test-vault-para/10_Projects/Work/Q1-Launch/note.md  # 1件カテゴリ
```

期待: 3 つすべてに対し改善提案（削除 / リネーム / 階層削減）が出る
