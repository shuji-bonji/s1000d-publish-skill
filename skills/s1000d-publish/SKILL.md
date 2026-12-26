---
name: s1000d-publish
description: 構造化した下書き（題名・段落・手順・警告・表・参照の木）から S1000D のデータモジュール（説明・手順・プロセス・故障探求）を 1 件ずつ作り、検証を通して CSDB に入れる手順。s1000d-writer-mcp の build_data_module で組み立て、残った修正は候補の中から利用者に選んでもらい、書き込み後に s1000d-verify-mcp で確かめ、DML との照合結果を含む Publish Report を返す。CSDB にある DM に節点を足す・取り除く・移す編集は、edit_data_module で元の XML を保ったまま行う。ユーザーが「この手順を S1000D の手順 DM にして」「仕様メモから説明 DM を作って」「この DM を書き直して版を上げて」「故障探求の DM を作りたい」「CSDB にある手順 DM に手順を足して」「この DM の段落を削って」「手順の順を入れ替えて」「作った DM が DML に載っているか確認して」「技術文書をデータモジュールにして検証まで」などに言及したら、単発の build_data_module 呼び出しで済ませず必ずこの Skill を使う。体験型マニュアルの JSON からの一括変換は experience-to-s1000d。XML は書かず、S1000D への準拠は判定しない。
---

# s1000d-publish — 下書きから検証済みのデータモジュールへ

技術文書の書き手の材料（手順、仕様メモ、故障の切り分け）を、構造化した下書きにして、S1000D のデータモジュール（DM）を 1 件ずつ作る手順書。
自前の組み立て・検証の処理は持たない。組み立ては s1000d-writer-mcp、検証は s1000d-verify-mcp の応答を根拠にする。

共通の原則:

1. **XML を書かない。** XML は writer が組み立てる。この手順に、LLM が XML を書く工程は無い。書くのは下書きの木だけ
2. **判定はサーバーが下し、Skill は説明する。** XSD・BREX・参照の判定、修正の候補、DML の照合は MCP の応答をそのまま根拠にする。応答を読んで利用者に説明し、次の操作を決めるだけで、判定を上書きしない
3. **候補の外の値を使わない。** 修正は `fixes[]` の候補から選ぶ。`confidence: none` のときと、`valueForm` が `range` / `pattern` のときは利用者に聞く
4. **書き込む前に確かめる。** `write: true` は、利用者が書き込み先を確認してからにする
5. **検証状態を必ず報告に書く。** `schema-not-found` と `not-run` を「合格」と書かない。S1000D への準拠は判定しない
6. **前提の MCP が無いときは止まる。** 必須の MCP が接続されていなければ、その旨と接続の方法を伝えて止まる。任意の MCP が無いときは、報告の該当項目に「未実施（ツール未接続）」と書く

> [!NOTE]
> この Skill は ASD とは無関係の個人プロジェクトの一部。S1000D® は ASD の登録商標。S1000D の仕様書・XSD・既定 BREX は同梱されておらず、利用者が入手して `S1000D_SPEC_DIR` で指定する。

## 前提 MCP

| MCP | 必須/任意 | 最低版 | 役割 |
|---|---|---|---|
| s1000d-writer-mcp | **必須** | 0.6.0 | `build_data_module`（採番・組み立て・検証・書き込み）、`apply_fixes`（選んだ修正の適用）、`edit_data_module`（CSDB にある DM に節点を足す・取り除く・移す。`marking` で変更の印を付ける）、`start_revision`（発行済みの版から作業中の版を始める）、`add_reason_for_update`（更新の理由を足す）、`release_issue`（作業中の版を発行する。0.12.0 以降） |
| s1000d-verify-mcp | **必須** | 0.6.1 | `verify_data_module`（書いた DM の検証）、`reconcile_dml`（DML との照合）、`check_references` |
| s1000d-brex-mcp | 任意 | 0.4.0 | `explain_brex`（プロジェクトの BREX の決まりの説明）、`lookup_value`（許可値） |
| s1000d-reader-mcp | 任意（`edit_data_module` の手順では必要） | 0.13.0 | `read_data_module`（CSDB にある DM の題名・版・参照先を確かめる。`includeLocation: true` で、`edit_data_module` に渡す場所の `location.path` を得る。読んだ本文を下書きに写して作り直すことには使わない） |
| s1000d-spec-mcp | 任意（未公開） | 0.1.0 | `get_section`（決まりや修正の候補が挙げる仕様書の章・Para を原文で確かめる）。無ければ章・Para の番号を写すだけにし、報告に「仕様書の原文は未確認（ツール未接続）」と書く |

writer か verify が未接続なら、作業は成立しない。次を伝えて停止する。

- `/plugin install s1000d-writer-mcp@shuji-bonji` と `/plugin install s1000d-verify-mcp@shuji-bonji`
- または `npx @shuji-bonji/s1000d-writer-mcp` と `npx @shuji-bonji/s1000d-verify-mcp`
- XSD 検証には、利用者が s1000d.org から入手した配布物の展開先を `S1000D_SPEC_DIR` に指定する必要がある（Claude Desktop の plugin では環境変数が渡らないので `~/.config/s1000d-stack/config.json` の `specDir` に書く）
- 出力先の CSDB は起動時の設定（`S1000D_CSDB_DIR`、または設定ファイルの `csdbDirs`）だけで決まる。CSDB の外の材料（下書きの JSON・素材など）を読ませるなら、入力の置き場所（`S1000D_INPUT_DIRS`、または設定ファイルの `inputDirs`。読むだけ）も設定する。書いたら MCP を起動し直す。ツールの引数で `csdbDirs` は渡せない（writer 0.21.0・verify 0.20.0・reader 0.26.0・brex 0.15.0 以降。渡すと `argument-removed`）。`path` は、絶対パスか、入力の置き場所・CSDB を基準にした相対パスで渡す。どちらの外は `outside-locations` で断られる。設定の外を読ませるための別の道は探さず、利用者に設定を頼む

## 手順

### Phase 0 — 材料と出力先の確認

次を利用者に確かめる。推測で埋めない。

| 項目 | 確かめること |
|---|---|
| 材料 | 文章、メモ、箇条書き、以前に作った下書きのいずれか。**CSDB にある DM の XML は材料にしない**（下の「CSDB にある DM を直したいと頼まれたとき」） |
| 新規か、材料を直して版を上げるか | 版を上げるなら、対象の DMC と、版の上げ方（`issuePolicy`: 発行番号を上げる / 作業中番号を上げる / 据え置き）。元の材料（文章か下書き）が利用者の手元にあることも確かめる |
| 出力先の CSDB（設定の `csdbDirs` / `S1000D_CSDB_DIR`） | 1 件目が書き込み先。**設定されていないと、参照を解決できず、書き込みもできない**。引数では渡せないので、無ければ利用者に設定と MCP の起動し直しを頼む |
| 機密区分（`securityClassification`） | **必須。** 値は解釈されず、そのまま書かれる。利用者に聞く |
| 言語 | `languageIsoCode` と `countryIsoCode`（例: `ja` / `JP`） |
| 適用性の表示文（`applic.displayText`） | 省くと `input-error`（`path` は `/applic`。writer 0.1.x では XSD の検証で落ちる）。全製品に当てはまるなら「すべて」など、利用者の言葉で |
| S1000D の版（`issue`） | 新しく作る DM の S1000D の版。利用者が指定したときだけ渡す。省くと、利用者の設定の版、設定が無ければ Issue 7（下の「作る DM の S1000D の版」） |

#### 作る DM の S1000D の版（`issue`）

新しく作る DM・PM の S1000D の版（Issue 7、4.2 など）は、プロジェクトが決める。**Skill は決めない。**（s1000d-writer-mcp 0.15.0 以降）

1. 利用者が版を指定したときだけ、`issue` に渡す（`"4.2"`。パッチの版は英字まで書く: `"4.1.A"`）
2. 指定が無ければ `issue` を省く。省くと、利用者の設定（環境変数 `S1000D_DEFAULT_ISSUE`、または設定ファイル `~/.config/s1000d-stack/config.json` の `defaultIssue`）の版で作られる。設定も無ければ Issue 7 になる
3. 出力先の CSDB に DM が既にあるときは、reader の `list_data_modules` の `issue`（DM ごとの S1000D の版）を見る。`build_data_module` の前に、CSDB にある版と、これから作る版（利用者の指定。無ければ設定か Issue 7）を利用者に伝え、その版でよいかを確かめる。CSDB の版に合わせて `issue` を勝手に渡さない。CSDB には版の違う DM が同居でき、どの版で作るかはプロジェクトの決定である
4. 応答の `_notes` の `issue:` で始まる文に、作った版と、それが引数・設定・組み込みの既定のどれで決まったかが書いてある。報告にその版を書く。設定の誤り（`"defaultIssue" … it is ignored`）が `_notes` にあれば、設定した版ではなく Issue 7 で作られているので、利用者に伝えて止まる
5. 設定は利用者のもの。Skill は設定ファイルや環境変数を書き換えない。既にある DM を別の版に書き換えることもしない（その操作は無い）

`input-error` の `detail` の末尾に `This was to be built for S1000D Issue …` とあるときは、設定の版に置けないものを下書きが含んでいる。下書きのその箇所を直すか、別の版で作るかを利用者に聞く。

#### CSDB にある DM を直したいと頼まれたとき

「この DM を書き直して」と頼まれたら、何をしたいのかを先に確かめる。**CSDB にある DM を reader で読み、その木を下書きに写して `build_data_module` で作り直すことはしない。** 下書きから組み立てると DM の全体が作り直され、次の 2 つが新しい版から無くなるため。

- reader が応答に入れていない要素・属性（`content.notReadElements` に数えられるものと、応答に現れない属性）
- reader は読めるが、下書きに書く形が無い構造（下書きに書けるのは S1000D の一部。書ける節点は [references/kinds.md](references/kinds.md)）

| 頼まれたこと | 行うこと |
|---|---|
| 検証で見つかった問題（XSD・BREX・参照）を直す | `apply_fixes` に DM の `path` を渡す（Phase 6 と同じ）。元の XML を保ったまま、その場所だけが変わる |
| 別の言語に訳す | この Skill では行わない。`s1000d-translate`（元の XML を保ったまま文だけを差し替える）を案内する |
| 元の材料（文章か下書き）を直して、同じ DMC の次の版を作る | この Skill で行う。材料から下書きを作り直し、台帳（Phase 3）を渡して同じ DMC にする。**CSDB の DM に、材料に無い変更（人が XML に足した内容など）があれば、新しい版には入らない。** 書く前に利用者に確かめる |
| 手順・段落・警告（注意・注記）・リストの項目を、足す・取り除く・移す。元の材料は無い | `edit_data_module` で行う。手順は [references/edit.md](references/edit.md)。元の XML を保ったまま、その場所だけが変わる。発行済みの版（`inWork` が `00`）は、そのままでは編集しない。作業中の版を始めて（`start_revision`）変更の印を付けるか、版を変えずに書き換えるか、やめるかを、利用者に選んでもらう。編集しただけでは発行しない（発行は次の行） |
| それ以外の構造の変更（表・図・前提条件の品目を足す、文を書き換える、節点を置き換える）。元の材料は無い | **この Skill では扱わない。** できないことと、上の理由（作り直すと元の内容が落ちる）を伝える |
| 作業中の版を発行する（`inWork` を `00` に戻し、発行番号を上げる）。発行日・品質保証の状態を書く | `release_issue` で行う（writer 0.12.0 以降）。手順は [references/edit.md](references/edit.md) の E8。発行日・品質保証の状態は利用者に聞き、自分で決めない。writer に `release_issue` が無いときは、発行できないと伝える。DM の削除と復帰、発行した後の DML とほかの DM・PM の参照の書き換えは扱わない |

### Phase 1 — 種類を決める

材料が説明（`descript`）・手順（`proced`）・プロセス（`process`）・故障探求（`fault`）のどれかを決める。**迷うときは利用者に聞く。** 使い分けと、種類ごとに置ける節点は [references/kinds.md](references/kinds.md)。

1 つの材料に複数の種類が混ざっているときは、DM を分けることを提案する（例: 概要は `descript`、作業は `proced`）。分けた DM は `dmRef` で結ぶ。

### Phase 2 — プロジェクトの決まりを読む

brex があれば、`explain_brex` で、利用者のプロジェクトの BREX を読み、書き手が守る決まり（使えない要素、許可値、機密区分など）を要約する。`brex` にはプロジェクトの BREX の DMC かファイルのパスを渡す（省略すると `S1000D_SPEC_DIR` の既定 BREX）。種類を絞るなら `context`（例: `proced`）を渡す。

- 要約は応答の内容だけから書く。BREX に無い決まりを足さない
- 機械で検査できない決まり（`nonContext`）は、書き手が守る項目として並べるだけで、守れているかの判定はしない
- brex が未接続なら、報告の BREX の項目に「未実施（ツール未接続）」と書く。書き込み後の検証（Phase 6）は、BREX があれば verify が行う

### Phase 3 — 採番の規則を決める

`allocation`（モデル識別コード、システム差異コード、SNS、**種類ごとの情報コード**、品目位置コード、CAGE コード）を利用者に聞く。

- **情報コードの既定は無い。** 省略は `input-error`（`/allocation/rules/infoCodeByKind/<種類>`）。意味はプロジェクトが決めるので、利用者が登録したコードを聞く
- 試作で見本の値を示すときは「試作用の値で意味を持たない。実納品では登録したコードを使う」と必ず添える
- **`brexDmRef`（従う BREX の DMC）**: 省くと、`S1000D_SPEC_DIR` にある、**作る S1000D の版の**既定 BREX が入る（writer 0.16.0 以降。版の違う配布物を並べて置いていても、作る版のものが選ばれる。別の版の既定 BREX は代わりに使われない）。**作る版の既定 BREX が見つからないときは、`brexDmRef` ごと省かれ、BREX は 1 層も照合されない**（`verification.brex.state` は `not-run`。writer 0.1.2 以降は `_notes` にも「BREX was not checked」と出る）。この状態を「BREX 合格」と書かない。プロジェクトの BREX があれば、その DMC を利用者に聞いて渡す
- 続きの作業なら、前回の応答の `ledger` を `allocation.ledger` に、`icnNext` を `allocation.icn.next` に渡す。**渡さないと、同じ `sourceId` でも分解コードが進んで別の DMC になる**。版を上げるときに DMC を変えたくなければ、台帳を渡す（保存先の例: `<プロジェクト>.ledger.json`。保存は利用者の確認の後）

### Phase 4 — 下書きを作る

材料から `DraftDataModule` の木を作る。書き方の要点と最小の例は [references/draft.md](references/draft.md)。

- 書くのは題名・段落・手順・警告・表・図・参照だけ。DMC・ICN・BREX の参照・版の細部は書かない
- **参照は `text` に埋め込まず `refs` に書く。** 機密区分は必須、`applic` は省かない
- 前提条件・事後条件は `requirements` 節点（手順の前後に 1 つずつ）
- 版を上げるときも、下書きは利用者の材料から作る。CSDB にある DM を reader で読んで下書きに写さない（Phase 0 の「CSDB にある DM を直したいと頼まれたとき」）
- 未確認の値（機密区分、適用性、企業コード）を埋めない

下書きを作ったら、**書く前に利用者に内容を見せて確認する**。木をそのまま見せず、題名・手順の番号と文・警告の位置が分かる形に直す。

### Phase 5 — 書かずに組み立てて検証する

`build_data_module` を `write: false` で呼ぶ（`draft`、`allocation`）。`includeXml` という引数は無い（XML は常に応答に付く。長いので、利用者に XML を貼って見せない）。

**`input-error`**（`error.code`）が返ったときは、何も書かれていない。`error.path` の箇所だけを直して呼び直す（読み方は [references/draft.md](references/draft.md)）。`path` が `/allocation/...` のときは、下書きではなく採番の規則の誤りなので、利用者に聞く。

応答の読み方:

| 項目 | 読むこと |
|---|---|
| `dmCode`、`fileName`、`issueInfo` | 付いた DMC、ファイル名、版 |
| `verification` | `schema` / `brex` / `references` の状態（下の書き方） |
| `appliedFixes[]` | 自動で直したもの（`confidence: exact`）。変更前後を報告に載せる |
| `fixes[]`、`byConfidence` | 残った修正 |
| `ledger`、`icnNext` | 次の呼び出しに渡す |
| `_notes` | 補った値（`issueDate`、企業コード、`preliminaryRqmts` の補いなど）と、作った S1000D の版（`issue:` で始まる文）。省かず確かめる |

検証状態の書き方（原則 5）:

| 応答 | 書くこと | 書いてはいけないこと |
|---|---|---|
| `schema.state: valid` | 「XSD の検証で違反なし」 | 「S1000D 準拠」 |
| `schema.state: schema-not-found` | 「XSD が見つからず、XSD 検証は行われていない」。`S1000D_SPEC_DIR` の設定を案内 | 「合格」「問題なし」 |
| `schema.state: schema-not-found` で、`schema.missingIssue` がある | 「この文書は S1000D Issue <needed> だが、置かれている XSD は Issue <found> だけで、XSD 検証は行われていない」。**作業を止め**、足りない版を伝える（下の「文書の版の XSD が無いとき」） | 「合格」「問題なし」。別の版の XSD で確かめたことにする書き方 |
| `brex.state: passed` | 「機械で検査できる BREX のルールで違反なし。`manualChecks` は人の確認が要る」 | 「BREX 準拠」 |
| `brex.state: incomplete` / `not-run` | 「BREX は未確認」 | 「合格」 |
| `brex.missingIssue` がある（`brex.state` は `incomplete`） | 「この文書は S1000D Issue <needed> だが、BREX の連鎖は Issue <found> の既定 BREX（`brex.mismatchedDefaultBrex`）につながっていて、既定 BREX には照合されていない」。利用者に伝える（下の「既定 BREX に照合していないとき」） | 「BREX は合格」「既定 BREX に通った」 |
| `brex.layerIssues[]` に `newerIssue`・`requestedNotFound`・`inWork` のどれかがある（`brex.state` は `passed` でもあり得る） | 「発行番号 <used> の BREX に照合した」と、当てはまる事実（下の「照合した BREX の発行番号」） | 「最新の BREX に合格」 |
| `brex.defaultBrexReached` が `false`（`brex.state` は `passed` でもあり得る） | 「連鎖の <layers> 層に照合した。連鎖は S1000D の既定 BREX に届いておらず、既定 BREX の決まりには照合していない」 | 「既定 BREX に照合して違反なし」 |
| `references.state: unresolved` | 内訳を確かめて書く（次の注意） | 一括で「参照切れ」「問題なし」 |

> [!NOTE]
> 仕様書の章への `dmRef`（モデル識別コード `S1000D`。既定 BREX への参照など）は、プロジェクトの CSDB に無いのが通常で、誤りではない。`verification.references` に `specificationReferences`（件数）が付く版では、これは `unresolvedCount` に入らず、仕様書への参照だけが残っていても `references.state` は `resolved` になる。そのときは「参照はすべて解決。仕様書への参照 N 件は CSDB の外」と書く。`specificationReferences` が付かない古い版では、`references.state` が `unresolved` でも、原因が仕様書への参照だけのことがある。`fixes[]` が空で `omitted.specificationReferences` が `unresolvedCount` と同じなら、残りは仕様書への参照だけなので、「仕様書への参照のみ未解決」と書く。内訳に迷ったら verify の `check_references` で確かめる。CSDB が設定されていないと、参照を探す先が無いという `none` の修正が 1 件付く。

#### 文書の版の XSD が無いとき（`schema.missingIssue`）

`verification.schema.missingIssue`（例: `{ "needed": "4.0", "found": ["7"] }`）は、文書の版（`needed`）の XSD が無く、XSD 検証を行っていないことを表す（s1000d-writer-mcp 0.14.0・s1000d-verify-mcp 0.13.0・s1000d-reader-mcp 0.19.0 以降）。Issue 4.0 の文書が Issue 7 の XSD に通っても、Issue 4.0 に沿っていることは分からないので、MCP は別の版の XSD では検証しない。s1000d-writer-mcp は、このとき `write: true` でも書かない（`writeSkipped.reason` が `schema-issue-mismatch`。`allowInvalid: true` でも書かない）。

1. **作業を止める。** 書き込み（`write: true`）や次の DM に進まない。`allowInvalid: true` を渡したり、verify の `validate_schema` の `issue` に別の版を渡したりして、通ったことにしない
2. 利用者に、文書の版（`needed`）、見つかった XSD の版（`found`）、足りない版を伝える。応答の `_notes` の先頭の文に、配布物を置くまでの操作がある。そのまま伝える: [S1000D Downloads](https://users.s1000d.org/) で `needed` の版の配布物を入手する → 「XML Schema Package」の zip を `S1000D_SPEC_DIR` の下に展開する（複数の版を並べて置ける） → verify の `list_schemas` で確かめる
3. 配布物は、この Skill では入手しない（利用条件により再配布できない。入手するのは利用者）
4. 利用者が置いたら、verify の `list_schemas` で `needed` の版が一覧に出ることを確かめ、止めたところからやり直す
5. 利用者が「その版の XSD 無しで進める」と言ったときは、`write: false` で XML を返すところまでを行い、報告の XSD の欄に「未検証（Issue <needed> の XSD なし）」と書く。CSDB には書き込めない

`verification.schema.issueNotCompared`（`document` / `schema` / `both`）があるときは、文書の版と XSD の版を比べられないまま検証している。`valid` でも、使った XSD が文書の版のものかは確かめられていない。報告の XSD の欄にそう書き、文書の版を利用者に確かめる。

> [!NOTE]
> **`totals` や参照の状態を読むときの注意（spec モード: 配布物の既定 BREX を使うとき）。** 既定 BREX は仕様書の配布物（`S1000D_SPEC_DIR`）の中にあり、CSDB のフォルダーには無い。CSDB に書き込み先だけを設定していると、`brexDmRef` が指す既定 BREX への参照が未解決として数えられることがある（core 0.8.1 以降、つまり verify 0.6.1 では、BREX の工程でたどれた層は解決済みになる）。逆に、CSDB の設定に既定 BREX のフォルダーまで入れると、既定 BREX 自身の DM も検証の対象に入り、`totals` の件数に加わる。自分が作った DM の件数と合わせるときは、`results[]` の `path` で分けて数える。

#### 既定 BREX に照合していないとき（`brex.missingIssue`・`brex.defaultBrexReached`）

s1000d-writer-mcp 0.16.0・s1000d-verify-mcp 0.15.0・s1000d-reader-mcp 0.21.0 以降は、既定 BREX を文書の S1000D の版に合わせて扱う。既定 BREX は、その版の仕様書の決まりを書いたもので、版ごとに DMC が違う（Issue 7 は `S1000D-J-04-10-0301-00A-022A-D`、Issue 4.2 は `S1000D-F-…`）。

- **`brex.missingIssue` があるとき**（例: `{ "needed": "4.2", "found": ["7"] }`）: 文書か、連鎖の中の BREX が、文書と違う版の既定 BREX を `brexDmRef` で指している。MCP は、その既定 BREX には照合しない（違う版の決まりに通っても、文書の版の決まりに沿っていることは分からない）。`brex.state` は `incomplete` になる。利用者に、文書の版（`needed`）、連鎖がつながっていた既定 BREX（`brex.mismatchedDefaultBrex`）とその版（`found`）を伝える。**どの BREX に従うかはプロジェクトの決定なので、`brexDmRef` を勝手に書き換えない。** 版は、パッチを外した元の版で比べられている（`4.1` の文書と、`S1000D_4-1-A` を宣言する既定 BREX は同じ版）
- **`brex.defaultBrexReached` が `false` のとき**: 照合した層の中に、S1000D の既定 BREX が無い。連鎖が、自分自身を参照する自作の BREX で終わっている場合などである。`brex.state` は `passed` のままのことがある。報告には「連鎖の層に照合した。既定 BREX の決まりには照合していない」と書く。`_notes` にも同じ内容の文がある
- BREX の `incomplete` は、書き込みを止めない（書き込みの条件は XSD の結果）。書く前に、上の内容を利用者に伝えて確かめる

#### 照合した BREX の発行番号（`brex.layerIssues`）と、`brexDmRef` の無い文書（`brex.noBrexDmRef`）

s1000d-writer-mcp 0.17.0・s1000d-verify-mcp 0.16.0・s1000d-reader-mcp 0.22.0 以降は、`brexDmRef` に発行番号（`issueInfo`）が書かれていれば、その発行番号の BREX に照合する。ここでの発行番号は、BREX のデータモジュール自身の版（`004-00` の形）で、S1000D の Issue とは別のものである。

`verification.brex.layerIssues[]` に、照合した層ごとの BREX の DMC（`brex`）、`brexDmRef` が指した発行番号（`requested`）、照合に使った発行番号（`used`）が入る。**報告の「照合した BREX」の欄に、層ごとに DMC と `used` をいつも書く。** 次の 3 つは `brex.state` に出ない（`passed` のままのことがある）。当てはまる層があれば、同じ欄に必ず書く。

| 応答（`layerIssues[]` の項目） | 報告に書くこと |
|---|---|
| `newerIssue` がある | 「発行番号 <used> の BREX に照合した。CSDB には、もっと新しい <newerIssue> がある。新しい版の決まりに沿っているかは確かめていない」 |
| `requestedNotFound` が `true` | 「`brexDmRef` は発行番号 <requested> を指しているが、その BREX は見つからず、<used> で照合した」 |
| `inWork` が `true` | 「作業中の版（<used>）の BREX に照合した。決まりは発行されておらず、変わり得る」 |

- どの BREX のどの発行番号に従うかはプロジェクトの決定なので、`brexDmRef` の書き換えを提案しない。事実を伝えるだけにする
- 照合した層のルールを `explain_brex`・`lookup_value` で読むときは、`brex` にその層の DMC、`brexIssue` に `used` を渡す（s1000d-brex-mcp 0.11.0 以降）。`brexIssue` を省くと、発行番号のいちばん大きい BREX が説明され、照合した BREX と違うことがある
- **`brex.state` が `not-run` で、`brex.noBrexDmRef` があるとき**（s1000d-writer-mcp 0.18.0・s1000d-verify-mcp 0.17.0・s1000d-reader-mcp 0.23.0 以降）: 文書に `brexDmRef` が無く、BREX に照合していない。`optional`（ICN メタデータファイル。XSD が `brexDmRef` の省略を認めている）と `not-in-schema`（S1000D Issue 4.0 系の、データモジュール以外の文書。XSD に `brexDmRef` を置く場所が無い）は、誤りではない。「BREX には照合していない（`brexDmRef` の無い ICN メタデータファイル）」のように書き、不備として挙げない。`missing` は、XSD が `brexDmRef` を求めている文書である。`verify_csdb` の `totals.brexRequestedIssueNotFound`・`brexNewerIssueAvailable`・`brexInWork` が 1 以上なら、その件数も報告に書く

### Phase 6 — 残った修正を片付ける

`fixes[]` の各項目を `confidence` で分ける。

| `confidence` | 意味 | 扱い |
|---|---|---|
| `exact` | 候補が 1 つで値も決まっている | サーバーが自動で適用済み（`appliedFixes[]`）。報告に載せるだけ |
| `several` | 候補が複数 | 各候補の `value`、`description`、`source` を示して、利用者に選んでもらう |
| `none` | 候補を決められない | `problem` と `note` をそのまま伝えて、利用者に聞く。値を作らない |

候補の `valueForm` が `range` / `pattern` のときは値ではなく**制約**。範囲や正規表現を示し、合う値を利用者が決める。

選んでもらった修正は `apply_fixes` で適用する。

- `selections[]` に、`fixes[]` の `location` と**候補 1 つ**（`action`、`target`、`value`。候補に `position` があればそれも）を写す。写し漏れがあると `candidate-not-offered` で断られる。`position` を受け取るのは writer 0.4.0 以降。0.3.1 までは、`position` が付いた候補（兄弟を前に足す候補）は適用できないので、利用者に伝える。候補の外の値や範囲に合わない値は `rejected[]` に理由付きで返る
- `apply_fixes` は**既存の文書**（`path` か `xml`）を受ける。まだ書いていない DM は、Phase 5 の応答の `xml` を渡す。書いた後なら `path` を渡す（`write: true` なら、その場で上書きされる）
- `action: "provide"` の候補は、文書ではなく製品の値（`product`）を与えるもの
- 適用後に再検証される。`verification` を読み直す

下書きの内容に直す問題（文の誤り、足りない節）は、修正の候補ではなく、Phase 4 に戻って下書きを直す。

### 仕様書の根拠を引く（Phase 2・6 の補助。s1000d-spec-mcp があるとき）

`explain_brex` のルールの説明や `fixes[].problem` に、仕様書の番地（`Chap 3.9.5.1, Para 2.1.2` の形）が書かれていることがある。s1000d-spec-mcp が接続されていれば、その番地の原文を `get_section` で読める。手順は [references/spec.md](references/spec.md)。要点だけ書く。

- 引くのは、利用者が決まりや修正の理由を尋ねたときと、候補を選んでもらうための説明にルールの文だけでは足りないときだけ。すべての項目については引かない
- `issue` には、作る DM の S1000D の版（`verification.target.issue`）を渡す。その版の仕様書が無いと断られたら、別の版で引き直さず、「未確認（Issue <版> の仕様書なし）」と書く
- 原文を読んでも、サーバーの判定を変えない。候補の外の値を選ばない
- 仕様書の文を、下書きの段落や手順に入れない。報告には、応答の `citation`（版・章・Para・ページ）だけを書く
- s1000d-spec-mcp は未公開で、無い環境のほうが多い。無ければこの手順を飛ばし、報告に「仕様書の原文は未確認（ツール未接続）」と書いて先へ進む。接続を求めて止まらない

### Phase 7 — 書き込む

1. 書き込み先（設定の CSDB の 1 件目）、ファイル名、版を利用者に示し、**確認を得る**
2. `build_data_module` を `write: true` で呼ぶ。`overwrite` は既定の `false` のまま。`write-conflict` が返ったら、同じ名前のファイルがあるので、上書きするか、版を上げるかを利用者に聞く
   - **版に注意する。** 下書きに `issueInfo` を決めていないと、CSDB に同じ DMC の DM が既にあるとき、版は `issuePolicy`（既定は発行番号を上げる）に従って進む。つまり同じ下書きを `write: true` でもう一度呼んでも `write-conflict` にはならず、次の版（`_002-00`）が書かれる。意図しない版が増えないように、版を決めてから呼ぶ（下書きに `issueInfo` を入れる）。呼び直しのときは、前の応答の `issueInfo` を下書きに渡す。同じ版を置き換えるのは、利用者が明示したときの `overwrite: true` だけ
3. XSD に違反する DM は書かれない（`schema-invalid`）。`allowInvalid: true` は、利用者が明示したときだけ。文書の版の XSD が無い DM も書かれない（`schema-issue-mismatch`。`allowInvalid: true` でも書けない）。Phase 5 の「文書の版の XSD が無いとき」に従う
4. 応答の `written`（書いたパス）を控える。`ledger` と `icnNext` の保存を提案する
5. 書いた DM を `verify_data_module`（`path`）で確かめる。結果を Phase 5 の書き方で報告する。書いた直後のファイルが verify・reader から見えるかは Phase 8 の注意を読む

### Phase 8 — DML との照合

verify の `reconcile_dml` を呼ぶ（`path` を省くと、CSDB にある DML と DDN をすべて照合する）。

- **書いた直後の DM が見えること。** verify 0.6.1・reader 0.7.1 以降は、サーバーを起動した後に書いたファイルも次の呼び出しから見える。それより古い版は、起動時に作った CSDB の索引を使い続けるので、書いた直後の DM・PM が見えない（見つからない、件数に入らない）ことがある。その場合は、該当の MCP（verify・reader）を起動し直してからやり直す。作った DM が `not-found` や `notListed` に出ない（そもそも見えない）ときは、DML のせいと決める前にこれを疑う
- 応答の `lists[]` が空なら、CSDB に DML が無い。「DML なし」と報告する
- 各 DML の `counts`（`found` / `issue-mismatch` / `not-found` / `not-checked`）と、`notListed`（CSDB にあるのに DML に載っていない DM・PM）を読む。**作った DM が `notListed` にあれば、DML に載っていない**
- `issue-mismatch` は、DML が指す版と CSDB の版が違う。`foundIssueInfo`（CSDB の最新の版）を添えて報告する
- **DML の作成・更新は writer にまだ無い。** 載っていなければ、利用者に伝える。DML に行を足す作業は、利用者のツールで行う
- `dmlType` などの値は解釈しない。応答の値をそのまま書く

### Phase 9 — Publish Report

[references/report.md](references/report.md) の雛形で報告する。複数の DM を続けて作ったときは、DM ごとに Phase 4〜8 を繰り返し、報告は 1 つにまとめる（`ledger` は DM ごとに更新して次へ渡す）。

## やらないこと

- XML を書く、または DMC・ICN・BREX の参照を自分で作ること
- 情報コード・機密区分・適用性を、利用者に聞かずに決めること
- 候補の外の値で修正すること
- `schema-not-found` と `not-run` を合格と書くこと
- `valid` と `passed` を「S1000D に準拠している」と書くこと
- BREX の決まりを、応答に無い内容で説明すること
- 仕様書の文を、下書き・DM・報告に写すこと（s1000d-spec-mcp で確かめた箇所は、`citation` だけを書く）。仕様書の原文を読んで、サーバーの判定を変えること
- DML を作る・更新する（writer にまだ無い）
- CSDB にある DM を reader で読み、その木を下書きに写して作り直すこと（元の内容が落ちる）
- 利用者が明示していないのに、発行済みの版を編集すること（`edit_data_module` の `allowReleasedIssue: true`）
- 利用者に聞かずに、作業中の版を始めること（`start_revision`）、`issueType`・更新の理由・`changeMark` を決めること
- 作業中の版を始めただけの DM を「発行した」「版を上げた」と報告すること（`start_revision` は発行番号を上げない）。利用者に聞かずに、発行すること（`release_issue`）、発行日・品質保証の状態を決めること。`marking` を渡していない編集を「変更の印を付けた」と報告すること
