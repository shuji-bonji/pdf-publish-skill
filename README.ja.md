# pdf-publish-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skill](https://img.shields.io/badge/Claude-Skill-D97757?logo=anthropic&logoColor=white)](https://github.com/shuji-bonji/pdf-publish-skill)

🌐 [English version (README.md)](./README.md)

[PDF family](https://github.com/shuji-bonji#-pdf-family) の MCP サーバ群を編成して、PDF の**生成から納品までを品質ゲート付きで回す** **Claude Skill**。pdf-writer-mcp で書き、pdf-reader-mcp で読み戻し、pdf-verify-mcp（veraPDF）で機械採点する **write → read-back → verify ループ**を実行し、根拠付きの **Publish Report** を添えて納品します。

[pdf-trust-skill](https://github.com/shuji-bonji/pdf-trust-skill)（受け取った PDF を監査する）の**対**であり、こちらは「送り出す PDF を保証する」側です。

> **スコープ**: 本 Skill が保証するのは**構造・準拠性・抽出可能性**であって、文章内容の正しさではありません。合否判定は必ず pdf-verify-mcp（veraPDF 委譲）の結果を根拠とし、Skill 自身は判定しません。

## 何を提供するのか

このリポジトリは **MCP server ではなく Skill** です。ユーザーが「PDF/UA で作って」「品質保証付きで PDF 化して」と頼んだときに、Claude が PDF family の MCP を**どう組み合わせて使うか**をまとめた行動指針です。

```mermaid
graph LR
  subgraph skill["pdf-publish Skill (このリポジトリ)"]
    S1["品質ゲート水準<br/>none / readback / conformance(flavour)"]
    S2["修正ループ<br/>違反 clause → writer 操作対応表"]
    S3["Publish Report<br/>+ 実行ログ (JSONL)"]
  end
  subgraph loop["write → read-back → verify"]
    W["pdf-writer-mcp<br/>(必須)"] --> R["pdf-reader-mcp<br/>(推奨・観測)"]
    R --> V["pdf-verify-mcp<br/>(品質ゲートで必須・判定)"]
    V -->|"違反 → 修正 (上限3回)"| W
  end
  skill -->|orchestrate| loop
```

### なぜ MCP ではなく Skill なのか

PDF family の設計原則は「**決定論的計算は MCP サーバ、手順・判断・知識は Skill**」。出力パイプラインは純粋なオーケストレーション（順序・ゲート水準・エラー分岐・報告）であり、実作業は writer / reader / verify が担います。

### 学習データ工場として

このループは PDF family の北極星（PDF 専門 LLM）の**学習データ工場**でもあります。verify の合否がラベルになるため、opt-in の実行ログ（JSONL）を残せます。違反があった実行こそ負例 + 修正列として価値があります。

## パイプラインの流れ

**要件確認 → 生成・編集 → 読み戻し → 品質ゲート → 修正ループ（上限 3 回）→ 納品** の 6 段階で、各段の判断基準を定めています。

貫いている規律は 4 つです。

- **合否を言うのは verify だけ** — writer の `warnings` は事実の報告、reader の観測は観測であって、どちらも判定ではありません
- **writer の正常終了を「要求どおり出力された」の証拠にしない** — 読み戻して入力と照合し、要求した機能（添付・しおり等）の実在を出力側で確認します
- **自己申告と第三者採点をペアで見る** — `identify_conformance`（XMP の宣言）と `validate_conformance`（veraPDF 採点）の**差分**が所見の本体です。既存 PDF の編集では入力も採点し、「元から壊れていた」と「自分が壊した」を分けます
- **「宣言」と「適合」を混同しない** — `ensure_pdfa` / `ensure_tagged` は XMP に `pdfaid` / `pdfuaid` を書く道具で、文書に「規格に沿っています」と**名乗らせる**だけです。適合させはしません。宣言を書いたら必ず対応する flavour を verify で測ります（測れないなら宣言も書きません）。**自分で宣言を書いた後の `identify_conformance` は合格の根拠になりません**

> **各段の具体的な手順・ツール名・分岐条件は [`skills/pdf-publish/SKILL.md`](./skills/pdf-publish/SKILL.md) が正典です。** README には再掲しません（乖離を防ぐため）。違反 clause → writer 操作の対応表は [`references/conformance-notes.md`](./skills/pdf-publish/references/conformance-notes.md)、エラーコード分岐は [`references/error-codes.md`](./skills/pdf-publish/references/error-codes.md)、レポートとログの様式は [`references/report-and-log.md`](./skills/pdf-publish/references/report-and-log.md) にあります。

## 前提 MCP

| MCP | 必須/任意 | 役割 |
|---|---|---|
| [@shuji-bonji/pdf-writer-mcp](https://github.com/shuji-bonji/pdf-writer-mcp) (v0.35.0+ / **v0.36.0+ 推奨**) | **必須** | 生成・編集・PDF/UA 修復。**PDF/A-3b の器付け（`ensure_pdfa`）は v0.15.0 から・PDF/A-4 / -4f と PDF 2.0 出力は v0.16.0 から・`declarationRisks`（測ると落ちると分かっている宣言）は v0.17.0 から・`ensure_tagged` が成功時にも「宣言を書いただけで適合は測っていない」warning を返すのは v0.21.1 から・生成 3 ツールの `drawTitle`（題名を本文に描くか）は v0.23.0 から・PDF/UA を宣言した入力への `ensure_pdfa`（-4 / -4f）の拒否と `previousDeclaration`（`wasDeclared` を置き換えた）は v0.24.0 から・標準フォントで WinAnsiEncoding の字（`“` `—` `€` など）を受け付け、`FONT_REQUIRED`・`MISSING_GLYPH` が原因の字を `detail.characters` に返すのは v0.26.0 から・`tagged: true` と `pdfVersion: "2.0"` で PDF/UA-2 を書き、PDF/UA-2 の入力に `pdfa-4` を通すのは v0.27.0 から・全ツールの結果の `output`（書いたファイルの版と宣言）と `merge_pdfs` の `pdfVersion`、PDF 2.0 の入力への `pdfa-3b` の拒否は v0.28.0 から・PDF/UA-2 の文書に足す注釈とウィジェットの `/Contents` を ISO 14289-2 に合わせたのは v0.28.1 から・読み書きするフォルダーの設定が必須になり、出力を `outputFile` で渡すのは v0.35.0 から・`FILE_TOO_LARGE` の上限を `PDF_WRITER_MAX_FILE_SIZE_MB` で変えられ、`fill_form`・`tag_form_fields` の引数の誤りを `INVALID_ARGUMENT` で返すのは v0.36.0 から** |
| [@shuji-bonji/pdf-verify-mcp](https://github.com/shuji-bonji/pdf-verify-mcp) (**v0.37.0+ 推奨**) | 品質ゲートで**必須** | 宣言の識別と veraPDF 委譲の準拠判定。v0.20.0 から報告の先頭に `scope`（判定の射程）が入る。v0.26.1 から暗号化された文書の PDF/A 検証は `ENCRYPTED_PDF` を返す。v0.29.0 から `violations[]` は 200 件で切られ（`violationsTruncated`）、違反の数は `failedRules` で取る。v0.35.0 から、鍵を導けない暗号化文書の PDF/A 判定はエンジンにかかわらず `ENCRYPTED_PDF` を返す。v0.36.0 から読むフォルダーの設定が必須。v0.37.0 から `FILE_TOO_LARGE` の上限を `PDF_VERIFY_MAX_FILE_SIZE_MB` で変えられ、`retryable: true` になる |
| [@shuji-bonji/pdf-reader-mcp](https://github.com/shuji-bonji/pdf-reader-mcp) (**v0.35.0+ 推奨**) | 推奨 | 読み戻し（テキスト・論理順・フォント・タグ・メタデータの観測）。v0.14.0 で読み戻しのツールに `scope` が付き、行われなかった読みの項目が `null` になった —— 読み戻せたかどうかはここで決まる。v0.20.0 から、PDF 2.0 の出力の題名・日付を XMP から読む（`get_metadata`）。v0.35.0 から読むフォルダーの設定が必須 |
| [@shuji-bonji/pdf-spec-mcp](https://github.com/shuji-bonji/pdf-spec-mcp) | 任意 | 違反時の ISO 条項引用。**ISO 19005（PDF/A）は収録外**なので PDF/A の条文は引けない |

`pdf-writer-mcp` は plugin の `dependencies` で宣言しているので、この Skill を install すると
**自動で一緒に入る**（Claude Code v2.1.110 以上）。

## インストール

- **Claude Code**: `/plugin marketplace add shuji-bonji/claude-plugins` → `/plugin install pdf-publish@shuji-bonji`
- **Cowork**: Settings → Capabilities → Skills でこのリポジトリの `.plugin`（Releases 参照）を追加
- **手動 clone**: `git clone https://github.com/shuji-bonji/pdf-publish-skill ~/.claude/skills/pdf-publish-skill`

## 構成

```
skills/pdf-publish/
├── SKILL.md                        # 本体（Phase 0〜5・判定表・やらないこと）
└── references/
    ├── error-codes.md              # writer・reader・verify の構造化エラー（code / retryable / next_actions）の分岐表
    ├── conformance-notes.md        # veraPDF 実測ノート + 違反 clause → 修正対応表
    └── report-and-log.md           # Publish Report テンプレ + 実行ログ (JSONL) 仕様
```

## 関連

- 上位仕様: [PDFfamily specs/07-pdf-publish-skill.md](https://github.com/shuji-bonji/Document-Note/blob/main/mcps/PDFfamily/specs/07-pdf-publish-skill.md)
- 対になる Skill: [pdf-trust-skill](https://github.com/shuji-bonji/pdf-trust-skill)（受入監査）

## ライセンス

MIT © shuji-bonji
