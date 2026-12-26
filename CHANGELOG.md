# Changelog

## 0.12.1 (2026-12-27)

### 変更

- **仕様書の引き方（`references/spec.md`）を、s1000d-spec-mcp 0.2.0 以降の応答に合わせました。** 0.2.0 以降は、章の最初のページの一覧に無い小見出し（`Chap 3.9.5.1, Para 2.1.1.2` のような番号）も番号で返し、見出しの無い番号には上位の Para を返します。応答の `requestedPara` があるときは、返ったのが頼んだ番号の Para ではないことを報告に書き、`citation` を頼んだ番号に書き換えません。`notInToc`・`tocTitle`・`tocNumber` の意味と、Issue 4.0 と 4.0.1 を別の版として扱うことも書きました。
- s1000d-spec-mcp 0.1.0 で `/para` の not-found が返ったときに、Para の一覧にある上位の Para を読むことを書きました。
- s1000d-spec-mcp は未公開のままで、任意です。最低版（0.1.0）と `dependencies` は変えていません。

## 0.12.0 (2026-12-26)

### 追加

- **決まりや修正の候補が挙げる仕様書の章・Para を、原文で確かめる手順を足しました**（任意。s1000d-spec-mcp 0.1.0 の `get_section` を使います）。手順は `references/spec.md` です。引くのは、利用者が決まりや修正の理由を尋ねたときと、候補を選んでもらうための説明にルールの文だけでは足りないときだけです。`issue` には作る DM の S1000D の版を渡し、その版の仕様書が無いときは別の版で代えません。仕様書の文は、下書き・DM・報告に写しません。報告には `citation`（版・章・Para・ページ）だけを書きます。原文を読んでも、サーバーの判定は変えません。
- Publish Report の「10. 任意の MCP」に、spec の行を足しました。
- s1000d-spec-mcp は未公開（npm に無い）です。接続されていない環境では、この手順を飛ばし、報告に「仕様書の原文は未確認（ツール未接続）」と書いて、DM の作成と検証を最後まで行います。必須の MCP（writer・verify）と `dependencies` は変えていません。
- 長い Para の読み方を `references/spec.md` に足しました。Para は下位の Para を含めて返るので、数万文字になることがあります（Issue 7 の Chap 3.9.5.1, Para 2.2 は約 48,000 文字）。最初の `get_section` は `limit: 3000` で呼び、`totalChars` が 8,000 を超えるときは、`search_spec` を章に絞って呼び、当たった `para` と `page` で読む範囲を決めます。報告には、`citation`（Para の先頭のページ）に、確かめた箇所のページを添えます。

## 0.11.0 (2026-12-12)

### 変更

- **CSDB・入力の置き場所・レポートの出力先を、起動時の設定として扱うように書き換えました。** s1000d-reader-mcp 0.26.0・s1000d-verify-mcp 0.20.0・s1000d-brex-mcp 0.15.0・s1000d-writer-mcp 0.21.0 で、ツールの引数 `csdbDirs` が廃止されました（渡すと `argument-removed`）。手順と例から `csdbDirs` の引数を取り除き、CSDB は `S1000D_CSDB_DIR`（設定ファイルの `csdbDirs`）、CSDB の外の材料は入力の置き場所 `S1000D_INPUT_DIRS`（設定ファイルの `inputDirs`。読むだけ）で設定し、MCP を起動し直すよう案内します。`path` は絶対パスか、入力の置き場所・CSDB を基準にした相対パスで渡します。設定の外は `outside-locations`、未設定は `locations-not-set` で断られます。設定の外を読ませる別の道は探さず、利用者に設定を頼みます。
- `edit_data_module`・`apply_fixes`・`add_reason_for_update` の `writeSkipped.reason` に `read-only-location`（`path` が入力の置き場所にあり、書き戻さない。writer 0.21.0 以降）が加わったことと、その扱いを書きました。

## 0.10.0 (2026-12-03)

### 追加

- **報告に「照合した BREX」の欄を足しました**（[shuji-bonji/s1000d-stack#40](https://github.com/shuji-bonji/s1000d-stack/issues/40)）。照合した層ごとに、BREX の DMC と、照合に使った発行番号（`verification.brex.layerIssues[]` の `used`）を、いつも書きます。`newerIssue`（もっと新しい版がある）・`requestedNotFound`（`brexDmRef` が指した版が無く、別の版で照合した）・`inWork`（作業中の版で照合した）は `brex.state` に出ないので、当てはまる層があれば必ず書きます。どの BREX のどの発行番号に従うかはプロジェクトの決定なので、`brexDmRef` の書き換えは提案しません。
- **照合した層のルールを `explain_brex` などで読むときに、`brexIssue` を渡すこと**（s1000d-brex-mcp 0.11.0 以降。[shuji-bonji/s1000d-stack#38](https://github.com/shuji-bonji/s1000d-stack/issues/38)）を書きました。
- **`brexDmRef` の無い文書の `not-run`（`verification.brex.noBrexDmRef`）の扱い**（[shuji-bonji/s1000d-stack#39](https://github.com/shuji-bonji/s1000d-stack/issues/39)）を書きました。`optional`（ICN メタデータファイル）と `not-in-schema`（S1000D Issue 4.0 系の、データモジュール以外の文書）は誤りではないので、不備として挙げません。

## 0.9.0 (2026-12-01)

### 追加

- **既定 BREX に照合していないとき（`verification.brex.missingIssue`・`verification.brex.defaultBrexReached`）の扱い。** s1000d-writer-mcp 0.16.0・s1000d-verify-mcp 0.15.0・s1000d-reader-mcp 0.21.0 以降は、文書と違う S1000D の版の既定 BREX には照合せず、`brex.state` を `incomplete` にして `brex.missingIssue` を返します（[shuji-bonji/s1000d-stack#34](https://github.com/shuji-bonji/s1000d-stack/issues/34)）。連鎖が既定 BREX に届かないときは、`brex.defaultBrexReached` が `false` になります。Skill は、どちらの場合も「BREX は合格」と書かず、利用者に伝えます。`brexDmRef` は書き換えません。
- `brexDmRef` を省いたときに入る既定 BREX が、作る S1000D の版のものになったこと（writer 0.16.0）を書きました。

## 0.8.0 (2026-12-01)

### 追加

- **新しく作る DM・PM の S1000D の版（`issue`）の扱い。** s1000d-writer-mcp 0.15.0 以降は、`issue` を省くと、利用者の設定（環境変数 `S1000D_DEFAULT_ISSUE`、設定ファイルの `defaultIssue`）の版で作り、設定が無ければ Issue 7 で作ります（[shuji-bonji/s1000d-stack#35](https://github.com/shuji-bonji/s1000d-stack/issues/35)）。Skill は版を決めません。利用者が指定したときだけ `issue` を渡し、出力先の CSDB にある DM の版と、これから作る版を利用者に確かめ、応答の `_notes` に書かれた版を報告に書きます。設定ファイルや環境変数は書き換えません。
- パッチの版は英字まで書くこと（`"4.1.A"`）を書きました（[shuji-bonji/s1000d-stack#36](https://github.com/shuji-bonji/s1000d-stack/issues/36)）。

## 0.7.0 (2026-11-30)

### 追加

- **文書の版の XSD が無いとき（`verification.schema.missingIssue`）の扱い。** s1000d-writer-mcp 0.14.0・s1000d-verify-mcp 0.13.0・s1000d-reader-mcp 0.19.0 以降は、文書の版と違う版の XSD しか無いときに、別の版の XSD では検証せず、`schema-not-found` と足りない版（例: `{ "needed": "4.0", "found": ["7"] }`）を返します（[shuji-bonji/s1000d-stack#33](https://github.com/shuji-bonji/s1000d-stack/issues/33)）。writer は `write: true` でも書きません（`writeSkipped.reason` が `schema-issue-mismatch`）。このとき作業を止め、文書の版・見つかった XSD の版・足りない版と、配布物を入手して `S1000D_SPEC_DIR` の下に置くまでの操作を利用者に伝えます。`allowInvalid` や別の版の指定で、通ったことにはしません。
- 報告の XSD の欄に、足りない版を書きます。`schema.issueNotCompared`（版を比べられないまま検証した）があるときも、そう書きます。

## 0.6.0 (2026-11-30)

### 追加

- **応答に `knownViolations[]` があるときの扱い（`references/edit.md`）。** s1000d-writer-mcp 0.13.0 以降は、断らずに行った操作の結果が、その DM の S1000D の版の決まりに違反すると分かっているときに、`knownViolations[]` を返します。書き込む前に利用者に伝え、報告に書きます（[shuji-bonji/s1000d-stack#31](https://github.com/shuji-bonji/s1000d-stack/issues/31)）。

### 変更

- 変更の印を付けられる `issueType` の説明を、DM の S1000D の版ごとに書き分けました（Issue 4.0〜4.2 では `changed`・`rinstate-changed` だけ。[shuji-bonji/s1000d-stack#30](https://github.com/shuji-bonji/s1000d-stack/issues/30)）。

## 0.5.0 (2026-11-30)

### 追加

- **作業中の版を発行する手順（`references/edit.md` の E8）。** s1000d-writer-mcp の `release_issue`（0.12.0 以降の見込み）を使います。発行日・品質保証の状態・`issueType` は利用者に聞き、Skill は決めません。発行の前に `verify_data_module` で確かめ、発行の後に `check_references` と `reconcile_dml` で、古い版を指す参照と DML とのずれを伝えます（[shuji-bonji/s1000d-stack#29](https://github.com/shuji-bonji/s1000d-stack/issues/29)）。
- 作業中の版を始めるとき（E1a）に、検証のやり直しが要るかを利用者に聞き、要るときは `start_revision` に `qualityAssurance: "unverified"` を渡します。

### 変更

- SKILL.md の「発行は、この Skill では扱わない」を、E8 への案内に直しました。「やらないこと」に、利用者に聞かずに発行すること、検証した事実を作ることを足しました。

## 0.4.3 (2026-11-24)

### 変更

- 報告の「使用ツール」に、MCP ごとに応答の最後の `_server` から `<name> <version>（core <core>）` を書き写すことにしました。MCP の応答に `_server` が付く版（hub の DECISIONS の D-38、Issue [shuji-bonji/s1000d-stack#12](https://github.com/shuji-bonji/s1000d-stack/issues/12)）に合わせた変更です。`_server` の無い応答は「版の項目なし（D-38 より前の版）」と書きます。版の解釈と、npm の公開版との比較はしません。

## 0.4.2 (2026-11-24)

### 変更

- Phase 5 の参照の状態の注意を書き直しました。s1000d-core 0.16.0 の修正で、`verification.references` に `specificationReferences` が付く版（s1000d-verify-mcp 0.9.0・s1000d-writer-mcp 0.7.0 以降）では、仕様書への `dmRef` だけが残っても `references.state` が `resolved` になります。その版での書き方と、付かない古い版での読み替え（`fixes[]` が空で `omitted.specificationReferences` が `unresolvedCount` と同じ）の両方を書きました。

## 0.4.1 (2026-11-21)

0.4.0 の改版の手順を、plugin 版の MCP で 1 件通して分かった、手順の足りない点を直しました（手順の文だけの変更です）。

### 修正

- **SKILL.md の「CSDB にある DM を直したいと頼まれたとき」の表の最後の行が、0.3.x のままでした。** 「版を上げて変更の印を付ける操作は、writer にまだ無い」と書いていて、作業中の版を始めて変更の印を付ける行と食い違っていました。扱わないのは発行（発行番号を上げること）だけ、と書き直しました。
- **`references/edit.md` の E1 で、`issueType` が `deleted` の版を先に見分けるようにしました。** これまでは `inWork` しか見ないので、版の扱いと `issueType` を聞いた後に、`start_revision` が `deleted-issue` で断っていました。
- **場所を得るための読み取りは、`section` を `content` か `all` にすると書きました（E1・E1a・E2）。** `section: "outline"` では、手順の節点に `textLocations` が付きません。
- **種類が変わる置き換え（手順を注記にする、など）の書き方を足しました（E3）。** 元の節点の隣に置けないときは、並びの順に合う場所への insert にします。
- **利用者に聞く項目を、まとめて聞いてよい組に分けて書きました（「利用者に聞く項目のまとめ方」）。** 書き込みの確認は、書かずに呼んだ結果を見せた後にだけ聞きます。確認の後に編集・文・値を変えたら、書かずに呼び直します。
- `edit_data_module` と `add_reason_for_update` は `path` のファイルを上書きするので、`overwrite` を付けないと書きました（E6）。

## 0.4.0 (2026-11-18)

発行済みのデータモジュールを、S1000D の版の決まりに沿って直す手順を足しました。

### 追加

- **`references/edit.md` の E1 を分けました。** 発行済みの版（`inWork` が `00`）のときは、「作業中の版を始めて、決まりに沿って直す」「版を変えずに書き換える」「やめる」の 3 つから、利用者に選んでもらいます。
- **E1a（作業中の版を始める）を足しました。** `start_revision` を使います。`issueType`（`changed`・`revised`・`status`）は利用者に聞き、Skill は選びません。作業中の版は新しいファイルとして書かれ、発行済みの版のファイルは変わりません。
- **変更の印を付ける手順を足しました（E3 の「変更の印」）。** 変更の種類（変更の印で示す変更か、編集上の変更か）を利用者に聞きます。印で示す変更は、`edit_data_module` の `marking` で付けます。その理由による最初の編集は `marking.reason`、2 回目からは `marking.reasonRefId` です。
- **E7（変更の印を付けない変更の理由を足す）を足しました。** `add_reason_for_update` を使います。編集上の変更（`urt01`）と、`issueType` が `revised`・`status` の版の理由に使います。
- 前提 MCP の s1000d-writer-mcp の最低版を 0.6.0 に上げました。

### 行わないこと

- 発行（`inWork` を `00` に戻し、発行番号を上げる）と、発行日・品質保証の状態の更新は行いません。報告に、発行していないことを書きます。

## 0.3.2 (2026-11-18)

s1000d-reader-mcp 0.13.0 の応答に合わせました。

### 変更

- **`edit_data_module` の手順（`references/edit.md` の E2）で、手順の段落だけを取り除く・移すことができるようにしました。** reader 0.13.0 は、`includeLocation: true` のとき、手順の節点に `textLocations[]`（`text` にまとめた段落ごとの場所）を返します。0.3.1 では、この段落は場所を得られないので「できないと伝える」と書いていました。
- 手順の `text` は、最初の段落だけではなく、直下の子を持たない段落をすべてつないだ文であることを書きました。
- リストの項目は、項目そのものを対象にすると書きました。
- 前提 MCP の s1000d-reader-mcp の最低版を 0.13.0 に上げました。

## 0.3.1 (2026-11-17)

### 修正

- **`edit_data_module` の手順で、場所（`location.path`）を得る方法が誤っていました。** s1000d-reader-mcp の `read_data_module` は、0.11.1 までは応答に `location` を入れていませんでした。reader 0.12.0 で足した `includeLocation: true` を渡すように、`references/edit.md` の E1・E2 を直しました。前提 MCP の s1000d-reader-mcp の最低版を 0.12.0 に上げました。
- 親の節点の `text` として返る段落（手順の最初の段落など）は `location` を持たないので、取り除く・移すことができないと書きました。

## 0.3.0 (2026-11-17)

### 追加（手順が増えます）

- **CSDB にあるデータモジュールに、節点を足す・取り除く・移す手順を足しました**（`references/edit.md`）。s1000d-writer-mcp の `edit_data_module` を使い、元の XML の編集した範囲だけを書き換えます。対象は手順・説明のデータモジュールの、手順・段落・警告（注意・注記）・リストの項目です。
  - 場所は、s1000d-reader-mcp の `read_data_module` が返す `location.path` を写します。path と `id` を自分で作りません。
  - **版と変更の印は変わりません。** 発行済みの版（`inWork` が `00`）は、利用者が「版を変えずに書き換えてよい」と明示したときだけ、`allowReleasedIssue: true` で編集します。
  - 編集で XSD のエラーが増えたとき（`newSchemaErrors[]`）は、位置か編集を変えて、元の文書に対して呼び直します。`apply_fixes` には渡しません。
  - 取り除いた `id` をほかのデータモジュール・PM が指しているとき（`referencedFromOtherObjects[]`）は書き込まれないので、利用者に聞きます。
- Phase 0 の「CSDB にある DM を直したいと頼まれたとき」の表を、上の手順に合わせて分け直しました。表・図・品目の変更、文の書き換え、発行済みの DM の改版（版を上げて変更の印を付ける）は、引き続き扱いません。

### 変更

- 前提 MCP の s1000d-writer-mcp の最低版を 0.5.1 に上げました（`edit_data_module` と、その `includeXml`・呼び直しの注記が要るため）。

## 0.2.0 (2026-11-17)

### 変更（手順が変わります）

- **CSDB にあるデータモジュールを reader で読み、その木を下書きに写して作り直す手順をやめました。** 下書きから組み立てると DM の全体が作り直され、reader が応答に入れていない要素・属性と、下書きに書く形が無い構造が、新しい版から無くなるためです（s1000d-stack の DECISIONS D-31）。s1000d-core 0.12.0 では、reader が読めても下書きに書けない構造（故障の報告のまとまり、`dmLoop`、回路遮断器の一覧など）が増え、「reader の応答に `unknown` があれば伝える」という以前の注意では拾えなくなります。
  - Phase 0 に「CSDB にある DM を直したいと頼まれたとき」を足しました。検証の問題は `apply_fixes`、翻訳は `s1000d-translate`、元の材料を直して版を上げるのはこの Skill、構造を変える編集は扱わない、という使い分けです。
  - `references/draft.md` の「既存の DM を書き直すとき」を「CSDB にある DM を材料にしない」に書き換えました。XSD に合っているか・reader が読めているか・下書きに書けるか、の 3 つを分けて書いています。
  - reader-mcp の役割を、題名・版・参照先の確認に変えました。

### 修正

- Phase 6 に、候補に `position` があるときは `selections[]` にも写すことを書きました。`position` を受け取るのは s1000d-writer-mcp 0.4.0 以降で、0.3.1 まではその候補を適用できません。
- 前提 MCP の s1000d-writer-mcp の最低版を 0.4.0 に上げました。0.3.1 までは、条件付きで禁止する BREX ルールの違反に「この要素を取り除く」という候補を `exact` で返し、自動で適用することがありました（s1000d-core 0.12.0 で修正）。

## 0.1.2 (2026-11-06)

### 修正

- `applic` を省いたときの説明を、s1000d-writer-mcp 0.2.0 の動きに合わせました（組み立てずに `input-error`、`path` は `/applic`）。0.1.x の動き（組み立てて XSD の検証で落ちる）も併記しています（s1000d-writer-mcp#1）。

## 0.1.1 (2026-10-29)

hub の E2E テスト（`e2e/`）で見つかった、Skill の記述と MCP の挙動の食い違いを直しました。手順の骨組みは変えていません。

### 修正

- Phase 3（採番の規則）に `brexDmRef` を足しました。省くと既定 BREX が入ること、既定 BREX が見つからないときは `brexDmRef` ごと省かれ、BREX は照合されないこと。
- Phase 7 に、下書きに `issueInfo` を決めていないと、同じ下書きを `write: true` でもう一度呼んでも `write-conflict` にならず次の版（`_002-00`）が書かれることを書きました。版を決める、書き直しでは前の応答の版を渡す、という注意です。
- 前提 MCP の最低版を verify 0.6.1・reader 0.7.1 に上げました。Phase 8 に、書いた直後のファイルが見えること（0.6.1 / 0.7.1 以降）と、それより古い版では見えないことがあり、その場合は MCP を起動し直すことを書きました。
- Phase 5 に、spec モードで `totals` や参照の状態を読むときの注意を書きました（既定 BREX への参照が未解決として数えられることがあること、`verify_csdb` に既定 BREX のフォルダーまで渡すと既定 BREX 自身も件数に入ること）。

## 0.1.0 (未リリース)

- 初版。
