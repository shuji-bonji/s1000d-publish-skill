# Publish Report の雛形

DM を作って入れた後の報告（Phase 9）。見出しは変えず、該当が無い項目は「なし」と書く。未接続の任意 MCP に頼る項目は「未実施（ツール未接続）」と書く。複数の DM は、表の行を増やす。

````markdown
# Publish Report

## 1. 材料と目的
- 材料: <文章 / メモ / 以前に作った下書き>
- 新規 / 版を上げる: <新規 / 材料を直して版を上げる（対象: <DMC>、版の上げ方: <issuePolicy>）>
- 種類の判断: <descript / proced / process / fault>（理由: <利用者と決めた根拠>）
- 使用ツール: <MCP ごとに、応答の最後の `_server` から `<name> <version>（core <core>）` と書き写す。`_server` の無い応答は「版の項目なし（D-38 より前の版）」と書く。版は解釈せず、npm の公開版との比較もしない>

## 2. 採番の規則
- モデル識別コード / システム差異コード: <値>
- SNS: <systemCode>-<subSystemCode>-<subSubSystemCode>-<assyCode>
- 情報コード: <種類> <infoCode>-<infoCodeVariant>（利用者が指定。試作の見本の値を使ったときは「試作用の値で意味を持たない」と書く）
- 品目位置コード / CAGE コード: <..> / <..>
- 機密区分: <値>（利用者の指定。値は解釈していない）
- 台帳: <前回の台帳を使った / 新規>。保存先: <パス / 未保存>。次の ICN の連番: <icnNext>

## 3. 作った DM
| DMC | 題名（techName / infoName） | 種類 | 版 | ファイル | 書き込み |
|---|---|---|---|---|---|
| <dmCode> | <..> | <kind> | <issueNumber>-<inWork> | <fileName> | <written のパス / 未書き込み> |

## 4. プロジェクトの決まり（BREX）
- 読んだ BREX: <DMC / 未実施（ツール未接続）>
- 書き手が守る決まりの要約: <`explain_brex` の応答から。無ければ「なし」>
- 人の確認が要る項目（`manualChecks`）: <件数と内容 / なし>

## 5. 検証状態
| 工程 | 結果 | 備考 |
|---|---|---|
| XSD | <valid / invalid / schema-not-found / not-run> | schema-not-found と not-run は「検証していない」。`schema.missingIssue` があれば「Issue <needed> の XSD なし（見つかったのは Issue <found>）」と足りない版を書く |
| BREX | <passed / violations / incomplete / not-run> | `manualChecks` は人の確認が要る |
| 照合した BREX | <層ごとに「<BREX の DMC>（発行番号 <used>）」。照合した層が無ければ「なし」> | `brex.layerIssues[]` から書く。`newerIssue`（もっと新しい版がある）・`requestedNotFound`（指した版が無く別の版で照合した）・`inWork`（作業中の版で照合した）に当たる層があれば、その旨を必ず書く。`not-run` で `brex.noBrexDmRef` が `optional`・`not-in-schema` なら「`brexDmRef` の無い文書（誤りではない）」と書く |
| 参照 | <resolved / unresolved> | 内訳: 仕様書への参照のみ <n>、素材の原本なし <n>、その他 <n> |

- 検証した時点: <組み立て直後 / 書き込み後に `verify_data_module` を実施>
- この報告は S1000D への準拠を判定していない。`valid` と `passed` は、XSD と機械で検査できる BREX のルールに誤りが無かったことだけを表す

## 6. 自動で直したもの（`appliedFixes[]`）
| 場所 | 変更前 → 変更後 | 根拠（`source`） |
|---|---|---|

## 7. 利用者が選んだもの
| 問題 | 候補 | 選んだ値 | `apply_fixes` の結果（`applied` / `rejected`） |
|---|---|---|---|

- 候補が無く、利用者に聞いて決めたもの（`confidence: none`）: <一覧 / なし>

## 8. DML との照合
- 照合した DML: <DML のコード / DML なし（CSDB に DML が無い）/ 未実施（ツール未接続）>
- 件数: found <n> / issue-mismatch <n> / not-found <n> / not-checked <n>
- 作った DM が DML に載っているか: <載っている / **載っていない（`notListed`）** / DML なし>
- DML の作成・更新は writer にまだ無いため、載っていない DM は利用者のツールで DML に足す必要がある

## 9. 未解決のまま残ったもの
- <問題と、残した理由（利用者の判断 / 候補なし / 素材なし）>

## 10. 任意の MCP
- brex（決まりの説明）: <実施 / 未実施（ツール未接続）>
- reader（CSDB にある DM の題名・版の確認）: <実施 / 該当なし / 未実施（ツール未接続）>
- spec（仕様書の原文の確認）: <確かめた箇所ごとに `citation`（例 `S1000D Issue 4.2, Chap 3.9.5.1, Para 2.1.2, p.<ページ>`）。本文は写さない / 引いた箇所: なし（利用者からの求めなし）/ 未確認（Issue <版> の仕様書なし）/ 仕様書の原文は未確認（ツール未接続）>
````

## 書くときの注意

- 「検証済み」「合格」の語は、`valid` と `passed` の範囲を超えて使わない
- 自動で直したものと、利用者が選んだものを混ぜない（根拠が違う）
- 書き込んでいないときは、見出し 3 の「書き込み」を「未書き込み」にし、見出し 8 は「未実施（書き込み前）」にする
- DML に載っていないことは、失敗ではなく事実として書く（DML の運用は利用者側）
