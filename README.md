# AttrMacroReceipt｜Git属性の供給経路・マクロ変更点検票

[配布ZIPをダウンロード](./AttrMacroReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Gitの属性を変更すると、見た目が同じ値でも、その値を供給するルールやマクロが切り替わることがあります。逆に、マクロを無効にしただけで、配下の text / diff / merge などが一度に変わることがあります。あとから別の属性を編集すると意図しない影響が出るため、値だけの比較では足りない場合があります。

このツールは一時的な合成リポジトリに旧版・新版の属性設定を展開し、明示したパスと属性の組ごとに **実 git check-attr の四状態＋勝者のルール・マクロ経路** を比較します。選択セルを旧版へ戻し、他のセルの候補版経路まで保護する最小の許可済み編集を探索します。本物のリポジトリを開いたり、属性設定を直接適用したりしません。

## すぐ試す

Python 3.10+ の標準ライブラリと、インストール済み公式 Git。検証は CPython 3.12.16 / 3.13.5、Git 2.56.1 / 2.47.3（Linux）。追加パッケージ、ネットワーク、アカウント、課金不要。ZIP展開先でまだ存在しない出力名を使います。

    python attr_macro_receipt.py audit examples/01-macro-token-restore/old.tsv examples/01-macro-token-restore/candidate.tsv examples/01-macro-token-restore/queries.json examples/01-macro-token-restore/controls.json my-receipt.json

    python attr_macro_receipt.py apply examples/01-macro-token-restore/old.tsv examples/01-macro-token-restore/candidate.tsv examples/01-macro-token-restore/queries.json examples/01-macro-token-restore/controls.json my-receipt.json my-repaired.tsv

    python attr_macro_receipt.py consume my-repaired.tsv examples/01-macro-token-restore/queries.json my-observation.json

    python attr_macro_receipt.py render my-repaired.tsv my-preview

    python attr_macro_receipt.py undo my-repaired.tsv my-receipt.json my-restored.tsv

例01では pack マクロの text トークンだけを戻し、pack と diff の供給経路はそのままにします。render は新規フォルダーへ Git が実際に読める属性ファイルの確認版を生成します。既存の .git や .gitattributes に書き込みません。

ほかの例：
- 02/03: 上位の -pack が下位の pack とそのマクロ展開を遮断。text だけを戻そうとすると保護違反で HOLD、影響を受ける3セルすべてを戻す契約では READY。
- 04/05: !text による明示 unspecified と該当ルールなしの unspecified は同じ native 値ですが、経路復元では区別、値だけ復元なら編集不要。
- 06/09: info/attributes の上位優先、マクロ定義の上位優先。
- 10/11: ネストしたマクロと循環。先に決定した属性を上書きしない。
- 14〜17: ディレクトリ名だけのパターン、先頭 /、中間 **、末尾 / の違い。
- 20: 同値でも保護側の勝者経路が変わる修正は拒否。
- 21: 最小編集の解が2通り。
- 28/29: 同じルール行/トークン位置でも、途中マクロ名が変更されれば経路は別。値だけなら許容可能。
- 33: 1024状態、10編集全部が必要。

## 入力

プロファイルは UTF-8・タブ区切り、空行・# 注釈可。通常の .gitattributes をそのまま読み込むものではなく、安定IDと明示レイヤーを付したレビュー用設定です。

    macro	m	.	on	pack	text -diff
    rule	r	.	on	*.bin	pack
    rule	local	docs	on	*.bin	!text
    rule	top	@info	off	*.bin	text

各行の列は kind、安定行ID、base、on/off、パターンまたはマクロ名、スペース1個区切りの属性トークン1〜8個。kind=macro は base が .（ルート）または @info（合成info/attributes）だけで宣言可。通常 rule の base は .、@info、または docs/sub などの明示したディレクトリ。base 内の行順が Git 属性ファイルの実順序になります。off の行は属性ファイルへ出しません。旧・新版で同じ論理行には同じ行IDを付けます。別IDへの対応付けは推測しません。

属性トークンは attr（set）、-attr（unset）、!attr（unspecified を明示）、attr=val（文字列）。小文字ASCII属性名、識別子などの限定構文。文字列値に set/unset/unspecified を許すと native の出力と区別できないため、その文字列の明示指定を拒否します。builtin_ 属性は対象外。組込 binary マクロは Git の既定定義として扱います。二重宣言・明示マクロ用属性への unset/reset/value を限定範囲で検査します。

パターン：ASCIIの文字、数値、.、_、-、*、?、/。** は独立コンポーネントのみ。スラッシュのないパターンは各ファイルのbasename、スラッシュを含む/先頭 / はその属性レイヤーからの相対位置。単独名 docs や docs/ は docs 内のファイルを自動で対象にしません（docs/** は対象）。負のパターン、引用符、エスケープ、文字クラス、実ディレクトリの読み取り、シンボリックリンクは扱いません。問い合わせパスはASCIIの正規な相対ファイルパス。パスの存在は要求しません。

queries.json:

    {
      "attributes":["pack","text","diff"],
      "paths":[
        {"id":"p","path":"data/a.bin","restore":[{"attribute":"text","mode":"route"}]},
        {"id":"q","path":"other.txt","restore":[]}
      ]
    }

全 paths × attributes を検査。restore の mode=value は旧版の四状態と文字列値だけを要求、route はそれに供給経路まで要求。restore リストにない全セルは候補版の値と経路の両方を守ります。少なくとも1セル選択。レシート wanted は旧または候補の完全な観測情報で、value指定の場合は経路差を許容します。勝者の値・属性名・行ID・base・トークン番号・綴り、およびマクロ連鎖を示します。該当ルールなしは route=null、明示 !attr は routeあり。同じ値を供給する別経路を区別します。

controls.json:

    {"max_edits":1,"edits":[
      {"row":"m","cell":"token:1","to":"text"},
      {"row":"local","cell":"state","to":"off"}
    ]}

候補版の既存セルだけ。cell=state（on/off）、pattern（rule行のパターン）、token:1〜8（属性名を保持したset/unset/reset/value変更）。マクロ名そのものや行順、レイヤー、行追加/削除は編集できません。各セルに明示の変更先を1つ許可。全ての許可済み部分集合を調べ、成立する最小編集数を選びます。同数は候補TSV内の行・列・トークン順の増加索引列の辞書順。予算外/成立不能は HOLD。selected_compatible は選択セルを満たす状態数、protection_vetoes はそのうち非選択セルを変更する状態数、minimum_count は最小編集数の解の数。

## 出力・制約

- audit はJSONレシートのみ生成（READY=0、HOLD=3）。全探索状態の値について実 git check-attr -z --stdin が独自経路模型と一致することを要求します。Git のコマンド自身は経路を返さないため、経路は公開属性規則からの推定・独立オラクル照合済み。native が経路を直接証明したとは主張しません。値不一致・入力不正・範囲外・I/O等は2。
- apply は4入力から同じGitで全計画を再計算しレシートの完全バイト一致時のみ新規TSVを書き出す。変更セル以外（注釈、混在LF/CRLF、終端改行有無、他トークン）は保存。undo は出力SHA-256・元候補エスクロー・編集合法性・再パッチ一致を検証して別ファイルへ完全復元。
- consume は指定プロファイルを実Gitで観測。render は新規フォルダーの tree/.gitattributes と tree/配下のレイヤー、info-attributes.txt（ある場合）を正規化出力し、rendered.json にレイヤーとプロファイルSHA-256を記録。これは確認用生成物で、元の実リポジトリに自動適用しません。プロファイル注釈は Git ファイルへ出力しません。既存の出力は上書きしません。
- 最大32行、10レイヤー、各8属性トークン、16問い合わせ属性、24パス、10編集、1024状態、入力各128,000 B。Gitの各呼び出し20秒上限。合成一時repoに --template= で初期化し、index空、commitなし、ユーザー/システムGit設定や環境のGIT_*を参照しないよう隔離。core.attributesFile無し、core.ignorecase=false。check-attrのみで、差分、フィルタ、マージ、チェックアウト等のドライバーを実行しません。ファイルは手元の合成repoからのみ読み込み。
- 明示した限定パターン、レイヤー、問い合わせ属性・パスについてのみ検証。実リポジトリ、index/tree --source、システム/グローバル属性、外部フィルタ、実ファイル変換、GitHub、未知のパターン、文字コード・改行変換の実効結果、Windows/macOS/別Gitは対象外。既存のドライバー設定がある環境にrender出力をコピーすると実処理に影響するため、適用は利用者自身で確認。個人情報・認証・秘密・本番設定ではなく合成/非機密データで使用。レシートに設定と問い合わせが入ります。ハッシュは整合性照合で署名ではなく、途中中断をまたぐファイル作成の原子性は保証しません。

## 実測

183契約、462パス、1,474パス×属性、7,712状態、72,726状態×セル、Git各バージョンで7,895回の実check-attr・74,200セルの値を照合。独立経路オラクル一致。密なパターン2,592セル、マクロ512セルも実Gitと照合。146 READY/37 HOLD、32非ゼロ復元、544保護違反状態、43同値経路差、明示unspecified 66セル、マクロ連鎖87セル。実CLI40例、33 READY/7 HOLD、113回の実consume・502セル、33のrender出力を別の合成repoで直接Git消費（152セル）し全一致、33完全復元。詳細は METHODS.md、verification/*.json。実利用者需要は未検証。

MIT License。英語版 README.en.md。
