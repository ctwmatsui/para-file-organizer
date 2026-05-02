# PARA File Organizer Skill

Obsidian vault のファイルを **PARA メソッド**（Projects / Areas / Resources / Archive）に基づいて自動分類し、wikilink を壊さずに移動する Claude Code 用 skill。

## 概要

Tiago Forte 提唱の PARA メソッド（[fortelabs.com](https://fortelabs.com/)）に従い、Obsidian vault 内のファイルを actionability 順で 4 カテゴリに分類する汎用 skill。

- **Dry-run 必須**: 必ず分類提案を出力 → ユーザー承認後に実行
- **wikilink 維持**: フォルダ移動のみで wikilink を壊さない
- **アンチパターン検出**: 空中間フォルダ / 1件カテゴリ / 曖昧名 / 先回り空フォルダ / 意味なし深階層 を検出して改善提案
- **汎用設計**: 特定 vault のパスをハードコードせず、引数で動的に対象を指定

## フォルダ命名規則

| フォルダ | 用途 |
|---------|------|
| `00_INBOX/` | 未分類受信箱 |
| `10_Projects/` | Projects（終わりがある活動） |
| `30_Areas/` | Areas（継続責任領域） |
| `50_Resources/` | Resources（参考資料） |
| `99_Archive/` | Archive（完了物） |

> ※ 一般的な PARA 解説では `20_Areas` / `30_Resources` も多いが、本 skill は番号 10/30/50/99 を採用（Obsidian サイドバー上で視覚的に余裕を持たせるため）。番号は vault 側の既存構成に合わせて変更可能。

## インストール

```bash
# Claude Code の commands ディレクトリにコピー
cp para-file-organizer.md ~/.claude/commands/

# 起動
/para-file-organizer <vault パス>
```

## 使い方

```bash
# vault ルート全体を対象に dry-run
/para-file-organizer ~/Documents/Obsidian/MyVault

# サブパス指定（INBOX のみ整理）
/para-file-organizer ~/Documents/Obsidian/MyVault INBOX
```

自然言語でも起動:

- 「vault を整理して」
- 「PARA で整理して」
- 「Obsidian を片付けて」

## 動作フロー

1. **vault スキャン**: ファイル一覧 / 既存フォルダ構成 / wikilink グラフを取得
2. **Dry-run 出力**: 分類提案 + サブフォルダ追加提案 + アンチパターン改善提案を 3 点セットで出力
3. **ユーザー承認待ち**: yes / no / 個別調整
4. **実行**: 承認後にフォルダ作成 → ファイル移動 → frontmatter 補完 → 構造変更
5. **完了後サマリー**: カテゴリ別件数 / 微妙だったファイル / 質問確定したファイル / 保留事項

## Ask vs Decide の境界

### 必ず質問

- Project と Area の間で曖昧（特に **財務・法務・税務・期限関連**）
- スクリーンショットの目的が推測できない
- ファイルが読めない（暗号化、破損）
- 複数のアクティブ Project に属しうる

### 自律判断

- ファイル名と内容から 1 カテゴリに明確マッピング
- 明らかに ephemeral（meme / 通知スクショ / 一時ダウンロード等）

## スコープ

### in
- ファイル分類、PARA カテゴリ振り分け
- サブフォルダ追加提案（5+ ファイル / instance ベース命名）
- アンチパターン検出と改善提案
- frontmatter 補完（無いファイルにのみ追加）
- Dry-run → 承認 → 実行
- 完了サマリー

### out
- 特定 vault 固有のパス・命名規則の自動学習
- ナレッジグラフ層（atomic notes / `insights/` / `ops/scripts/`）への書き込み
- 特定 Obsidian プラグイン依存処理
- ファイル内容の AI 要約・タグ自動生成
- 重複ファイル検出
- バックアップ作成（git に任せる）
- vault 構造そのものの再設計（PARA カテゴリ内分類に留める）

## 検証シナリオ

`para-file-organizer.md` の末尾に、以下 7 シナリオのテストファイル配置コマンドと期待動作を記載:

1. 基本分類（P/A/R/K/曖昧の 5 ファイル）
2. Ask vs Decide（税務 / 通知スクショ / 暗号化）
3. wikilink 維持
4. frontmatter 補完
5. 承認フロー（no で中止）
6. サブフォルダ提案（同テーマ 6 ファイル）
7. アンチパターン検出（空中間 / 曖昧名 / 1件カテゴリ）

テスト用 vault は `~/test-vault-para/` を使う想定。

## ライセンス

MIT
