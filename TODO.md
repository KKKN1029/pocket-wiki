# Pocket Wiki — 今後の実装項目

更新日：2026-12-10

## 急変対応
- [ ] 鎮静・鎮痛：薬剤、適応別用量、投与経路、上限、モニタリング、注意事項（原典照合後に実装）。
- [ ] 挿管チューブ：年齢・体重に応じたサイズ、挿入深度の目安、カフの有無、確認方法。
- [ ] 呼吸器設定：換気モード、初期設定の考え方、VT、RR、PEEP、FiO2、吸気時間、酸素化・換気の評価。病態別に区別し、個別の推奨を自動確定しない。

## 輸液・混注計算
- [ ] 旧Excelの輸液製剤マスタ・糖混注・GIR・目標濃度逆算を復元する。製剤組成は最新版の電子添文を照合する。
- [ ] 生食、各種維持液・開始液、リンゲル液、ブドウ糖液などの製剤マスタを追加する。
- [ ] 糖だけでなくNa、K、Cl、Ca、Mg、P（リン）等の電解質の混注計算を実装する。電解質添加液も選択・入力可能にする。
- [ ] 基礎輸液量・各添加液の濃度と量・実際の最終容量・体重・投与速度を入力し、最終濃度、バッグ内総量、時間あたり投与量、体重あたり日量を計算する。
- [ ] mEqとmmolを区別し、多価イオン・リンの換算を明示する。未知の組成をゼロとして扱わない。混注適合性・投与経路・濃度・速度の安全性は別途評価し、未確認データから推奨投与量を決定しない。
- [ ] 目標電解質濃度から添加量を逆算（体積増加を考慮、必要な成分データが揃う場合のみ）。
- [ ] 製剤別出典、改訂日、照合日を記録し、算術テストと実機テストを行う。


### 濃度選択・組成表示の詳細
- [ ] NaCl添加液は濃度（% w/v）をプルダウンで選択し、任意濃度も入力可能にする。候補濃度は国内製品の電子添文を照合し、実在製剤と任意調製濃度を区別する。
- [ ] ブドウ糖液も濃度（% w/v）をプルダウンで選択し、任意濃度に対応する。包装容量と実際の添加量は別項目にする。
- [ ] 選択時に組成を表示：NaClはg/100mL、Na・ClそれぞれのmEq/LおよびmEq/mL、ブドウ糖はg/100mL・mg/mL。添加量入力後に各成分の添加総量と混注後の組成を自動計算する。
- [ ] NaClの算術換算はNaCl分子量58.44 g/molを使用。製品の表示濃度・電解質組成がある場合は製品値を優先し、丸め差を明示する。高張液の濃度選択を投与推奨として扱わない。

- [ ] 混注欄も基礎輸液と同様に、添加薬剤ごとに製剤・濃度（NaCl %、ブドウ糖 %、その他の電解質製剤濃度）を選択し、組成を自動表示する。各添加液の実添加量（mL）を入力し、複数行を追加・削除できるようにする。添加ごとのNa・K・Cl・Ca・Mg・P・糖量と、全添加液を含む混注後の総液量・最終濃度・投与速度に基づくGIRおよび電解質投与量を即時再計算する。基礎液を抜いて置換する場合と、そのまま加える場合を区別し、組成不明の成分は不明として表示する。

- [ ] 混注液の種類を拡充：NaCl、KCl、リン酸塩（Na/Kを含む製剤）、炭酸水素Na、Ca製剤、Mg製剤、ブドウ糖液、生食・注射用水等の溶解液、アミノ酸・脂肪乳剤等（用途・配合適否は別途確認）。各市販製剤の濃度・組成・包装は電子添文を照合して登録する。
- [ ] 混注欄に「登録薬剤を検索」「任意の薬剤・液体（容量のみ）」を設け、任意の薬剤名と実際の添加量 x mL を入力できるようにする。薬剤を溶解・希釈した場合は原液・溶解液・希釈液の二重計上を防ぎ、実添加量を一度だけ加算する。必要に応じ薬剤量 mg、濃度 mg/mL、溶解液の種類と既知の糖・電解質組成を入力可能とする。
- [ ] 容量のみの行では最終液量を計算に反映し、糖・電解質への寄与が未確認なら「組成不明」を表示。寄与ゼロを利用者が確認した場合のみゼロとして計算し、組成不明を含む結果は既知成分に限った参考値と明示する。混注適合性を自動で保証しない。脂肪乳剤等の別ルート投与は同一バッグの混注と区別する。

## 継続作業
- [ ] 収録薬剤を登録順に原典照合。実臨床の小児用量を尊重し、根拠と承認用量を区別する。

すべて未実装の作業項目。既存アプリのデータ・UI・端末保存はこの記録の追加では変更しない。

## 風邪処方セット（2026-12-15）
- [ ] 感冒セットに顆粒・散剤／シロップ／錠剤の3タブを追加。選択剤形のみ表示、ホクナリンテープは全タブ共通で最下段。年齢・体重を保持し月齢は1歳未満のみ。
- [ ] ムコダイン、ムコソルバン、アスベリン、メジコン、ザイザル（後発DS含む）、カロナール、ホクナリンテープを既存薬剤マスタから参照。メジコン単剤の散・錠は小児用量未確立のため自動計算しない。配合シロップは別薬剤として区別し、3か月〜7歳3〜8mL/日、8〜14歳9〜16mL/日、成人18〜24mL/日、分3〜4（通常量、絶対上限ではない）。出典 https://rctportal.mhlw.go.jp/drug?id=00057119&sub=001
- [ ] 鼻汁・去痰（ムコダイン：粘液に作用し、シアル酸・フコースの比率を正常化して鼻汁・痰の粘稠度を改善。ムコソルバン：気道粘膜に作用し、サーファクタント分泌・線毛運動を促進して排痰を促す。ルーチン併用不要）、鎮咳（アスベリンとメジコンは排他選択）、追加（アレルギー性鼻炎、発熱疼痛、気管支攣縮時のみ）に分類。初期選択なし。単純感冒のルーチン投与を推奨しない。
- [ ] 選択中薬剤一覧、剤形別の製剤量を大きく・1回量を小さく横並び表示。未照合の年齢・用量・最大量は計算しない。原典照合・動作試験後に公開。


## 2026-12-14 第1世代抗ヒスタミン薬レビュー（医師確認前・公開不可）
- [x] 代表製剤の電子添文照合：アリメジン、タベジール、アレルギン、ペリアクチン。ポララミンはPMDA本文取得済み、用量節の精査残り。
- [ ] 既存の体重別用量 0.2 / 0.05 / 0.2 / 0.15 / 0.25 mg/kg/日は参考書原本未確認。変更しない。
- [ ] 既存上限 10 / 2 / 24 / 8 / 12 mg/日は成人通常量由来の候補。国内絶対上限として扱わない。海外上限未確認。上限撤廃による過量を避け、医師承認まで計算変更保留。
- [ ] アレルギン・ペリアクチンは新生児・低出生体重児禁忌を本文確認。ポララミンも禁忌の本文精査を継続。doseAmountsは年齢未入力を検査するが、年齢範囲外を直接検査しないため、呼び出し側も含め検証する。低出生体重児は現在体重のみで判定不可。
- [ ] アリメジンは酒石酸塩0.5mg/mL、1歳未満の具体例なし。タベジールはクレマスチン0.1mg/mL（フマル酸塩0.134mg/mL）、1歳未満個別調整。ペリアクチンは塩酸塩無水物0.4mg/mL、2歳未満の具体例なし。全剤形・販売状況、参考書原本未確認。
- [ ] 次回：ポララミン本文・全剤形照合、年齢条件と上限区分の実装案・計算テスト。髄膜炎の未確認事項は別レビューで継続。

出典（2026-12-14閲覧）：[アリメジン](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00055072)、[タベジール](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530113_4419008Q1157_3_04)、[アレルギン](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00054833)、[ポララミン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/400186_4419002Q1095_2_04)、[ペリアクチン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/530169_4419005Q1072_2_05)。

### 2026-12-14 実装差分（レビューのみ）
- 5剤の既存用量・上限を維持し、成人通常量由来の暫定上限と注記。国内承認最大量・海外上限未確認。
- dl/d-クロルフェニラミン・シプロヘプタジンは ageMinMonths=1。月齢0の保守的除外案であり、低出生体重児は別途確認。
- doseAmounts に applicable の再確認を追加（ドキシサイクリン例外維持）。クレマスチン換算注記追加、参考書原本未確認。
- 構文検査・対象5剤の算術および年齢境界 19 件合格。全薬剤回帰・実機・全剤形原典照合未実施。医師確認前に公開不可。

### 2026-12-15 ポララミン追加原典照合
- [x] シロップ電子添文（2023年10月、第1版）第2・3・6・9.7節確認：0.4mg/mL、成人2mg/回・1〜4回/日、適宜増減。8mg/日は絶対上限ではない。低出生体重児・新生児禁忌、小児臨床試験なし。既存0.15mg/kg/日は原本未確認のまま。
- [x] 散1%・錠2mgのPMDA本文（2023年8月版）で成人用量・禁忌を照合。PMDA製品ページは2025年5月版を掲載しており最新版本文の差分は未確認。
- [x] DS 0.2%（2mg/g）はJAPIC由来KEGG本文で確認。JAPIC検索には注5mgも掲載、TR錠6mgは掲載なし。ただし販売中止の確証ではないため削除保留。注射は内服計算と別管理。
- [ ] 次の5剤候補：ヒドロキシジンパモ酸塩、メキタジン、アゼラスチン、オキサトミド、エピナスチン。先行5剤の全剤形・参考書原本・海外上限・全薬剤回帰は未完了。
- 今回は記録のみ。臨床データ・計算コード変更なし、構文・計算再テスト・実機未実施。

出典（2026-12-15閲覧）：[PMDAシロップ本文](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/400186_4419002Q1095_2_04)、[PMDA散・錠製品ページ](https://www.pmda.go.jp/PmdaSearch/rdDetail/iyaku/4419002B1033_2?user=1)、[散・錠本文](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400186_4419002B1033_2_05)、[DS本文](https://www.kegg.jp/medicus-bin/japic_med_product?id=00056358)、[JAPIC製品検索](https://iyakusearch.japic.or.jp/package_insert/result?medical=%E3%83%9D%E3%83%A9%E3%83%A9%E3%83%9F%E3%83%B3)。

### 2026-12-15 追加5剤レビュー（医師確認前）
- ヒドロキシジン：PMDA 2026年6月版の散・シロップ用量節を確認。散1gはパモ酸塩170.4mg（塩酸塩100mg相当）。皮膚科成人通常量85–128mg/日（パモ酸塩）、適宜増減あり。既存1.5mg/kg/日・128mg上限の根拠と塩換算は未確認。錠25mgは別製品アタラックス（塩酸塩）であり、Pの剤形一覧から分離する修正候補。禁忌は関連成分への過敏症、ポルフィリン症、妊娠。小児年齢・海外上限・全剤形本文未確認。換算誤りを避けるため医師確認まで自動換算の扱いを再検討。
- メキタジン：2026年4月版細粒の6mg/gと既存禁忌を確認。既存用量維持。絶対上限・全製剤販売状況は未確認。
- オキサトミド：サワイDS本文で20mg/g、0.5mg/kg/回×2、最高0.75mg/kg/回を確認。既存通常量と一致。60mg/日は成人参考上限のまま。VTRSシロップの2026年3月版掲載を確認、本文・販売状況は未確認。
- アゼラスチン、エピナスチン：既存の小児承認用量なしという登録を確認したのみ。今回の新規原典照合なし。
- 次回：ヒドロキシジン全剤形の成分換算と小児根拠を確認し、レビュー版で修正。残り2剤の原典照合も継続。今回は記録のみ、コード・用量変更なし、構文・計算・実機テスト未実施。

出典：[PMDA アタラックス-P散](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_1179019B1037_3_04)、[Pシロップ](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_1179019Q1030_3_04)、[Pカプセル・DS](https://www.pmda.go.jp/PmdaSearch/rdDetail/iyaku/1179019M1046_3?user=1)、[アタラックス錠](https://www.pmda.go.jp/PmdaSearch/rdDetail/iyaku/1179005F1053_3?user=1)、[ゼスラン細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/100898_4413004C2022_2_13)、[オキサトミドDS](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300119_4490005R1448_1_04)、[VTRSシロップ](https://www.pmda.go.jp/PmdaSearch/rdDetail/iyaku/4490005Q1051_1?user=1)。

### 2026-12-15 オキサトミド実装差分（医師確認前）
- [x] 小児用量の対象表示をDSからDS・シロップへ拡張。通常量・暫定成人上限・計算ロジックは変更なし。コミット 218a1a1c566eed1e6c1af8186befe59bc90cc92d。
- [x] [JAPIC掲載電子添文 第4版 2024年7月](https://pins.japic.or.jp/pdf/newPINS/00070342.pdf) 第2・3・4・6・9.7・14節確認。2mg/mL、通常0.5mg/kg/回、最高0.75mg/kg/回、分2。PMDA製品ページは2026年3月31日版掲載、最新版本文は未確認。
- [x] 対象JSON解析・独立算術チェック（5、10、20、40、60、70kg）合格。アプリ全体構文・実計算関数・実機は未検証。
- [ ] 次回：最新版本文確認、最高用量の独立表示と製剤換算、残り4剤の原典照合。医師確認前にmainへ反映しない。

### 2026-12-15 アレジオン錠レビュー差分
- [x] PMDA 2025年4月第2版の第2・3・6節に基づき、禁忌（成分過敏症の既往）と電子添文リンクを追加。コミット e4e5e220feb2b3acc713a12aa4ac386780c2943d。
- [x] 更新前後のbundle JSON解析、全薬剤pediatricDoses同一性確認。用量・計算コード変更なし。
- [ ] 全体JS構文・実計算関数・実機テスト未実施。成人絶対上限・海外上限未確認。旧DSデータは変更なし。
- [ ] 次回：ヒドロキシジン塩換算、メキタジン全剤形、オキサトミド最高用量表示。医師確認前にmainへ反映しない。

出典：[PMDA アレジオン錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/650168_4490014F1025_1_13)（2026-12-15閲覧）。

### 2026-12-15 メキタジン剤形レビュー
- [x] ゼスラン3剤形のPMDA 2026年4月第2版の組成・禁忌を確認。重複DS表記を除き、細粒6mg/g、シロップ0.3mg/mL、錠3mgに整理。錠への小児用量適用を承認する変更ではない。コミット 3a4a486e6c0ddf1800c4f3eebf9eed654f396a9a。
- [x] 細粒の適応別用量0.06/0.12mg/kg/回×2と既存値の一致を確認。既存上限6/12mg/日・計算コードは変更なし。対象JSON解析・小児用量同一性・独立換算6件合格。
- [ ] 錠の小児適用、1歳未満の扱い、国内絶対上限、海外上限、販売状況、全体JS・実計算関数・実機未確認。医師確認前にmainへ反映しない。
- 出典：[細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/100898_4413004C2022_2_13)、[シロップ](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/100898_4413004Q1058_1_07)、[錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/100898_4413004F1251_1_06)。

### 2026-12-15 ヒドロキシジン製剤レビュー
- [x] 5規格の塩酸塩相当量を明示、別製品の錠25mgを除外、禁忌・皮膚科適応・PMDA出典追加。コミット 0df3c86fcc565a74cc4a7f8b9edef065453911de。
- [x] 対象JSON解析、小児用量同一性、5規格の塩換算比の独立算術検査合格。
- [ ] 小児用量1.5mg/kg/日の塩基準・年齢・絶対上限未確認。既存数値維持、計算機能自体の停止は未実装。処方換算不可の注意を追加したが、医師確認前に公開不可。全体JS・実計算関数・実機未検証。
- [ ] 次回：塩基準未確定時の計算抑止をレビュー版で検証、オキサトミド最高量表示、アゼラスチン原典残項目。

### 2026-12-15 ヒドロキシジン計算抑止
- [x] doseAmounts の冒頭で hydroxyzine-pamoate-v5 の計算結果を null にする。既存用量・上限の数値は変更なし。コミット c57497831c32c4874db92ba949c3e2d6d9681d64。
- [x] インラインJS 2本の構文解析、対象IDの停止・別IDの通過を独立テスト。
- [ ] UIでの停止表示、実計算関数の回帰、実機未確認。小児塩基準・上限未確認。医師確認前に公開不可。
- [ ] 注射液は塩酸塩25/50mg/mLであり、内服パモ酸塩とは別管理が必要。[PMDA 注射液 2026年6月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_1179401A1026_4_04)。注射用量は未照合・未登録。
- [ ] 次回：オキサトミド最高量表示、アゼラスチン残項目、全体回帰。

### 2026-12-16 抗アレルギー薬5剤実装
- [x] オキサトミド：既照合のDS・シロップの体重当たり増量上限1.5mg/kg/日を独立行に追加。60mg/日は既存の成人通常量由来暫定上限として維持。錠の小児換算を除外。
- [x] メキタジン：細粒6mg/g、シロップ0.3mg/mLの明示的換算、錠の小児換算を除外。既存6/12mg上限は暫定表示。
- [x] ヒドロキシジン：塩基準未確認の計算保留を明示、製剤換算関数でも停止。128mgは暫定表示。
- [x] アゼラスチン：PMDA 2024年6月第2版の3・4・6・8節、製造元小児FAQ（2026年10月更新）照合。既存用量維持、服用時点と絶対上限なしを追記。https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/170033_4490004F1021_1_05
- [x] エピナスチン：既照合の成人通常量を絶対上限と区別する注記。
- [x] JS構文2本、既存用量実関数回帰1698件、対象関数24件合格。コード cb6220355ba8c004f273b99f7a8f5ab7bc29a558。
- [ ] 実機・全剤形販売状況、オキサトミド最新シロップ本文、ヒドロキシジン小児塩基準、海外上限・参考書原本未確認。医師確認前にmainへ反映しない。次回は残り抗アレルギー薬を確認。髄膜炎保留。

### 頻用抗アレルギー薬5剤（2026-12-16、レビューのみ）
- [x] ザイザル：年齢別通常量・成人最高10mg/日・DS 5mg/gと用時溶解・禁忌を再確認。数値変更なし。[DS電子添文](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00068581)
- [x] アレグラ：先発DSと錠の用量を維持、15歳以上を独立表示、DS用時懸濁と成分過敏症禁忌を追記。先発OD60mgを処方候補から除外。[錠](https://www.kegg.jp/medicus-bin/japic_med_product?id=00070823)、[DS厚労省](https://shinryohoshu.mhlw.go.jp/shinryohoshu/yakuzaiMenu/doYakuzaiInfoKobetsu%264490023R2035)、[販売中止案内](https://pro.campus.sanofi/dam/jcr%3A3e17659d-0f79-4ec3-b0be-c2de044963e9/allegra_od60.pdf)（2021年12月販売中止予定、2022年3月経過措置満了予定）。DS電子添文2024年5月版の取得テキストを確認、画像再取得はメンテナンスで不可。後発品の剤形別承認年齢・現行販売状況は未網羅。
- [x] アレロック：2〜6歳は顆粒のみ、錠・OD錠は7歳以上に制限。通常量維持、15歳以上独立表示。[錠](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00047452)、[顆粒](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00059790)。
- [x] クラリチン：国内承認は年齢別（体重別ではない）、15歳以上独立表示、通常量維持。レディタブは2026年9月14日販売中止告知あり、実際の終了日未確認なので削除保留。[錠](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00050410)、[中止告知](https://med.shionogi.co.jp/news/package/2026/260914_pdf0.html)。
- [x] デザレックス：12歳以上の5mg/日維持、15歳以上独立表示、錠の年齢制限とロラタジン過敏症禁忌追加。[第6版の禁忌](https://www.kyorin-pharm.co.jp/prodinfo/faq/details/003111/)。
- [x] 5剤の数値・分割を維持。ザイザル成人以外は通常量と絶対上限を区別し、未知の上限を設定しない。CSS・JS・HTML構造は完全不変（bundle内5剤のみ変更）。コード 722db8cdd4bcd0a4aacd0665d532b8ba5696f6e3。
- [x] JS構文2本、JSON解析、薬剤ID重複なし、その他薬剤・疾患同一性、17年齢境界で実関数の用量54ケース、剤形・表示54ケース合格。
- [ ] iPhone実機、全後発品販売状況、海外上限、レディタブの販売終了時期、アレグラDS最新版原本画像の再取得は未確認。医師確認前にmainへ反映しない。
- [ ] 次回：ルパタジン、ビラスチン、ベポタスチン、エバスチン、セチリジンの既照合状況を確認し、未完了部分を優先。髄膜炎は再開指示まで保留。

### 2026-12-16 頻用抗アレルギー薬追加5剤（医師確認前）
- [x] ルパフィン：12歳以上10mg/日・分1を維持、承認増量上限20mg/日を構造化、15歳以上を独立表示。成分過敏症禁忌・CYP3A4阻害薬等の注意を追記。[電子添文 2025年12月第3版](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00067165)、[製造元FAQ](https://medical.tanabe-pharma.com/di/qa/rpa/14284/)。
- [x] ビラノア：OD錠20mg追加、成分過敏症禁忌、腎機能・P糖蛋白阻害薬注意。成人通常量20mg/日空腹時、小児自動計算なしを維持。[PMDA OD錠2026年11月第4版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/400107_4490033F2024_1_04)。普通錠の最新改訂差分は未確認。
- [x] タリオン：7〜14歳・15歳以上を分離、20mg/日分2を維持、先発4規格の年齢制限と禁忌・腎機能注意を明示。成人20mg/日は通常量、絶対上限未設定。後発品小児適応は一律に断定せず個別確認。[電子添文2025年12月第2版](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00070675)。
- [x] エバステル：普通錠5mgの販売中止をメーカー情報で確認し除外。OD錠5/10mgと普通錠10mgは維持（PTP500錠包装のみの中止を剤形全体と混同しない）。成人通常量と絶対上限を区別。小児自動計算なし。[電子添文2025年1月第3版](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00071610)、[メーカー販売情報](https://sumitomo-pharma.jp/product/ebastel/)。
- [x] ジルテック：DS12.5mg/g、2〜6歳5mg/日、7〜14歳10mg/日、成人通常10mg/日・最大20mg/日を維持。5mg錠は7歳以上、10mg錠は15歳以上のみに制限。DS用時溶解を追記。[錠](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00056682)、[DS](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00056685)。
- [x] JS構文2本、実関数年齢別用量38件・剤形/表示18件合格。JSON・ID重複なし、5剤以外と疾患データ同一、bundle外のCSS/HTML/JS完全同一。コード 91b75d6acffdc64811e90b22f3d09b274f344dc2。
- [ ] 実機、後発品別適応・販売状況、海外用量/上限、普通錠ビラノア最新版差分は未確認。成人のみ承認薬を15歳で一律小児計算に追加しない。医師確認前にmainへ公開しない。
- [ ] 次回：抗アレルギー薬の未完了項目（配合薬・点眼点鼻・抗ロイコトリエン薬を含む）の一覧照合と既レビュー差分の確認。髄膜炎保留。

### 2026-12-17 既存の追加5剤実装の回収・検証
- [x] レビュー版 index.html blob 0625f55727265292fecf5dc5119a324c662329aa にザジテン、ディレグラ、モンテルカスト、オノン、アイピーディの実装が存在することを確認。重複実装しない。
- [x] 実関数14ケース（年齢境界、固定量、上限、剤形・分割表示）とインラインJS構文を再検証。
- [ ] ザジテン先発カプセルの経過措置期限2026年3月31日との情報あり。メーカー・厚労省の販売終了資料を確認してから削除判断。成人通常量は維持。[PMDA](https://www.pmda.go.jp/PmdaSearch/rdDetail/iyaku/4490003M1263_2) [経過措置情報](https://www.data-index.co.jp/medsearch/ethicaldrugs/searchresult/detail/?trk_toroku_code=4490003M1263)
- [ ] 乳児オノン・新生児アイピーディの計算保留は承認禁忌ではない。医師確認、実機、後発品販売状況、全体回帰未完了。次は未照合の第一世代5剤。髄膜炎保留。

### 2026-12-17 第一世代5剤の安全性修正
- [x] アリメジン：酒石酸塩の一般名・0.5mg/mLを明記。[PMDA 2026年3月第4版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/650037_4413003Q1037_3_03)
- [x] タベジール：シロップ1mL中フマル酸塩0.134mg、クレマスチン0.1mgを区別。[PMDA 2024年6月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530113_4419008Q1157_3_04)
- [x] 上記2剤、dlクロルフェニラミン、ポララミン、ペリアクチンの既存数値を維持し、上限を成人通常量由来暫定値と明示。参考書原本未入手のため5剤の自動計算を停止。既存の禁忌・月齢条件を維持。
- [x] JS構文2本、実関数の計算停止・表示15ケース合格。コード 51408d77add179094d90999930a5eea42c1bdb7d。CSS変更なし、main未公開。
- [ ] 参考書第5版原本の体重別用量・塩基準・上限確認後に計算再開を医師レビュー。全規格・TR錠・海外上限・実機・全体回帰未確認。次はクロモグリク酸等の未照合項目。髄膜炎保留。

### 2026-12-17 外用抗アレルギー薬
- [x] リザベン点眼：PMDA 2023年3月第1版とメーカー2025年6月FAQで通常量、禁忌、6歳未満試験なしを照合し反映。絶対上限未設定。
- [x] インタール吸入：2026年11月18日日本呼吸器学会供給情報へのリンク追加。用量変更なし。
- [x] 構文検査、固定用量の誤換算なし12ケース。CSS/JS不変。
- [ ] クロモグリク酸吸入・点眼・点鼻の現行剤形・原典用量・禁忌は未照合。次回製品別電子添文を取得して進める。実機未確認、main未公開、髄膜炎保留。

### 2026-12-17 クロモグリク酸3経路
- [x] 吸入液1% 20mg/2mL、分3〜4、緩解後分2〜3、禁忌・残液廃棄を照合。旧エアロゾル・カプセル等は現行原典未確認のため候補保留。[PMDA先発](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/780069_2259701G1063_2_05) [サワイ2023年12月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300119_2259701G1071_1_03)
- [x] 点眼2% 20mg/mL、1回1〜2滴分4、禁忌を照合。先発・UDは現行販売未確認のため候補保留。[杏林2026年11月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480209_1319717Q1367_3_03)
- [x] 点鼻トーワの2022年1月販売中止告知を確認し候補除外。旧製剤禁忌を追記。[メーカー](https://med.towayakuhin.co.jp/medical/product/fileloader.php?id=73682&t=4)
- [x] JS構文2本、実関数で固定用量の誤換算なし12件、bundle外同一。コード b2099b0ea1f7200d1219ca6c2b171afec91dee65。
- [ ] 現行点鼻製品の原典用量、全製品供給状況、旧剤形の販売終了日、実機・全体回帰未確認。点鼻既存用量は維持。次回は点鼻原典と抗アレルギー全体回帰。main未公開、髄膜炎保留。

### 2026-12-17 点鼻5剤レビュー
- [x] ザジテン0.05mg/噴霧、分4、全小児試験なし、眠気を明記。[PMDA 2024年7月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480866_1329705Q1298_2_06)
- [x] リボスチン0.025mg/噴霧、各鼻腔2噴霧分4、禁忌・振とう・腎機能注意。[PMDA 2020年5月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530263_1329708Q1038_2_03) 経過措置2027年3月31日までとの[厚労省2026年10月一覧](https://www.mhlw.go.jp/topics/2026/04/dl/tp20261014-01_05.pdf)を追記。
- [x] アラミスト120噴霧追加、2歳未満禁忌の誤記訂正、成人用量行追加（15歳境界はアプリ方針）、実際の禁忌追記。[PMDA 2025年10月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/340278_1329711Q1021_1_13)
- [x] ナゾネックス3〜11歳100μg/日、12歳以上200μg/日を維持、成人行分離、禁忌追記。[PMDA 2025年11月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/181615_1329710Q1027_2_06)
- [x] クロモグリク酸点鼻：杏林2.6mg/噴霧・分6・緩解後減量を確認。[2023年12月電子添文](https://clinicalsup.jp/jpoc/DrugInfoPdf/00067305.pdf) 現行供給未確認につき商品追加なし。
- [x] JS構文2本、実関数39行の年齢境界・固定用量誤換算なし、bundle外不変・他薬剤同一。コード 09efe9d084e92b2c80a35e8bb5bfd6a62c69a873。
- [ ] ザジテン禁忌節、全製品供給状況、実機・全体回帰未確認。点鼻の噴霧数自動換算は未実装。次回フルナーゼ等残り点鼻・点眼と全体回帰。main未公開、髄膜炎保留。

### 2026-12-17 点眼4剤・点鼻1剤（医師確認前）
- [x] アレジオン・LX：0.05%分4と0.1%分2を別の用量行に分離。12歳未満の試験未実施を禁忌と誤認するLXの年齢制限を除去し、必要性判断・副作用注意を明記。[0.05%](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300237_1319762Q1028_1_12) [LX](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300237_1319762Q2024_1_03) [メーカーFAQ](https://www.santen.co.jp/medical-channel/di/faq/DK003_faq.html)
- [x] パタノール：用量維持、低出生体重児・新生児・乳児の試験なし、成分過敏症禁忌を追記。[JAPIC](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00052232)
- [x] ザジテン点眼：用量維持、ケトチフェン0.5mg/mL（フマル酸塩0.69mg/mL）、禁忌・眠気を追記。[製造元電子添文](https://www.pro.novartis.com/sites/onecms_emeaspare5_com/files/2024-08/pi_zed_202212.pdf)
- [x] リボスチン点眼：用量維持、遊離塩基0.25mg/mLと塩酸塩0.27mg/mL、禁忌、幼児以下の試験なし、振とうを明記。[PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300237_1319746Q1029_3_02) 2024年3月掲載版の差分は未確認。
- [x] フルチカゾンプロピオン酸点鼻：先発フルナーゼ全規格は2026年3月31日薬価削除につき除外。杏林25μg小児用（両鼻腔100μg/日、最大200μg/日）とDSP 50μg成人用（200μg/日、最大400μg/日）を区別。5歳未満試験なし、15歳境界はアプリの成人区分。禁忌と成長観察、CYP3A4阻害注意を追記。[GSK通知](https://gskpro.com/content/dam/global/hcpportal/ja_JP/documents/news/PM-JP-COP-LTR-250005.pdf) [杏林小児用](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480209_1329707Q2099_1_06) [DSP成人用](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480115_1329707Q3257_1_01) [杏林供給](https://drugshortage.jp/drug/detail.php?drugid=417986)
- [x] JS構文2本、対象実関数の年齢・固定量・頻度・点眼/噴霧誤換算・表示・上限算術296件、他159剤の実関数差分回帰2344件合格。bundle外のHTML/CSS/JS、疾患その他データ完全同一。医師確認前のためmainは未変更。
- [ ] 実機、全後発品供給・販売状況、ザジテン点眼の小児年齢別安全性、リボスチン最新版差分は未確認。次回：エリックス、ケタス、アレギサール等の未照合点眼薬とリノコート等の点鼻薬、アレジオン眼瞼クリームの追加要否。髄膜炎は保留。

### 2026-12-17 ペミロラスト点眼レビュー
- [x] ペミラストン0.1%（1mg/mL）、1回1滴分2、朝夕、低出生体重児・新生児・乳児の試験なしを反映。独立した禁忌節・絶対上限記載なし。[PMDA 2023年3月](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530258_1319735Q1063_2_07)
- [x] アレギサール経過措置2027年3月31日を追記。[厚労省2026年12月4日](https://www.mhlw.go.jp/topics/2026/04/dl/tp20261204-01_05.pdf)
- [x] JS構文2本、実関数の固定用量・頻度・誤換算なし28ケース、他薬剤・bundle外同一。コード 673f94e6958fb457a2fcf33612c4ab3178f902d4。
- [ ] 商品別供給・他製品原典・実機未確認。次はケタス等。main未公開、髄膜炎保留。

### 2026-12-17 イブジラスト点眼レビュー（医師確認前）
- [x] ケタス点眼液0.01%（0.1mg/mL）、通常1回1〜2滴・分4、朝昼夕就寝前、成分過敏症禁忌を確認。小児を対象とした臨床試験なしと明記し「全年齢」を年齢別用量なしに修正。通常量は維持、独立した絶対上限は記載なし。他点眼薬との間隔5分以上を追記。[PMDA 2024年5月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/231099_1319741Q1050_3_02)
- [x] JS構文2本、実関数で年齢・体重変更時の固定滴数・頻度・誤換算防止・表示64件、他163剤の実用量関数差分回帰2392件合格。bundle外のHTML/CSS/JSおよびその他データ不変。コード 15444139e94bd6f302a717cf8ac00fae46fe7415。
- [ ] 現行供給状況・海外上限・実機は未確認。次回：エリックス、リノコート等の未照合品目。臨床変更はレビューのみ、main未公開。髄膜炎保留。

### 2026-12-17 アンレキサノクス点眼レビュー（医師確認前）
- [x] エリックス点眼液0.25%（1319725Q1035）は[厚労省2020年1月薬価資料](https://www.mhlw.go.jp/topics/2019/08/dl/tp20200122-01_03.pdf)で2020年3月31日経過措置期限、[2026年10月薬価資料](https://www.mhlw.go.jp/topics/2026/04/dl/tp20261014-01_03.pdf)で非掲載を確認。旧添文2018年3月第7版（保存PDF）で旧用量1回1〜2滴・分4、2.5mg/mL、成分過敏症禁忌、低出生体重児・新生児・乳児の安全性未確立、絶対上限の記載なしを確認。現行の処方候補外として旧ID・一般名・検索性を保持し、用量・剤形の候補を非表示。[旧添文](https://s3-ap-northeast-1.amazonaws.com/medley-medicine/prescriptionpdf/380086_1319725Q1035_1_05.pdf)
- [x] JS構文2本、実関数の候補・換算抑止・検索・詳細表示56件、他163剤の実用量関数差分回帰2392件合格。bundle外と他データ不変。コード 1b0d0f5b3cf98b63b2ea36bb8e1c3e80b4285fb0。
- [ ] メーカー個別販売終了通知、実機は未確認。次回：リノコート等の製品別原典照合。main未公開、髄膜炎保留。

### 2026-12-18 ベクロメタゾン点鼻レビュー（医師確認前）
- [x] リノコートパウダー25μg・カプセル50μgはPMDA電子添文削除情報（各2023年3月・2021年11月、経過措置満了）を確認し処方候補から除外。アルロイヤーはCEOへ、タウナスは杏林へ販売名変更。杏林の現行供給は未確認のため候補保留。
- [x] トーワ25μg粉末：両鼻腔100μg/日・分2、絶対上限記載なし、2027年5月在庫終了予定（販売終了扱いにしない）。サワイ・CEO・DSPの50μg液剤：小児200μg/日・分2、最大400μg/日、成人400μg/日・分4、最大800μg/日を電子添文で照合し別表示。5歳以下の臨床試験なしを禁忌と区別し、6歳未満は用量表示保留。15歳境界はアプリ方針。禁忌・成長観察を追記。
- [x] JS構文2本・実関数394チェック（年齢境界、体重不変、日量・分割、上限表示、誤換算なし）、他163剤・実関数差分回帰2072件合格。その他データ・bundle外HTML/CSS/JS不変。コード e4deee7448391380236d953499e5c7965f0bb09d。
- [ ] 杏林製剤の現行供給・最新版原典、後発品ごとの供給、海外上限、iPhone実機は未確認。次回：残り抗アレルギー薬（眼瞼クリームなど）の登録要否・未レビュー項目を確認し、その後は非髄膜炎抗菌薬へ。髄膜炎保留、main未公開。
- 原典：[トーワ 2022年10月第1版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480235_1329702R7034_1_05)、[サワイ 2024年3月第1版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300119_1329702R3195_1_02)、[CEO 2024年7月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/380999_1329702R3209_1_03)、[DSP 2022年4月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480115_1329702R3217_1_02)、[トーワ販売中止予定](https://med.towayakuhin.co.jp/medical/product/fileloader.php?id=81674&t=4)、[リノコートパウダー電子添文削除](https://www.info.pmda.go.jp/psearch/tenpulist.jsp?DATE=20230301)、[リノコートカプセル電子添文削除](https://www.info.pmda.go.jp/psearch/tenpulist.jsp?DATE=20211101)、[CEO販売名変更](https://www.ceolia.co.jp/wp-content/uploads/2020/09/product_news_20200902.pdf)、[タウナス販売名変更](https://www.med.kyorin-rmd.com/news/pdf/2021/210311taunus.pdf)。

### 2026-12-18 アレジオン眼瞼クリームの追加（医師確認前）
- [x] [PMDA電子添文 2025年2月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300237_1319762N1021_1_02) 第2・3・4・6・8・9.7・11・14・22節確認。0.5%（塩酸塩5mg/g）、2gチューブ、片眼約30mgのクリームを上下眼瞼に分1。12歳未満は試験なし（禁忌ではない）として個別判断表示。眼内投与不可、他眼局所剤の後に塗布、成分過敏症禁忌。絶対上限記載なし。
- [x] 点眼剤・内服とは別の外用薬IDで登録、既存薬剤のデータとHTML/CSS/JS不変。JS構文2本、対象実関数16チェック合格。コード 33df4d6424098689ff4fe2dbbc1d74c9fb7e7743。
- [ ] 未確認：iPhone実機、全量回帰、12歳未満の追加エビデンス。以後は個別変更に絞ったテストを実施。次は非髄膜炎抗菌薬の既存TODO・登録用量の原典照合を優先（点眼の非抗アレルギー薬は後続）。main未公開、髄膜炎保留。

### 2026-12-18 アジスロマイシン（医師確認前）
- [x] 小児用細粒・カプセル・成人錠の用量、力価、体重別概算をPMDA原文確認。小児10mg/kg/日・最大500mg・分1・3日間を維持、15歳以上は通常感染症の成人量500mg/日へ分離（年齢境界はアプリ方針）。小児用細粒100mg/g、成人錠250mgを年齢に応じた換算へ。カプセル100mgは15kg以上の添文概算表を注意事項に記載し、端数の自動換算は行わない。性感染症等の別用法は通常感染症と混同しない。
- [x] JS構文2本・対象実関数36チェック（14歳/15歳の境界、上限、細粒g・錠数・年齢未入力）合格。他データ・bundle外は未変更。コード b921ded250a43fa4a1be082bb302df83b413d66d。
- [ ] 年齢未入力時の自動換算は保留。最新版本文の改訂日表示差、カプセル供給、百日咳国内指針、全体回帰・実機未確認。次はセフポドキシム等の非髄膜炎抗菌薬の残りの項目を進める。髄膜炎保留、main未公開。
- 原典：[小児用細粒（PMDA）](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_6149004C1030_3_04)、[小児用カプセル（PMDA）](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_6149004M1027_3_04)、[成人錠（PMDA）](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_6149004F1028_3_03)。

### 2026-12-18 バナン（医師確認前）
- [x] 通常分2・分3と重症分3を独立表示し、製造元IFの成人用量由来上限200/400mg/日を適用。小児DSと15歳以上の成人錠を分離。禁忌・出典追加。コード def972e4b678459dc22adab4bfaa6c237d6b2299。
- [x] JS構文2本、実関数の用量・剤形・年齢未入力 20件合格。
- [ ] 実機・全体回帰・海外上限・新生児等の詳細は未確認。次はメイアクト、フロモックス。main未公開、髄膜炎保留。
- [PMDA DS](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/430574_6132011R1078_1_10)、[製造元IF](https://pins.japic.or.jp/pdf/medical_interview/IF00004498.pdf)。

### 2026-12-18 メイアクト（医師確認前）
- [x] 小児3mg/kg/回分3、6mg/kg/回への増量は肺炎・中耳炎・副鼻腔炎に限定表示。その他の適応は適宜増減。国内電子添文上限200mg/回・600mg/日を維持。禁忌、成人通常・重症行、年齢別剤形を追加。15歳境界はアプリ方針、成人嚥下困難時の細粒は注意記載のみ。
- [x] JS構文2本、実関数16行の用量・年齢・剤形・頻度確認。対象薬以外の文字列不変。コード 45e471d533aabf6ff28ec2156d51e281557fca2b。
- [ ] 成人錠最新版、海外上限、実機・全体回帰未確認。次はフロモックス。main未公開、髄膜炎保留。
- [PMDA 小児用細粒2026年6月第2版](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/780009_6132015C1103_1_12)

### 2026-12-18 フロモックス（医師確認前）
- [x] PMDA小児用細粒（2026年6月改訂）と成人錠（2026年1月第4版）の組成・用法・禁忌等を照合。小児通常3mg/kg/回・分3を9mg/kg/日表示へ変更。既存150mg/回（450mg/日）上限は成人難治例用量由来暫定値として維持し、小児承認絶対上限とは区別。成人通常300mg/日・難治450mg/日を独立行に分離。15歳はアプリ方針。新生児の自動換算は保留（試験なし、禁忌ではない）。
- [x] 小児細粒100mg/g、成人75mg錠・100mg錠を年齢別に分離し、成人錠は1回量が整数錠となる規格だけを自動換算。成分過敏症禁忌、カルニチン低下を来す先天性代謝異常時は投与不可、腎障害・細粒服用注意を追記。
- [x] JS構文2本、実関数の用量・年齢境界・製剤換算・表示・既存小児算術との一致、および他データ同一性を計62チェック合格。コード 4abf2d9208e91690703c49c18fa2103e7ac30e21。
- [ ] 小児絶対上限・海外上限、全体回帰、iPhone実機、現行供給状況は未確認。次は非髄膜炎抗菌薬の次項目。医師確認前にmainへ公開しない。髄膜炎保留。
- 原典：[PMDA 小児用細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/340018_6132016C1027_1_22)、[PMDA 錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/340018_6132016F1023_1_25)。

### 2026-12-18 頻用薬優先方針
- 使用頻度の低い薬剤の網羅的レビューは後回し。トミロン等は既存登録を維持し、必要時に再開。頻用薬と実用機能を優先する（ユーザー指示）。

### 2026-12-18 クラリス／クラリシッド（医師確認前）
- [x] クラリス小児用錠・DSと成人錠の2026年3月第6版を照合。国内一般感染症10〜15mg/kg/日・分2〜3・上限400mg/日、レジオネラ15mg/kg/日・同上限と既存数値の一致を確認。既存MAC用量は維持（1000mg/日は海外治療指針の上限で国内絶対上限ではない旨追記）。成人一般感染症400mg/日・分2を独立行とし、非結核性抗酸菌症800mg/日は別適応として記載のみ。15歳境界はアプリ方針。新生児は臨床試験なしのため自動換算保留（禁忌ではない）。
- [x] 小児錠50mg・DS100mg/g、成人錠200mgを年齢別に区別。CYP3A・P-gp相互作用、QT延長、肝腎機能、コルヒチン併用禁忌、DS調製と酸性飲料の注意を追記。錠数端数は個別確認。
- [x] JS構文2本、実関数75チェック（小児数値差分、年齢・表示・分割・剤形、その他データ同一性）合格。HTML/CSS/JS本体不変。コード 0fa3785ad32fb36d10bbedc4f7b3d28d6ddca3f0。
- [ ] クラリシッド全剤形・供給状況、全相互作用の登録、全体回帰、iPhone実機未確認。専門適応の詳細は後続必要時にレビュー。main未公開、髄膜炎保留。次は頻用抗菌薬の残項目を優先。
- 原典：[PMDA クラリス小児用錠・DS](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400059_6149003F1031_1_39)、[PMDA 成人錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400059_6149003F2038_1_38)、[クラリシッド小児用錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530213_6149003F1023_3_06)。

### 2026-12-18 ケフレックス／ラリキシン（医師確認前）
- [x] ケフレックスシロップ用細粒200の2026年10月第1版、ラリキシンDS10%・20%、ケフレックスカプセル250mg、ラリキシン錠250mg、L-ケフレックス小児用・500mg顆粒の原文を照合。小児細粒/DSの通常25〜50・重症50〜100mg/kg/日、分4、既存成人重症用量由来暫定2,000mg/日を維持。小児の独立した承認絶対上限とは区別。20kg以上の小児・成人の錠/カプセル通常1,000mg/日、重症2,000mg/日、分4を別行に追加。L小児用は分2を維持、500mg包の成人・20kg以上の用量は注記のみ。
- [x] 従来の計算停止を剤形区分が明示された行だけ解除。通常細粒/DSは濃度別のg換算、通常錠・カプセルは20kg以上で整数個の換算、L製剤は日量・分割のみ（原則SP包装のままのため包・g換算保留）。旧混在行は引き続き自動計算不可。15歳はアプリ方針、月齢0は個別判断として計算保留。禁忌・腎障害・L製剤の服薬注意を追記。
- [x] JS構文2本、実関数127チェック（用量、体重・年齢境界、剤形混同防止、分割表示、旧行停止、主要薬回帰、他データ同一性）合格。コード 9af3b39ce14cc717e94c70994d842e079759033b。
- [ ] 小児絶対上限・海外上限、供給状況の一次資料、全薬剤回帰、iPhone実機未確認。L製剤の包装換算は必要時に再検討。次は頻用抗菌薬。main未公開、髄膜炎保留。
- 原典：[ケフレックス細粒200](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132002R2032_2_01)、[カプセル](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132002M2183_3_03)、[ラリキシンDS](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400022_6132002R1168_2_05)、[錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400022_6132002F1080_2_06)、[L小児用](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132002E1034_3_02)、[L500mg包](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132002E2030_3_04)。

### 2026-12-18 ST合剤（バクタ／バクトラミン・医師確認前）
- [x] バクタ内服2026年6月第7版・バクトラミン内服第6版を照合。既存小児各適応の用量・上限は維持し、小児一般感染症の海外PCH参考上限およびPCP予防のNIH参考上限を国内承認絶対上限と区別。15歳以上の一般感染症・PCP治療・予防の承認成人量を別行に登録。15歳境界・2か月未満計算対象外はアプリ方針。
- [x] TMPを計算基準として、SMX＋TMP有効成分の総量をg/日及び分割量で表示。TMP mg/日・回を併記し、配合顆粒の製剤重量、錠・ミニ錠の数量と明確に区別。20kg小児一般感染症の例：成分合計0.96g/日、TMP160mg/日、顆粒2g/日。
- [x] バクトラミン注2026年6月第4版14.1・6節で希釈液は5%ブドウ糖液または生食、1アンプルあたり125mL（輸液制限75mL）、投与1〜2時間を確認。既存の誤った生食不可・根拠不明確な最大濃度1mg/mLの記載を除去。希釈後使用期限を明記。静注用量の自動計算は保留。
- [x] JS構文2本、実関数114チェック（既存小児数値、年齢境界、成人量、内服製剤換算、成分・製剤量区別、他薬剤表示回帰、他データ同一性）合格。コード 362f738bdf9085432f2237c7e206242d84076ea1。
- [ ] 実機、全薬剤回帰、供給状況、静注用量・特殊条件の自動計算は未確認/保留。main未公開、髄膜炎保留。
- 原典：[バクタ](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/343018_6290100D1088_2_09)、[バクトラミン内服](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/431010_6290100D1096_2_08)、[バクトラミン注](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/431010_6419500A1020_3_06)、[PCH](https://www.health.wa.gov.au/-/media/Files/Hospitals/PCH/General-documents/Health-professionals/ChAMP-Monographs/Trimethoprim-Sulphamethoxazole.pdf)、[NIH](https://clinicalinfo.hiv.gov/en/guidelines/pediatric-opportunistic-infection/pneumocystis-jirovecii-pneumonia)。

### 2026-12-18 ST合剤 尿路感染症再発予防の追加（医師確認前）
- [x] ユーザー指摘によりVCUG等の精査までのつなぎを含む尿路感染症再発予防をPCP予防とは別行に追加。TMP 2mg/kg/日・分1眠前（JAID/JSC 2015）、TMP 80mg/日を海外PCH指針由来の参考上限とし国内適応外を明記。初回UTI全例のルーチン投与ではない。生後2か月〜15歳未満のアプリ条件を維持。
- [x] 実際の用量・製剤換算・分1表示・年齢境界・既存用量不変・UI不変の20チェック、JS構文2本合格。コード 3b7565b34ff18dbeeedc42cd2f882e68cd7048f4。
- [ ] 実機、全薬剤回帰、成人尿路感染症予防は未確認。main未公開、髄膜炎保留。
- 原典：[JAID/JSC 2015](https://www.kansensho.or.jp/uploads/files/guidelines/guideline_JAID-JSC_2015_urinary-tract.pdf)、[PCH](https://www.health.wa.gov.au/-/media/Files/Hospitals/PCH/General-documents/Health-professionals/ChAMP-Monographs/Trimethoprim-Sulphamethoxazole.pdf)。

### 2026-12-18 ST合剤 提供資料に基づく通常量・顆粒表示修正（医師確認前）
- [x] ユーザー提供の小児抗菌薬資料 pp.132–136（書名・版未確認）のp.133を参照し、一般感染症治療・UTIの内服移行の小児通常量をTMP 8〜12mg/kg/日 分2へ変更。国内未承認、PCH標準8mg/kg/日、参考上限320mg/日は明記。UTI予防2mg/kg/日 分1とは区別。
- [x] p.134およびPMDA配合顆粒組成（TMP80mg/g）に基づき、主表示を有効成分合算量から実際の顆粒製剤量（TMP mg÷80）へ訂正。20kg例：一般治療2〜3g/日、UTI予防0.5g/日。TMP量・錠換算併記。PCP各用量等は変更しない。
- [x] 実関数・JS構文計39チェック合格。コード 711891f596b3ef6f4382dcaf6e702960f3761792。
- [ ] 実機、特殊感染症・腎機能別用量は保留。main未変更。

### 2026-12-18 セファクロル（ケフラール・医師確認前）
- [x] 通常細粒100mg/g、カプセル250mg、L顆粒375mg/包を分離。小児通常細粒20〜40mg/kg/日 分3、既存1g/日上限は英国SmPC 4.2の小児参考上限として明記。国内絶対上限ではない。通常カプセル20kg以上750mg/日分3、L顆粒20kg以上750/1500mg/日分2朝夕の承認用量を独立表示。L製剤はUTI適応なし、包開封・制酸剤に注意。
- [x] JAID/JSC 2015に従いUTI再発予防5〜10mg/kg/日 分1眠前（国内適応外、上限記載なし）を追加。初回全例ではなく個別判断、通常細粒のみに換算。生後1か月未満自動計算除外と15歳成人区分はアプリ方針。
- [x] 実関数・構文・他薬剤データ同一性 57チェック合格。コード 9c22dd2d54509735f5686144ea2fd508050745f8。
- [ ] 新生児・低出生体重児の個別用量、全製品供給状況、実機および全薬剤回帰は保留。main未変更。
- 原典：[細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132005C1053_3_03)、[カプセル](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132005M1059_3_03)、[L顆粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672173_6132005E1020_3_03)、[英国SmPC](https://www.medicines.org.uk/emc/product/15785/smpc)、[JAID/JSC](https://www.kansensho.or.jp/uploads/files/guidelines/guideline_JAID-JSC_2015_urinary-tract.pdf)。

### 2026-12-18 セフジニル（セフゾン・医師確認前）
- [x] PMDA細粒・カプセル2026年10月第3版を照合。小児9〜18mg/kg/日 分3を維持、細粒100mg/gのみ換算。15歳以上は成人300mg/日分3とカプセル50/100mg換算を別行。生後1か月未満は計算対象外。画一的5〜7日間の記載を除き感染症別判断へ。
- [x] 既存600mg/日上限は米国承認の別用法（6か月〜12歳、14mg/kg/日）の上限参照であり国内絶対上限ではないと明記。セファクロルの英国添文参考上限も含め画面に「参考上限（海外添文）」を表示。鉄剤・鉄添加製品による赤色便、腎機能の注意を記載。
- [x] 実関数・構文・他薬剤データ同一性 24チェック合格。コード 97acef9bc74abbbf3af34d981e692d36a2bf6f40。
- [ ] 新生児・低出生体重児、個別腎機能、全製品供給状況、実機は未確認。main未変更。
- 原典：[細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/171911_6132013C1031_4_09)、[カプセル](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/171911_6132013M1029_4_08)、[DailyMed](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=5b6c1b5d-a1d5-4e08-9077-2af3f38fea4e)。

### 2026-12-18 ミノサイクリン（ミノマイシン・医師確認前）
- [x] 顆粒2%（20mg/g）の承認小児2〜4mg/kg/日 分1〜2を維持（既存200mg/日を成人通常量上端由来参考上限として明記）。小児科学会2025年4月資料表2のマイコプラズマ肺炎2〜4mg/kg/日 分2、最大200mg/日、7〜14日を独立行に実装。マクロライド無効・耐性判明時等の変更条件、他剤優先と8歳未満の注意を明記。
- [x] カプセル50/100mg・錠50mg・後発錠100mgを登録、成人初回100〜200mg/回、維持100mg/回 12または24時間毎を分離。顆粒と成人固形製剤の換算分離。15歳境界、8歳未満計算外はアプリ方針。食道障害・金属含有製剤との服用間隔を注記。
- [x] 実関数・構文・他薬剤データ同一性 36チェック合格。コード d212ce0479b36073b164a1b1c18e2ed0c1a948f9。
- [ ] 静注・ざ瘡特異的用量、各剤形供給状況、実機未確認。main未変更。
- 原典：[顆粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_6152005D1094_3_07)、[カプセル](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_6152005M1043_3_07)、[錠50mg](https://www.kegg.jp/medicus-bin/japic_med?japic_code=00067451)、[後発錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/300119_6152005F1095_1_10)、[日本小児科学会2025年4月22日](https://www.jpeds.or.jp/uploads/files/20250422_maikopurazuma.pdf)。

### 2026-12-18 オゼックス（トスフロキサシン・新規登録・医師確認前）
- [x] その他の抗菌薬（ニューキノロン系）へ新規追加。塩水和物換算12mg/kg/日 分2（最大360mg/日・180mg/回）、15%細粒150mg/g・60mg錠を登録。錠数は添文7.2の15/20/25/30kg以上に一致する場合のみ自動表示、その他は細粒を検討。小児承認適応、マクロライド無効等のマイコプラズマ肺炎7〜14日、食直前または食後、関節障害・腎障害・相互作用・禁忌を明記。
- [x] 成人通常量300〜450mg/日 分2〜3を明示、300mg分2・450mg分3の例を独立表示。1歳未満計算外・15歳成人区分はアプリ方針（成人用錠の適応菌種に肺炎マイコプラズマ記載なしを注記）。
- [x] 薬剤数165→166、実関数・構文・他薬剤/疾患データ同一性 44チェック合格。コード 32e078397275fbe9041056dab246e09b94399282。
- [ ] 成人特殊感染症・重症用量の自動計算、供給状況、実機未確認。main未変更。
- 原典：[小児用](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400022_6241010C1024_2_08)、[成人用](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400022_6241010F1020_2_08)、[日本小児科学会2025年4月22日](https://www.jpeds.or.jp/uploads/files/20250422_maikopurazuma.pdf)。

### 2026-12-18 ドキシサイクリン（ビブラマイシン・医師確認前）
- [x] 既存の米国小児非重症用量（8歳超、45kg未満：初日4.4mg/kg/日分2・維持2.2mg/kg/日分1〜2）を維持。重症・生命を脅かす感染症の4.4mg/kg/日分2と区別し、CDCリケッチア症における100mg/回上限を明記。国内一般小児用量・マイコプラズマ適応外とJPS2025年の原則8歳以上を注記。
- [x] 45kg以上の参照成人行を追加：初日200mg/日 分1〜2、維持100mg/日 分1、重症200mg/日 分2。小児に関しては45kg境界を優先し、18歳以上45kg未満は成人個別確認で換算外。年齢・体重範囲外は実関数でも計算除外。錠50/100mgの整数錠換算のみ表示し、端数調剤は個別確認。
- [x] 実関数・構文・他薬剤データ同一性 73チェック合格。コード 42432ae35814c28d4251745e42c64f27edc86c2f。
- [ ] 特殊感染症・予防・調剤可否、供給、実機未確認。main未変更。
- 原典：[PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/672212_6152004F1074_3_04)、[DailyMed](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=fad03768-f1d2-459f-965e-0ec29f189f1f)、[CDC](https://www.cdc.gov/other-spotted-fever/hcp/clinical-care/index.html)、[日本小児科学会](https://www.jpeds.or.jp/uploads/files/20250422_maikopurazuma.pdf)。

### 2026-12-18 頻用気管支拡張薬3剤（医師確認前）
- [x] ベネトリン0.5%：小児0.1〜0.3mL/回（サルブタモール0.5〜1.5mg）、成人0.3〜0.5mL/回。サルタノール100μg：小児1吸入、成人2吸入、通常3時間以上あけ1日4回まで。吸入液と定量吸入器を分離。
- [x] メプチン0.01%：小児0.1〜0.3mL/回（10〜30μg）、成人0.3〜0.5mL/回。エアー・スイング10μgは小児1吸入/回・成人2吸入/回、キッドエアー5μgは小児2吸入/回・成人4吸入/回。定量製剤は1日4回まで、液剤と混同しない。乳児の臨床試験なしを踏まえ1歳未満の固定量表示は見合わせる（アプリ方針）。
- [x] ホクナリンテープ：生後6か月〜3歳未満0.5mg、3〜9歳未満1mg、9歳以上2mg、1日1回1枚。成人区分独立、急性発作・ICS代替不可、貼付部位など注意追記。全3剤15歳成人区分はアプリ方針。体重換算不要の固定量は不要な計算警告を抑止。
- [x] 実関数・構文・他薬剤データ同一性 63チェック合格。コード 32615f1211b318e46e2eede3f4cb8e11374f43b7。
- [ ] 急性増悪の院内反復吸入・希釈プロトコル、全製品供給状況、実機は保留。main未変更。
- 原典：[ベネトリン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/340278_2254700G2034_1_08)、[サルタノール](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/340278_2254700G4037_1_12)、[メプチン液](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/180078_2259704G1032_1_12)、[メプチンエアー](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/180078_2259704G9033_1_09)、[キッド](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/180078_2259704G8037_1_09)、[スイング](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/180078_2259704Y1020_1_05)、[ホクナリン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/671450_2259707S1020_7_02)。

### 2026-12-18 プレドニゾロン経口（プレドニン・医師確認前）
- [x] 国内喘息指針2020表13・2023総説表2の経口1〜2mg/kg/日 分1〜3、最大60mg/日、通常3〜5日を反映。旧2017参考量0.5〜1mg/kg/日 分3は現行計算から除外。GINA2026の別上限（2歳未満20、2〜5歳30、6〜11歳40mg/日）を混同しないよう注記。15歳以上はGINA成人・青年の40〜50mg/日 分1、5〜7日を独立。
- [x] 国内添文の川崎病急性期解熱後内服移行2mg/kg/日 分3、最大60mg/日を追加。有熱期静注・IVIG不応予測/不応例等・個別漸減に注意。適応不明な汎用量は自動計算しない。成人一般通常量5〜60mg/日は絶対上限と区別。
- [x] 散1%（10mg/g）・錠1/2.5/5mg、禁忌、注意事項を照合。散は算術換算、錠は固定量かつ全分割候補で整数の場合のみ換算。15歳境界はアプリ方針。
- [x] 実関数・構文・他薬剤同一性 35チェック合格。コード 695ae9e86518c7227b7d7041a3b06c5dcfb78225。
- [ ] 他疾患（腎疾患等）・長期漸減・静注用量・供給・実機は未確認/保留。main未変更。
- 原典：[プレドニン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/343018_2456001F1310_4_07)、[散1%・錠5mg](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400061_2456001F1353_2_12)、[錠1mg](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/100898_2456001F1345_2_30)、[錠2.5mg](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530100_2456001F1361_2_15)、[JPGL2020](https://www.sciencedirect.com/science/article/pii/S1323893020300174)、[2023総説](https://www.jstage.jst.go.jp/article/arerugi/72/4/72_323/_pdf/-char/ja)、[GINA2026](https://ginasthma.org/wp-content/uploads/2026/05/GINA-2026-Strategy-Report-WMS.pdf)。


### 2026-12-18 デキサメタゾン経口（デカドロン・医師確認前）
- [x] 国内AMR手引き第4版のクループ0.15〜0.6mg/kg/回 単回を追加。上限10mg/回は海外AHS参考値であり国内承認上限とは区別。
- [x] 国内小児喘息急性期治療2023表2の0.05〜0.1mg/kg/日 分1〜2、PSL換算上限60mg/日からDEX9mg/日の参考換算。GINA2026の代替短期療法0.3〜0.6mg/kg/日 分1、最大12mg/日、1〜2日を別行へ。重複使用不可。旧適応不明な汎用量を除外。
- [x] 日新エリキシル0.01%（0.1mg/mL、エタノール5w/v%）は国内喘息かつ4mg/日以下のみ算術液量表示、高用量クループ・GINAは液量自動換算なし。錠0.5/4mgは固定量で分割候補すべて整数の場合のみ表示。レナデックスは多発性骨髄腫適応のため一般小児処方から除外。成人一般量0.5〜8mg/日は絶対上限と区別。
- [x] 実関数・構文・他薬剤同一性 20チェック合格。コード 6d9d03a406e5b0ea47028b18232ee1dc287b859b。
- [ ] クループ生後6か月未満、GINA短期1歳未満・12歳以上は個別評価（アプリの自動計算範囲外）。その他適応・静注・実機・供給確認は保留。main未変更。
- 原典：[デカドロン錠](https://www.pmda.go.jp/PmdaSearch/bookSearch/01/14987376554524)、[日新エリキシル](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530113_2454002S1157_1_08)、[AMR第4版](https://amr.jihs.go.jp/pdf/MAS4_digest_2.pdf)、[AHS 2024](https://publicshare.albertahealthservices.ca/teams/policydocuments/1/clp-prov-ed-croup-peds-hcs-325-01.pdf)、[国内喘息2023](https://www.jstage.jst.go.jp/article/arerugi/72/4/72_323/_pdf/-char/ja)、[GINA2026](https://ginasthma.org/wp-content/uploads/2026/05/GINA-2026-Strategy-Report-WMS.pdf)、[Endotext等価量](https://www.ncbi.nlm.nih.gov/books/NBK279156/table/adrenal_glucocorticoid-therapy-and-adrenal-suppression.T./)。

### 2026-12-19 薬剤分類の統合・リンデロン内服（医師確認前）
- [x] 処方薬・投与経路別で6分類を2グループに統合。各3見出しを独立して開閉、検索時に該当項目を展開。既存の消化器薬は別枠。17件と51件の重複・漏れを確認。
- [x] リンデロン経口は国内喘息総説2023表2から0.05〜0.1mg/kg/日 分1〜2、上限はPSL60mg/日からEndotextで換算した参考値7.2mg/日。散・シロップを換算、シロップの小児通常量範囲を外れる場合は液量表示保留、坐剤を除外。出典は薬剤欄に記載。
- [ ] 実機確認、医師レビュー、本番反映は未実施。コード bc296035b85eb0a72b9493ca8011553d4630fad5

### 2026-12-19 抗菌薬・鎮咳去痰薬の一覧
- [x] 抗菌薬34件を7見出し、鎮咳・去痰薬9件を3見出しで開閉。検索結果の自動展開とアプリ内の戻る操作でのスクロール位置復元を追加。
- [x] トグル4グループの全経路と経路別の件数・重複・漏れ、検索展開、薬剤データ不変を確認。実機でのスクロール復元は未確認。f4bd6c5cc720732b007c8d92c8b10f163546b276

### 2026-12-19 制吐薬2剤（医師確認前）
- [x] プリンペラン：シロップ添文の小児塩酸塩0.5〜0.7mg/kg/日 分2〜3（塩基0.38〜0.53mg/kg/日）・1mg/mLを照合。成人通常量由来の参考上限30mg/日を維持。細粒20mg/g・錠5mgの塩酸塩規格を明示し小児用量の添文記載があるシロップのみ小児換算。未確認錠10mgは規格から除外。
- [x] ナウゼリン：小児内服6歳未満1〜2mg/kg/日、6歳以上1mg/kg/日を限度、双方分3・30mg/日以下。DS10mg/g、錠・OD錠の適応差。坐剤10mg/回（3歳未満）・30mg/回（3歳以上）1日2〜3回は別表示。成人量を独立し、小児DSと混同しない。
- [x] 2024年小児消化管感染症指針CQ1-4の制吐薬非投与提案、2026年電子添文の重篤な不整脈・心突然死リスク、禁忌、年齢別注意を反映。年齢未入力・生後1か月未満は自動換算外、15歳以上成人区分はアプリ方針。処方丸めは個別判断。
- [x] 実関数・年齢境界・製剤換算 39チェック、全JS構文、他薬剤・疾患データ不変を確認。コード 1193084fc18764a55adc97e008784879e0c18890。
- [ ] 実機・製品供給状況、個別病態や海外用量は未確認。医師確認前、main未変更。
- 出典：[プリンペランシロップ](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530169_2399004Q1090_2_05)、[細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530169_2399004C1077_2_06)、[錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530169_2399004F1200_2_08)、[ナウゼリンDS](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/230124_2399005R1163_1_12)、[錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/230124_2399005F1027_1_21)、[OD錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/230124_2399005F3020_1_09)、[坐剤](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/230124_2399714J1026_1_16)、[小児消化管感染症指針2024](https://www.jspid.jp/wp-content/uploads/2024/06/guideline2024_noprint.pdf)。

### 2026-12-19 便秘薬3剤・保湿薬4剤（医師確認前）
- [x] マグミット2025年小児承認：1歳以上20〜80mg/kg/日 分2食後、開始40mg/kg/日。国内小児試験2g/日を参考上限として画面に明示（添文の絶対上限とは区別）。細粒833mg/g・錠100/250/330/500mgの換算、成人通常量、血清Mg監視を追加。
- [x] モビコール2026年9月の1歳への適応拡大を反映。年齢別開始・最大・増量幅、LD/HDの水60/120mLと禁忌を明記。
- [x] ラキソベロン0.75%は電子添文の年齢別滴数・mL表示。12か月は添文の2区分が重複するので両方表示し個別判断。15歳までは添文の小児用量、16歳から成人通常量。生後1か月未満表示外（アプリ方針）、錠・DS・他液は未照合。
- [x] 外用薬に保湿薬とざ瘡治療薬の独立トグル。保湿薬4剤（ヘパリン類似物質4剤形、白色ワセリン、尿素10%、尿素20%）を追加。体重換算不要。薬剤166→170。構文、年齢境界、製剤換算、全薬剤の同一性（対象以外）、外用グループ 63チェック合格。コード 7f3a330d8297796cdd9d0b04f14dfb08ef9e864a。
- [ ] 実機・供給・調剤時丸め・個別病態の確認は未実施。医師確認前、main未変更。次は頻用外用ステロイド薬。
- 出典：[マグミット細粒](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/731040_2344009C1055_5_04)、[マグミット錠](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/731040_2344009F1035_B_05)、[モビコール](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/111890_2359110B2025_1_02)、[ラキソベロン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/470310_2359005S1240_1_09)、[ヒルドイド](https://www.pmda.go.jp/PmdaSearch/bookSearch/01/14987213052817)、[プロペト](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/730119_7121703X1330_1_11)、[白色ワセリン](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/400069_7121703X1194_4_01)、[ウレパール10%](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/180079_2669701N1044_1_07)、[ケラチナミン20%](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/270072_2669701N2067_1_04)。

### 2026-12-19 本番統合
- [x] ユーザーの公開指示。確認ブランチの薬剤・分類変更とmainの感冒セット・既存薬剤更新を統合。薬剤173件。亜鉛華軟膏20%／単軟膏10%、アズノール軟膏0.033%を追加し、外用薬に皮膚保護・消炎薬のトグルを追加。
- [x] 他薬剤の変更の保持、JS構文、外用薬トグルの件数・重複・漏れを確認。実機・個別臨床判断・供給状況は未確認。
- 出典：[亜鉛華20%](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/480199_2649704M1112_2_11)、[亜鉛華10%](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/830039_2649710M2092_2_07)、[アズノール](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/530263_2649716M1042_1_03)。
