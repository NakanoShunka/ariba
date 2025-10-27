
# Ariba利用手引書_注文承諾編_Ver.２.３

株式会社NTTデータ コーポレート統括本部 プロキュアメント部

© 2022 NTT DATA Corporation


---


# 1. はじめに
- 1-1. 本手引書に関して
- 1-2. Ariba利用手引書の構成
- 1-3. 本手引書対象範囲
- 1-4. 各種資料の参照方法

# 2. 注文承諾（オーダー確認）運用ルール
- 2-1. 注文承諾（オーダー確認）の前提条件
- 2-2. 注文書上のコラボレーション依頼番号表示箇所
- 2-3. 電子見積（コラボレーション）に関して
- 2-4. オーダー確認の実施者に関する注意点
- 2-5. 注文書および注文請書のデータ削除条件設定方法
- 2-6. 注文書および注文請書の保存期間とダウンロード方法
- 2-7. オーダー確認実施日の確認方法
- 2-8. コラボレーション対象案件の判別について
- 2-9. 変更注文書の発行条件とオーダー確認の実施について
- 2-10. 製品購入（ソフトウェア）で契約期間が伴わない契約について
- 2-11. 自動更新条件付き保守契約の変更契約発出について
- 2-12. 旧システムからの移行案件の注文情報の変更について
- 2-13. 初期移行案件に対する取消注文について
- 2-14. 緊急修理の注文書上の表示について

# 3. 注文承諾（オーダー確認）実施方法
- 3-1. オーダー確認実施業務フロー
- 3-2. オーダー通知メール
- 3-3. オーダー確認画面表示手順 -通知メール-
- 3-4. オーダー確認画面表示手順 -Ariba-
- 3-5. コラボレーション依頼画面よりオーダーを検索する方法
- 3-6. オーダー確認実施手順
- 3-7. オーダー確認後にご対応いただきたいこと
- 3-8. オーダー状況
- 3-9. オーダーの修正・却下
- 3-10. オーダー表示の一覧をExcel形式で出力する
- 3-11. 監督員変更の場合の注文請書の要否について
- 3-12. システム上変更契約時に編集できない項目への対応について
- 3-13. 注文情報画面のコメント掲載内容について
- 3-14. 注文金額の「（概算）」表示について
- 3-15. 注文書の表示項目について

（参考）オフライン（CECTRUST-Light、FAX）注文書フォーマット

改訂履歴


---


# １．はじめに

* １ー１．本手引書に関して
* １ー２．Ariba利用手引書の構成
* １ー３．本手引書の対象範囲
* １ー４．各種資料の参照方法


---


# １－１．本手引書に関して

NTTデータ、およびSSC（購買業務）加入グループ会社(※)（以下「バイヤ」）では、2022/7/26より仕入先様（以下「サプライヤ」）との購買契約手続き（見積～注文/注文承諾～納品/請求）において、SAP Ariba提供のシステム（以下「Ariba」）を使用いたします。  
本書はサプライヤの皆様がAribaを利用してスムーズにバイヤとの購買取引を実施いただくための手引書となります。

なお、手引書はサプライヤに対応いただく業務ごとに分かれています。  
また、手引書内に表示している画像（特に画面キャプチャ）は各手引書の改定日時点のものとなります。UI変更などの関係でシステム上と手引書上の画像が異なる可能性がございます。  
予めご了承ください。  
Ariba Networkは改定日時点では「Business Network」に名称が変更されております。ただし他社での呼称また過去の周知内容との整合性をとるために、本資料においては「Ariba Network」の名称のままの記載といたします。

※SSC（購買業務）加入グループ会社は下記URLをご参照ください  
https://www.nttdata.com/global/ja/about-us/proc/g-ssc/


---


# １－２．Ariba利用手引書の構成

「Ariba利用手引書」の構成は下記のとおりです。目的に応じた手引書をご参照ください。

<table>
  <thead>
    <tr>
      <th>手引書タイトル</th>
      <th>概略</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Ariba利用手引書_共通編</td>
<td>Aribaへのログイン・ログアウト手順やAriba操作に関する各種お問い合わせ先をご案内しています</td>
    </tr>
<tr>
      <td>Ariba利用手引書_見積編</td>
<td>Aribaで見積回答を実施するための手順をご案内しています</td>
    </tr>
<tr>
      <td>Ariba利用手引書_注文承諾編</td>
<td>Aribaで注文の承諾（注文請）を実施するための手順をご案内しています</td>
    </tr>
<tr>
      <td>Ariba利用手引書_納品／請求編</td>
<td>Aribaでの請求書作成手順や支払案内確認手順をご案内しています</td>
    </tr>
  </tbody>
</table>



---


# １－３．本手引書の対象範囲

購買契約手続きの全体像、および本手引書の対象をご案内します。

> 本手引書の対象範囲です

<table>
<thead>
<tr>
<th>バイヤ側</th>
<th>サプライヤ側</th>
<th>サプライヤ業務概要・補足</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2">SAP Ariba</td>
<td>見積依頼</td>
<td rowspan="2">・見積依頼、見積回答（コラボレーション）はAribaを介してシステム上で実施します。</td>
</tr>
<tr>
<td>見積回答</td>
</tr>
<tr>
<td rowspan="7">NTT DATA<br>NTT DATA Corporation</td>
<td>購買要求</td>
<td rowspan="7">
* バイヤ側で決裁された後、注文書がサプライヤの元に送付されます。  
  サプライヤは、Aribaを介して注文書を受領・確認します。  
* Aribaのオーダー確認機能を使用して、注文の承諾（注文請）の意思表示を行います。  
* ※紙で取り交わしをしている注文請書、および個別契約書を電子化します。  
* Aribaの請求登録機能を使用して、業務完了報告や納品/請求登録を行います。  
* Aribaを介して支払案内書を受領・確認します。  
* ※バイヤが請求データを購買プラットフォーム（NTTデータ社内システム）で照合、検収実施後に、サプライヤに入金されます。
</td>
</tr>
<tr>
<td><b>決裁</b><br>購買プラットフォーム</td>
</tr>
<tr>
<td>発注</td>
</tr>
<tr>
<td>注文承諾</td>
</tr>
<tr>
<td>納品/請求</td>
</tr>
<tr>
<td>支払案内</td>
</tr>
<tr>
<td>請求情報照合</td>
<td>納品/請求</td>
<td></td>
</tr>
<tr>
<td>検収</td>
<td>支払案内</td>
<td></td>
</tr>
<tr>
<td>支払</td>
<td>入金</td>
<td></td>
</tr>
</tbody>
</table>



---


# １－４．各種資料の参照方法

Aribaを利用するための初期設定、および本手引書記載内容以外の業務に関する参考資料等は当社webサイト〔https://www.nttdata.com/global/ja/about-us/proc/purchasing/〕にて、ご参照いただけます。  
なお、対象のドキュメントはダウンロードいただけます。



---


# ２．注文承諾（オーダー確認）運用ルール

* ２－１．注文承諾（オーダー確認）の前提条件  
* ２－２．注文書上のコラボレーション依頼番号表示箇所  
* ２－３．電子見積（コラボレーション）に関して  
* ２－４．オーダー確認の実施者に関する注意点  
* ２－５．注文書および注文請書のデータ削除条件設定方法  
* ２－６．注文書および注文請書の保存期間とダウンロード方法  
* ２－７．オーダー確認実施日の確認方法  
* ２－８．コラボレーション対象案件の判別について  
* ２－９．変更注文書の発行条件とオーダー確認の実施について  
* ２－１０．製品購入(ソフトウェア)で契約期間が伴わない契約について  
* ２－１１．自動更新条件付き保守契約の変更契約発出について  
* ２－１２．旧システムからの移行案件の注文情報の変更について  
* ２－１３．初期移行案件に対する取消注文について  
* ２－１４．緊急修理の注文書上の表示について  



---


# ２－１．注文承諾（オーダー確認）の前提条件

注文承諾（以下「オーダー確認」）を実施いただくうえでの前提条件です。

* Aribaで「オーダー確認」を提出することにより、注文（以下「オーダー」）を承諾したものとします。

* オーダー内容に齟齬があるなどの理由によって、オーダーを拒否したい場合は、Aribaで発注された日から10営業日以内にメール等でバイヤへ連絡してください。なお、上記期間内に連絡がない場合はオーダーに合意いただいたものとみなし、「オーダー確認」の提出がなされなくてもオーダーを承諾したものとします。

* また、バイヤがオーダーをキャンセルしたい場合は事前にメールで連絡致しますのでキャンセル可否についてメールでバイヤと協議・合意ください。上記の通り、事前の合意を前提としつつも、注文のキャンセルを拒否したい場合は、Aribaで注文キャンセルが発行された日から10営業日以内にオフラインでバイヤへ連絡してください。

* オーダー内容についてAriba画面項目と添付ファイルとの内容に齟齬が生じていた場合、画面項目を優先します。

* 原則、書面での契約締結はいたしません。署名欄のある契約文書の添付がある場合も、「オーダー確認」の提出により、記名押印の代替とします。書面での契約書を要望される場合、Ariba上での契約情報が正とします。



---


# ２－２．注文書上のコラボレーション依頼番号表示箇所

注文書上でコラボレーション依頼番号が確認可能です（コラボレーション未実施の際は表示がありません）

<table>
  <thead>
    <tr>
      <th colspan="9">注文書: PO1000000442</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="9">
        <button>オーダー確認を作成 ▼</button>
        <button disabled>出荷通知を作成</button>
        <button disabled>請求書を作成</button>
      </td>
    </tr>
<tr>
      <td colspan="9">
        オーダー詳細　オーダー履歴
      </td>
    </tr>
<tr>
      <th>明細番号</th>
      <th>納入日程行の数</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>返品</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
      <th>詳細</th>
    </tr>
<tr>
      <td>1</td>
<td></td>
<td>
        SC49-020102<br>
        維持フェーズにおける委託契約、システム開発を伴わない運用保守・BPO・コールセンター
      </td>
<td>サービス</td>
<td></td>
<td>1 (月額)</td>
<td>2021年11月18日</td>
<td>¥400,000 JPY</td>
<td>¥400,000 JPY</td>
<td>¥40,000 JPY</td>
<td><button>詳細</button></td>
    </tr>
  </tbody>
</table>

詳細をクリック

## その他の情報

<table>
  <tbody>
    <tr>
      <td>購入申請明細番号:</td>
<td>1</td>
    </tr>
<tr>
      <td>申請者:</td>
<td>██████████████████</td>
    </tr>
<tr>
      <td>申請番号:</td>
<td>PR1000004469</td>
    </tr>
<tr>
      <td>コラボレーション依頼:</td>
<td><code>PR1000004469-R1727</code></td>
    </tr>
<tr>
      <td>注文タイプ:</td>
<td>20211110_ラプラット周知用_注文書</td>
    </tr>
<tr>
      <td>支払条件・検収条件 (Payment conditions / Acceptance conditions):</td>
<td>3_毎月支払（固定額）・初回検収のみ_Monthly payment (fixed) / Inspection only the first month</td>
    </tr>
<tr>
      <td>支払方法 (Payment Method):</td>
<td>1_銀行VAN支払_Bank VAN payment</td>
    </tr>
<tr>
      <td>契約方式 (Method of Contract):</td>
<td>1_注文書_Purchase order only</td>
    </tr>
<tr>
      <td>分類ドメイン:</td>
<td>custom</td>
    </tr>
<tr>
      <td>分類コード:</td>
<td>020102</td>
    </tr>
  </tbody>
</table>

コラボレーション依頼番号を確認


---


# ２－３．電子見積（コラボレーション）に関して

オーダーの内容は、バイヤーサプライヤ間で電子見積（以下「コラボレーション」）前に合意し、**コラボレーション時に確定させる**ことを運用の前提としています。

そのため、**オーダー受領後に内容を調整することは通常の手順としては設定していません**。ご注意ください。ただし、やむを得ない事情によりオーダー受領後に内容の修正が必要になった場合は、本手引書「オーダー確認後にご対応いただきたいこと」をご参照のうえ、ご対応ください。

※コラボレーションに関しての詳細は「Ariba利用手引書_見積編」をご参照ください


---


# ２－４．オーダー確認の実施者に関する注意点

* Aribaにはオーダー確認を実施する際に使用することのできるワークフローは実装されていません。**しかるべき権限を保有される方が直接実施する**か、**しかるべき権限を保有している方の承認を得たうえ**で実施いただきますよう**運用面でのご配慮**をお願いします。

* 仮に権限を有しないユーザーによってオーダー確認が実施された場合であっても、有効なオーダー確認が実施されたものとして対応いたします。予めご了承ください。

* サプライヤ社内での運用ルールの設定並びにご徹底をお願いします。



---


# ２－５．注文書および注文請書のデータ削除条件設定方法_1/3

* Ariba上の注文書（オーダー）と注文請書は下記手順に則り設定することで18か月以上の保管が可能となります。  
  ※本設定はアカウント管理者または、アカウント管理者が「取引データ削除の設定」権限を付与したユーザーのみ設定可能です

1. アイコンをクリックし、メニューを展開  
2. 「設定」をクリック  
3. 「データ削除条件」をクリック  
4. 「依頼」を押下すると、条件入力画面が表示されます

[The image shows a screenshot of a dropdown menu from a user icon in the Ariba interface. The menu includes options such as マイアカウント, ユーザーIDをリンク, 管理者に連絡, 会社プロフィール, マーケティングプロフィール, 設定 (highlighted), 元のデザインに戻す, ログアウト, and under Network設定, options like 電子オーダールーティング, 電子請求書ルーティング, 支払いの早期化, 送金, and データ削除条件 (highlighted). On the right side, a Network設定 page is shown with options for 定期削除 and 1回かぎりの削除, each with a blue button labeled 依頼.]



---


# ２－５．注文書および注文請書のデータ削除条件設定方法_2/3

Network 設定

---

| 定期削除の依頼 | 保存期間を入力します |
|----------------|----------------------|
| [ ] か月が経過した取引を削除します。 | * 999まで設定可能です<br>* 設定後に更新することも可能です |

18か月より少ない月数を指定する場合は、サービスリクエストを作成してください。  
`Error: unbalanced tags detected. Need to close the following tags: [AWLocal]`  
templateName: "RecurringDataDeletionCriteriaRuleCreate"

> 左記メッセージ（下線部）が表示されることがありますが、その内容に関わらず設定に影響はありません。表示された場合は無視してください。

[送信] [キャンセル]

---

「送信」を押下します


---


# ２－５．注文書および注文請書のデータ削除条件設定方法_3/3

<table>
  <thead>
    <tr>
      <th colspan="7">Network 設定</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="7" style="border: 1px solid #000; background-color: #dff0d8;">
        ✓ プロファイルが更新されました。
      </td>
    </tr>
<tr>
      <td colspan="7">
        電子オーダールーティング　電子請求書ルーティング　支払いの早期化　決済　データ削除条件
      </td>
    </tr>
<tr>
      <td colspan="7">
        定期削除、または1回かぎりの削除を依頼すると、条件を満たす取引が予定日にシステムから完全に削除されます。<a href="#">詳細情報</a>
      </td>
    </tr>
<tr>
      <th>状況</th>
      <th>条件</th>
      <th>次回の削除実行日</th>
      <th>前回の削除実行日</th>
      <th>開始日</th>
      <th>開始者</th>
      <th>アクション</th>
    </tr>
<tr>
      <td>スケジュール設定済み</td>
<td>次の日付よりも古い：144か月</td>
<td>2022年7月1日</td>
<td></td>
<td>2022年6月24日</td>
<td>supplier_test-ariba_test_060@am.nttdata.co.jp</td>
<td><a href="#">キャンセル</a></td>
    </tr>
  </tbody>
</table>

> ⚠ データ削除に関する通知を受け取るには、管理者にお問い合わせの上、対象の通知を設定してください。

<table>
  <tbody>
    <tr>
      <td><a href="#">▶ 履歴</a></td>
<td>
        過去に実行した内容及びキャンセルした設定条件を確認できます
      </td>
    </tr>
  </tbody>
</table>

> 登録した削除条件を変更したいときは、当該条件を「キャンセル」した後に、再度条件登録をします

[ ] 1回かぎりの削除  
定期ではない削除を実行します。すぐに処理待ちとなります。

<button>依頼</button>

---

> 7 「保存」を押下し、確定します

<button style="border: 2px solid red; background-color: #007bff; color: white;">保存</button> <button>閉じる</button>

---

> 8 登録が完了すると、本メッセージが表示されます

---

© 2022 NTT DATA Corporation


---


# ２－６．注文書および注文請書の保存期間とダウンロード方法_1/2

前述の通り、注文書（オーダー）と注文請書をAriba上で保存することは可能ですが、貴社にてデータ保管する場合には以降の方法で帳票をダウンロードすることを推奨いたします。

注文書のダウンロード方法：オーダー詳細画面「PDFダウンロード」より「縦方向」「横方向」のいずれかを選択します  
注文書添付ファイルのダウンロード方法：オーダー詳細画面の添付ファイル名をクリック

---

<table>
  <tr>
    <td colspan="2">「PDFダウンロード」をクリックし、「縦方向」または「横方向」を選択</td>
  </tr>
<tr>
    <td colspan="2">[NTT DATA ロゴ] Trusted Global Innovator</td>
  </tr>
<tr>
    <td>送信者：<br>G会社名－00001株式会社<br>日本<br>11-1111 都道府県 市区町村<br>会社住所1<br>電話: +81 (111) 1111111<br>FAX: +81 (222) 2222222</td>
<td>受信者：<br>株式会社テスト用サプライヤ_500012株式会社－TEST<br>日本<br>135-0033 東京都江東区<br>豊洲3-3-3 豊洲センタービル<br>電話: +81 (3) 55469064<br>FAX:<br>電子メール: buyeruse@am.nttdata.co.jp</td>
  </tr>
<tr>
    <td colspan="2">支払条件<br>NET 60</td>
  </tr>
<tr>
    <td colspan="2">コメント<br>- ◇: 2020年7月13日（月曜日）午後 5:30 GMT+09:00<br>DET AIL1 : T21 K00059900</td>
  </tr>
<tr>
    <td colspan="2">その他の情報<br>支払条件：検収月の翌月末日払い、Paid at the end of the month following the acceptance inspection month<br>会計コード：GD00001<br>購買ユニット名：G会社名－00001株式会社 会計組織名称(GD00001A30)</td>
  </tr>
<tr>
    <td colspan="2">添付ファイル<br><a href="#">KEA注文書.docx</a> (application/vnd.openxmlformats-officedocument.wordprocessingml.document)<br><a href="#">MIT注文書.xlsx</a> (application/vnd.openxmlformats-)</td>
  </tr>
</table>

添付ファイル名をクリック



---


# ２－６．注文書および注文請書の保存期間とダウンロード方法_2/2

注文請書のダウンロード方法：オーダー確認詳細画面の「印刷ボタン」をクリックします。  
（オーダー確認詳細画面は送信トレイの「オーダー確認」より任意のオーダー確認IDをクリックして表示）

オーダー確認: OC70000015

<table>
  <thead>
    <tr>
      <td colspan="2"><button>印刷</button></td>
<td><a href="#">cXMLのエクスポート</a></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3">「印刷」をクリック</td>
    </tr>
<tr>
      <td>オーダー確認番号：</td>
      <td colspan="2">OC70000015</td>
    </tr>
<tr>
      <td>通知日：</td>
      <td colspan="2">2021年11月11日</td>
    </tr>
<tr>
      <td>注文書：</td>
      <td colspan="2"><a href="#">PO70000015</a></td>
    </tr>
<tr>
      <td>内部参照番号：</td>
      <td colspan="2">OC70000015</td>
    </tr>
<tr>
      <td>配達予定日：</td>
      <td colspan="2">2021年11月18日</td>
    </tr>
  </tbody>
</table>

明細

<table>
  <thead>
    <tr>
      <th>明細番号</th>
      <th>納入日程行の数</th>
      <th>品番 / 説明</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>出荷期日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td></td>
<td>
        SC98-010103<br>
        事務用品・什器類の購入<br>
        現在のオーダー状況:<br>
        1 確認済み 新しい日付 (完了予定日: 2021年11月18日)
      </td>
<td>1 (個)</td>
<td>2021年11月2日</td>
<td></td>
<td>¥600 JPY</td>
<td>¥600 JPY</td>
<td>¥60 JPY</td>
    </tr>
  </tbody>
</table>



---


# ２－７．オーダー確認実施日の確認方法

オーダー確認の実施日は２通りの手順で確認が可能です

---

## 1

注文書: PO10153014

<table>
<thead>
<tr>
<th>状況</th>
<th>コメント</th>
<th>変更者</th>
<th>日時</th>
</tr>
</thead>
<tbody>
<tr>
<td>オーダーが送信待ちになりました。</td>
<td></td>
<td>PropagationProcessor-125007059</td>
<td>2020年11月6日 午後8:40:56</td>
</tr>
<tr>
<td>電子メールオーダーは Yoshitaka.Tamura.bp@nttdata.com に送信されました。</td>
<td></td>
<td>ANPODispatcher-124999028</td>
<td>2020年11月6日 午後8:41:05</td>
</tr>
<tr>
<td>電子メールオーダーは Yoshitaka.Tamura.bp@nttdata.com に送信されました。</td>
<td></td>
<td>OrderDispatcher - Email</td>
<td>2020年11月6日 午後8:41:05</td>
</tr>
<tr style="background-color:#ffcccc;">
<td>確認済み</td>
<td>PI10153014</td>
<td>Ariba 管理者</td>
<td>2020年11月6日 午後8:42:02</td>
</tr>
</tbody>
</table>

「注文書」の「オーダー履歴」タブの中で確認が可能

---

## 2

オーダー確認: PI10153014

<table>
<thead>
<tr>
<th>状況</th>
<th>コメント</th>
<th>変更者</th>
<th>日時</th>
</tr>
</thead>
<tbody>
<tr style="background-color:#ffcccc;">
<td>受信確認済み</td>
<td>OK</td>
<td>PropagationProcessor-125000065</td>
<td>2020年11月6日 午後8:42:05</td>
</tr>
</tbody>
</table>

日時欄より実際のオーダー確認の実施日時を確認できます  
※システム処理に伴う若干の時差が発生

「オーダー確認」の「履歴」タブの中で確認が可能

---

© 2022 NTT DATA Corporation


---


# ２－８．コラボレーション対象案件の判別について_1/2

コラボレーション対象案件は「受信トレイ」＞「オーダ/リリース」の項目コラボレーション依頼番号で判別します

<table>
<thead>
<tr>
<th>種類</th>
<th>オーダー番号</th>
<th>バージョン</th>
<th>顧客</th>
<th>照会</th>
<th>出荷先住所</th>
<th>発注元住所</th>
<th>コラボレーション依頼</th>
<th>金額</th>
<th>日付</th>
<th>オーダー状況</th>
<th>決済</th>
<th>請求済み</th>
<th>改訂状況</th>
<th>アクション</th>
</tr>
</thead>
<tbody>
<tr>
<td>オーダー</td>
<td><a href="#">PO10141538</a></td>
<td>2</td>
<td>NTT DATA</td>
<td></td>
<td>会社名ニー 00001 株式会社 市区町村、都道府県 日本</td>
<td>未指定</td>
<td></td>
<td>¥60,002 JPY</td>
<td>2020年7月22日</td>
<td>変更済み</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>変更済み</td>
<td><a href="#">アクション</a></td>
</tr>
<tr>
<td>オーダー</td>
<td><a href="#">PO10141538</a></td>
<td>1</td>
<td>NTT DATA</td>
<td></td>
<td>会社名ニー 00001 株式会社 市区町村、都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR365220-R2402</a></td>
<td>¥60,000 JPY</td>
<td>2020年7月22日</td>
<td>取り消し済み</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td><a href="#">アクション</a></td>
</tr>
<tr>
<td>オーダー</td>
<td><a href="#">PO10140839</a></td>
<td>1</td>
<td>NTT DATA</td>
<td></td>
<td>会社名ニー 00001 株式会社 市区町村、都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR363194-R2164</a></td>
<td>¥300 JPY</td>
<td>2020年7月16日</td>
<td>新規</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td><a href="#">アクション</a></td>
</tr>
</tbody>
</table>

> コラボレーション依頼番号が入力されている場合はコラボレーション対象案件



---


# ２－８．コラボレーション対象案件の判別について_２/2

コラボレーション依頼番号をクリックすると見積情報を参照することが可能です。

<table>
  <thead>
    <tr>
      <th>種類</th>
      <th>オーダー番号</th>
      <th>バージョン</th>
      <th>顧客</th>
      <th>照会</th>
      <th>出荷先住所</th>
      <th>発注元住所</th>
      <th>コラボレーション依頼</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>オーダー</td>
<td><a href="#">PO10141538</a></td>
<td>2</td>
<td>NTT DATA</td>
<td></td>
<td>G会社シー00001株式会社 市区町村、都道府県 日本</td>
<td><i>未指定</i></td>
<td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td><a href="#">PO10141538</a></td>
<td>1</td>
<td>NTT DATA</td>
<td></td>
<td>G会社シー00001株式会社 市区町村、都道府県 日本</td>
<td><i>未指定</i></td>
<td><a href="#">PR365220-R2402</a></td>
    </tr>
  </tbody>
</table>

> コラボレーション依頼番号をクリック

---

## コラボレーションの状況 - バイヤ会社名／担当者氏名よりサプライヤ組織名／担当者氏名へ_案件名1

コラボページ依頼の状況が表示されます。関連するドキュメントを参照し、メッセージの送信も表示を行うことができます。

<table>
  <thead>
    <tr>
      <th>コラボレーション依頼</th>
      <th>参照ID</th>
      <th>コラボレーションタイトル</th>
      <th>依頼提出日</th>
      <th>依頼作成者</th>
      <th>最新メッセージ<br><small>(0件の未読メッセージ)</small></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>PR365220-R2402</td>
<td>PR365220-R2402</td>
<td>バイヤ会社名／担当者氏名よりサプライヤ組織名／担当者氏名へ_案件名1</td>
<td>2020年7月22日(水)</td>
<td>UATテストA社L005 UATテストA社L005(GD00001/会社1組織名称(GD00001 A30)/人事担当者名(GD00001 AP30)/G130AL005@nttdata-hokkaido.co.jp)</td>
<td></td>
    </tr>
  </tbody>
</table>

---

### 現在のドキュメント

<table>
  <thead>
    <tr>
      <th>名称</th>
      <th>提出日</th>
      <th>状況</th>
      <th>数量</th>
      <th>数量単位</th>
      <th>単価</th>
      <th>合計</th>
      <th>処理</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="#">提案 PR365220-P2383</a></td>
<td>2020年7月22日(水)</td>
<td>提案の承認による依頼の終了</td>
<td>2</td>
<td>個</td>
<td>¥30,000 JPY</td>
<td>¥60,000 JPY</td>
<td>
        <button>応答</button>
        <button>メッセージの送信</button>
      </td>
    </tr>
  </tbody>
</table>

> コラボレーションの状況画面が表示される  
> 応答ボタンからはメッセージの送信は**行わないでください。**



---


# ２－９．変更注文書の発行条件とオーダー確認の実施について

契約書に関わらない軽微な項目を含め、注文書掲載項目が変更された場合には変更注文書が発行されます。  
変更注文書を受信した際は、**オーダー確認の対応をお願い致します**。（オーダ確認の手順は「3.6オーダー確認実施手順」を参照）  
注意：変更時に取り消し線が引かれるのは、①の項目のみです。それ以外の項目については、「バージョン」の横にある「（前のバージョン）」を押下し変更前注文書を表示、変更箇所を特定する、バイヤにメール等の手段で確認するなどして変更内容を確認ください。

---

## ① 変更内容を確認  
（変更前の情報には取り消し線がひかれた状態で表示される）

■ 取消し線表示対象項目  
* 単価  
* 小計  
* 税合計（概算）  
* 合計（概算額）  
* 希望納入日  
* 出荷先  
* 届け先  

---

## ② 「オーダー確認の作成」を押下

<table>
  <thead>
    <tr>
      <th colspan="2">NTT DATA</th>
      <th>オーダー確認の作成</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2">Trusted Global Innovator</td>
<td>PO10140356</td>
    </tr>
<tr>
      <td>送信者</td>
<td>〒135-6033 東京都江東区豊洲3の3の3 豊洲センタービル 株式会社エヌ・ティ・ティ・データ</td>
<td>注文書</td>
    </tr>
<tr>
      <td>電話</td>
<td>（黒塗り）</td>
<td>金額：¥350,000 JPY</td>
    </tr>
<tr>
      <td>FAX</td>
<td>（黒塗り）</td>
<td>バージョン：2（前のバージョン）</td>
    </tr>
<tr>
      <td>明細番号</td>
<td>1</td>
<td>変更方法：編集</td>
    </tr>
<tr>
      <td>品番／説明</td>
<td>SC136-010101</td>
<td>種類：サービス</td>
    </tr>
<tr>
      <td>返品</td>
<td>2（個）</td>
<td>希望納入日：2020年7月31日</td>
    </tr>
<tr>
      <td>単価</td>
<td>~~¥30,000 JPY~~ ¥30,001 JPY</td>
<td>小計 ~~¥60,000 JPY~~ ¥60,002 JPY</td>
    </tr>
<tr>
      <td>税</td>
<td>~~¥6,000 JPY~~ ¥6,000 JPY</td>
<td></td>
    </tr>
<tr>
      <td colspan="3">
        <b>合計（概算）</b> ~~¥66,000 JPY~~ ¥66,002 JPY
      </td>
    </tr>
  </tbody>
</table>

---

> オーダーの送信日時 2020年7月22日（水曜日）午後8:52 GMT+09:00  
> Ariba Networkでの受信日時 2020年7月22日（水曜日）午後8:52 GMT+09:00  
> この注文書の送信元はNTT DATA AN01412508927-Tであり、Ariba Networkが認証しました。



---


# ２－１０．製品購入(ソフトウェア)で契約期間が伴わない契約について

製品購入(ソフトウェア)の案件においてもシステム制約により契約期間の設定が必須となります。契約期間が伴わない契約の場合は、バイヤが当該項目に **「希望納入日～希望納入日」** を設定します。

<table>
  <tr>
    <td colspan="2">注文書: PO70000159</td>
<td><button>OK</button></td>
  </tr>
<tr>
    <td><button>オーダー確認を作成</button></td>
<td><button disabled>出荷通知を作成</button></td>
<td><button>請求書を作成</button></td>
  </tr>
<tr>
    <td colspan="3">
      <button>オーダー詳細</button> <button>オーダー履歴</button>
    </td>
  </tr>
<tr>
    <td colspan="3">
      <b>NTT DATA</b><br/>
      Trusted Global Innovator<br/><br/>
      <b>送信者:</b><br/>
      株式会社エヌ・ティ・ティ・データ<br/>
      NTT DATA Corporation<br/>
      日本<br/>
      135-6033 東京都 江東区 豊洲３の３の３ 豊洲センタービル（３３階）<br/>
      _Toyosucenter- Bld., 3-3-3, Toyosu<br/><br/>
      <b>受信者:</b><br/>
      株式会社エヌ・ティ・ティ・データ・カスタマサービス株式会社・テスト - TEST<br/>
      日本<br/>
      135-6033 東京都 江東区 豊洲センタービル（３３階）<br/>
      電話: <br/>
      FAX: <br/>
      電子メール: ariba_test_anid@kits.nttdata.co.jp
    </td>
  </tr>
<tr>
    <td colspan="3">
      <b>注文書</b><br/>
      (新規)<br/>
      PO70000159<br/>
      金額: ¥100,000 JPY<br/>
      バージョン: 1<br/>
      <button>オーダーを追跡</button>
    </td>
  </tr>
<tr>
    <td colspan="3">
      支払条件<br/>
      支払期間60日<br/><br/>
      その他の情報<br/>
      支払条件: 検収月の翌月末日払い, Paid at the end of the month following the acceptance inspection month<br/>
      会社コード: 9910030<br/>
      購買ユニット名: 株式会社エヌ・ティ・ティ・データ 技術本ＩＴＭ室 企画<br/><br/>
      

<table>
        <tr>
          <td>契約期間開始日 (Effective Date):</td>
<td>2021/12/31</td>
        </tr>
<tr>
          <td>契約期間終了日 (Expiration Date):</td>
<td>2021/12/31</td>
        </tr>
      </table>

      <br/>
      <blockquote>
        契約期間が伴わない場合は、<br/>
        「希望納入日～希望納入日」と設定される
      </blockquote>
      <br/>
      

<table>
        <tr>
          <td>有償期間開始日 (Start Date of the Paid Term (if There Is Any Free Term)) :</td>
<td>2021/04/01</td>
        </tr>
<tr>
          <td>基本契約書（日付）(Master Agreement Date):</td>
<td>2021/04/01</td>
        </tr>
      </table>

    </td>
  </tr>
</table>



---


# ２－１１．自動更新条件付き保守契約の変更契約発出について

自動更新条件付き保守契約では、契約期間が延長（更新）されるタイミングで変更契約が発出されます。  
変更契約に対するオーダー確認を実施ください。  

※新規注文と取り違えないようにご注意ください

---

<table>
  <tr>
    <td colspan="2">
      <button>オーダー確認を作成 ▼</button>
      <button>出荷通知を作成</button>
      <button>請求書を作成</button>
    </td>
  </tr>
<tr>
    <td colspan="2">
      <b>変更契約に対するオーダー確認を行います</b>
    </td>
  </tr>
<tr>
    <td>
      <b>NTT DATA</b><br/>
      Trusted Global Innovator
    </td>
<td>
      受信者：<br/>
      株式会社エヌ・ティ・ティ・ロジスコ - TEST<br/>
      日本<br/>
      135-6033 東京都 江東区<br/>
      豊洲センタービル（３３階）<br/>
      電話：<br/>
      FAX：<br/>
      電子メール：ariba_test_anid@kits.nttdata.co.jp
    </td>
  </tr>
<tr>
    <td colspan="2">
      送信者：<br/>
      株式会社エヌ・ティ・ティ・データ NTT DATA Corporation<br/>
      日本<br/>
      135-6033 東京都 Tokyo To 江東区 Koto Ku<br/>
      豊洲３の３の３ 豊洲センタービル Toyosucenter- Bld., 3-3-3, Toyosu
    </td>
  </tr>
<tr>
    <td colspan="2">
      支払条件<br/>
      支払期間60日<br/>
      その他の情報<br/>
      支払条件：検収月の翌月末日払い Paid at the end of the month following the acceptance inspection month<br/>
      会社コード：9910030
    </td>
  </tr>
<tr>
    <td colspan="2">
      (Overseas) Currency: 自動継続を行う（Renew Automatically）: はい
    </td>
  </tr>
<tr>
    <td colspan="2">
      契約期間開始日 (Effective Date) : 2021/11/22<br/>
      契約期間終了日 (Expiration Date) : 2021/12/31<br/>
      基本契約書（日付）(Master Agreement Date) : 2020/10/01
    </td>
  </tr>
<tr>
    <td colspan="2">
      監督員情報 (Supervisor Information) : 日比 健治（株式会社エヌ・ティ・ティ・データ 二公本 四公共事業部 企画 課長）
    </td>
  </tr>
<tr>
    <td colspan="2">
      自動継続を行うが「はい」の場合でもバイヤ側はシステムから期間延長分の変更契約を手動登録する
    </td>
  </tr>
</table>



---


# ２－１２．旧システムからの移行案件の注文情報の変更について

旧システムの注文データはAribaへの移行を行いません。旧システムの注文データへの変更は、新規注文に原契約との紐づけを行う情報を記載する形で発注します。以下項目にて識別ください。

<table>
  <tr>
    <td colspan="2">NTT DATA<br>Trusted Global Innovator</td>
    <td rowspan="4" style="border:1px solid black; text-align:center;">
      <b>注文書<br>(新規)<br>PO70002105<br>金額: ¥1,500,000 JPY<br>バージョン: 1</b>
    </td>
  </tr>
<tr>
    <td>送信者:<br>株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation<br>日本<br>135-6033 東京都 江東区 Koto Ku<br>豊洲３の３の３ 豊洲センタービル_Toyosucenter-Bld., 3-3-3, Toyosu</td>
<td>受信者:<br>（黒塗りで隠されています）</td>
  </tr>
<tr>
    <td>支払条件<br>支払期間60日</td>
<td>ルーティング状況: 送信済み</td>
  </tr>
</table>

> **注意**  
> 移行案件に対する変更注文でも、「（新規）」、「バージョン１」と表示されます。

---

<table>
  <tr>
    <td>
      <b>コメント</b><br>
      Comment Type:<br>
      General<br>
      Comment Body:<br>
      バージョン:1<br>
      発注事由:契約変更<br>
      注文受付番号: U22-151225<br>
      元注文書: PO70002102-1<br>
      基本統一伝票番号: T22-30065500<br>
      Comment By:<br>
      Comment Date:<br>
      2022-05-25T17:20:24-07:00<br>
      → 2022年5月26日（木曜日）午前9:20 GMT+09:00
    </td>
  </tr>
</table>

* 「バージョン１」だが、**発注事由：契約変更、元注文書の表示がある**
* **注文受付番号**を共有しているため、同番号をキーとして原契約との紐づけが可能

---

<table>
  <tr>
    <td>
      GenericDetail:<br>
      変更注文（新規打ち直し）に「1_はい_Yes」が表示される
    </td>
  </tr>
</table>

© 2022 NTT DATA Corporation


---


# ２－１３．初期移行案件に対する取消注文について

* 新購買システムリリース後の初期移行案件に対する取消注文はNTTデータ購買部担当より新購買システム外で注文書を送付いたします。
* なお、新購買システム外での注文書の送信方法（FAXまたは郵送）については取消対象注文の注文時の送信方法に基づきます。

> ※本対応は2022年7月リリースにおいて、Aribaに対する注文データの移行を行わないことに伴う措置です


---


# ２－１４．緊急修理の注文書上の表示について_1/2

緊急修理の新規契約では、契約区分に「2_概算額」の記載があることを確認ください。  
なお、契約区分が概算額のままだと請求登録を実施できません。請求登録時に契約区分：確定額の変更注文書が届いていない場合は、発注元会社に連絡ください。

> AribaNetwork オーダー画面

<table>
  <tr>
    <td colspan="2">■その他<br>NTTデータグループから貴社（受信者）への発注取引は、単価基本契約書に基づく発注取引を除き、NTTデータマネジメントサービス株式会社が契約処理を代行しています。<br>■Others<br>NTT DATA MANAGEMENT SERVICE Corporation take over the contract procedure except the transaction of Unit Price Contract on behalf of NTT DATA as an outsourcing firm.</td>
  </tr>
<tr>
    <td>変更注文（新規打ち直し）(Order Remake)：</td>
<td>0_いいえ_No</td>
  </tr>
<tr>
    <td>契約件名(Contract Name)</td>
<td>緊急修理 20220112</td>
  </tr>
<tr>
    <td>契約区分（Contract Category）</td>
<td><code>2_概算額_Approximate amount</code></td>
  </tr>
<tr>
    <td>概算額での注文理由(Reason for Ordering with an Approximate Amount)</td>
<td>1_修理完了後でなければ、かかった金額が確定しないため。修繕の場合は契約開始日から60日以内に確定させる。</td>
  </tr>
<tr>
    <td>契約条件の取扱い(Handling of the Terms of the Contract)</td>
<td>
      1_（修繕の場合）1.（契約成立）本注文書の受領後翌営業日までに乙からの拒否の意思表示がない場合又は乙が作業着手した場合は、乙は本注文を承諾したものとみなし、契約が成立したものとする。（以下、「本契約」という。）  
      2.（瑕疵担保責任）乙は、作業完了後、作業内容に瑕疵が発見された場合には、作業完了日から起算して1年間、無償にてその瑕疵を修補し、甲に生じた損害を賠償するものとする。  
      3.（機密保持）乙は、本契約の履行に関し、知り得た甲の技術上、営業上その他業務上の情報であって、機密である旨表示された情報を善良なる管理者の注意をもって管理・保管するものとし第三者に公表又は漏洩してはならないものとする。  
      4.（再委託の禁止）乙は、あらかじめ甲の書面による承諾がない限り、作業の全部又は一部を第三者に請け負わせてはならないものとする。ただし、甲が緊急と認めた場合は、事前の甲への通知で足りるものとする。  
      5.（損害賠償）甲又は乙は、相手方に損害を与えた場合、通常の損害を賠償するものとする。但し、当該損害の発生を予見又は予見しえた場合には、特別の事情から生じた損害についても賠償するものとする。  
      6.（解除）乙の責に帰すべき事由により、希望実施期間を相当期間経過しても作業を完了する見込みがないと認められるとき、甲は通知により本契約の全部または一部を解除できるものとする。  
      7.（存続条項）本契約終了後も、2項（瑕疵担保責任）、3項（機密保持）、5項（損害賠償）は効力を有するものとする。
    </td>
  </tr>
<tr>
    <td>契約締結の注意事項(Precautions concerning while concluding a contract)</td>
<td>契約条件は本帳票に記載した条件を除き以下の通りとする。_T&C shall be as follows excluding the terms described in this order.</td>
  </tr>
<tr>
    <td>契約条件（Terms and Conditions）</td>
<td>2_調整済の契約書に定める条件_Terms and conditions of the adjusted contract agreement</td>
  </tr>
<tr>
    <td>契約期間開始日(Effective Date)</td>
<td>2022/02/01</td>
  </tr>
<tr>
    <td>契約期間終了日(Expiration Date)</td>
<td>2022/04/30</td>
  </tr>
</table>

> 緊急修理案件で新規の場合には契約区分が「概算額」になっている



---


# ２－１４．緊急修理の注文書上の表示について_２/2

土日祝日等で緊急修理を行った際、購買システム外で緊急修理の書面の注文書（所定の様式）を送付いたします。後日、改めてAribaで注文書を送付しますが、紐づけのためにバイヤが金額補足欄に「●●年●●月の注文に対する確定注文」である旨を記入しますので、確認ください。

> AribaNetwork オーダー画面

<table>
  <thead>
    <tr>
      <th colspan="2">GenericDetail</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>納入物がある（There Are Deliverables）:</td>
<td>いいえ</td>
    </tr>
<tr>
      <td>修理/修繕の対象（製品名・型番/実施内容）<br>(Repair Subject (Product Name or Model Number/Repair Contents)) :</td>
<td>緊急修理 テスト20220112</td>
    </tr>
<tr>
      <td>その他の情報</td>
<td></td>
    </tr>
<tr>
      <td>購入申請明細番号:</td>
<td>1</td>
    </tr>
<tr>
      <td>申請者:</td>
<td>安部 敬介（ＮＴＴデータ／ＣＯ統本 ＩＴＭ室 企画／ＣＯ統本 ＩＴＭ室 企画 ／課長／dmyshiken@nttdata.co.jp）</td>
    </tr>
<tr>
      <td>申請番号:</td>
<td>PR299434</td>
    </tr>
<tr>
      <td>金額補足欄 (Amount Description):</td>
<td>●●年●●月の緊急注文に対する確定注文書</td>
    </tr>
<tr>
      <td>支払方法 (Payment Method):</td>
<td>1_現金払い_Cash payment</td>
    </tr>
<tr>
      <td>契約締結方法 (Method of concluding a contract):</td>
<td>1_注文書_PurchaseOrderOnly</td>
    </tr>
<tr>
      <td>支払条件・検収条件 (Payment conditions / Acceptance conditions):</td>
<td>8_分割支払（不定期）_Irregular payment</td>
    </tr>
<tr>
      <td>分類ドメイン:</td>
<td>custom</td>
    </tr>
<tr>
      <td>分類コード:</td>
<td>020401</td>
    </tr>
  </tbody>
</table>



---


# ３．注文承諾（オーダー確認）実施方法

* ３－１．オーダー確認実施業務フロー
* ３－２．オーダー通知メール
* ３－３．オーダー確認画面表示手順 -通知メール-
* ３－４．オーダー確認画面表示手順 -Ariba-
* ３－５．コラボレーション依頼画面よりオーダーを検索する方法
* ３－６．オーダー確認実施手順
* ３－７．オーダー確認後にご対応いただきたいこと
* ３－８．オーダー状況
* ３－９．オーダーの修正・却下
* ３－１０．オーダー表示の一覧をExcel形式で出力する
* ３－１１．監督員変更の場合の注文請書の要否について
* ３－１２．システム上変更契約時に編集できない項目への対応について
* ３－１３．注文情報画面のコメント掲載内容について
* ３－１４．注文金額の「（概算）」表示について
* ３－１５．注文書の表示項目について


---


# ３－１．オーダー確認実施業務フロー

オーダーを受領し、確認・提出するまでの標準的な業務フローをご案内します。

<table>
  <thead>
    <tr>
      <th>バイヤ</th>
      <th>サプライヤ</th>
      <th>説明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">
        <button>発注</button>
      </td>
<td></td>
<td>コラボレーションした内容でオーダーが発注されます</td>
    </tr>
<tr>
      <td>
        <button>通知メール受領・確認</button>
      </td>
<td>オーダーの発出を通知するメールが届きます</td>
    </tr>
<tr>
      <td>
        <button>Aribaログイン</button>
      </td>
<td>
        メールに記載されているURLからAribaにログインします<br/>
        ※メールを経由せずに直接Aribaにログインしてオーダーを確認することもできます
      </td>
    </tr>
<tr>
      <td>
        <button>オーダー確認・提出</button>
      </td>
<td>
        コラボレーションとオーダーの内容に相違がないことを確認し、オーダー確認を実施します<br/>
        ※注文を承諾します
      </td>
    </tr>
<tr>
      <td>
        <button style="background-color:#cce5ff;">通知メール受領・確認</button>
      </td>
<td>バイヤはサプライヤよりオーダー確認の通知メールを受領します</td>
    </tr>
  </tbody>
</table>



---


# ３－２．オーダー通知メール

オーダーが発注されると通知メールが発出されます。通知メールにはオーダーの詳細画面へのURLが記載されています。メールを経由せずに直接Aribaにログインしてオーダーを確認することもできます。

## 通知メールサンプル

POOOOO ,AN-ORD-EID#prod#6a62mneyfblalvwam#5#AN-PO-CLB#  
8VsRzoa+y7ECFWze3Aad8qVro0AM/us6ac8bHOCmZo9LVUIFApXYkREGpw84yLOlVrXxjVgfMyuCm5fK7amX3r29fVVuI

このメッセージは返信可能です。返信は、Ariba Network または他の Ariba クラウドサービスによって適切な受信者に送信され、対応するドキュメントにリンクされます。SAP Ariba では、https://service.ariba.com/w/collab-platform/common/tou/ja/MessagingPolicy.html のポリシーに従って連絡先情報（電子メールアドレスおよび名前）を保存します。このメッセージに返信することにより、ポリシーの条件に同意することになります。

AN-ORD-EID#prod#6a62mneyfblalvwam#5#AN-PO-CLB#8VsRzoa+y7ECFWze3Aad8qVro0AM/us6ac8bHOCmZo9LVUIFApXYkREGpw84yLOIVrXxjVgfMyuCm5fK7amX3r29fVVul7h4K85j0Cv/YkGs1ooq/UeJ1pdtfoleiupaTU7oB6n1Ht8z2Tiz59Hnew==#

Ariba Network 受信トレイに **新規オーダーがあります**。次のURLをクリックすると、オーダーを確認し、オーダーの状況を更新することができます:  
https://[URL省略]

---

> ※通知メールの設定手順に関しては「アカウント設定ガイド」をご参照ください

> ※変更契約に関するオーダー通知メールの場合、「変更されたオーダー」と記載されます

> Aribaのオーダー確認画面へのリンクが記載されてます  
> ※リンクからの確認手順は本手引書「３－３．オーダー確認画面表示手順 -通知メール-」をご参照ください



---


# ３－３．オーダー確認画面表示手順 -通知メール- _1/2

通知メールに記載されたURLからAribaのオーダー内容を確認する手順をご案内します。

1. オーダー通知メールを開き、記載されたURLを押下します

2. Aribaサプライヤログイン画面が表示されます。「ユーザー名」、「パスワード」を入力し、ログインします  
　※ログイン手順の詳細は「Ariba利用手引書_共通編」をご参照ください

---

### Aribaサプライヤログイン画面

<table>
  <tr>
    <td>ユーザー名</td>
  </tr>
<tr>
    <td>パスワード</td>
  </tr>
<tr>
    <td><button>ログイン</button></td>
  </tr>
</table>

> 「ユーザー名」、「パスワード」を入力し、「ログイン」を押下します

---

The start of something big  
Ariba Network is now part of SAP Business Network. Learn more about this first step in an exciting journey toward a unified, collaborative, and intelligent network.



---


# ３－３．オーダー確認画面表示手順 -通知メール- _2/2

3. ログインに成功すると通知を受けたオーダーが表示されます。内容をご確認ください

<table>
  <tr>
    <td colspan="4">注文書: PO10251251</td>
<td><button>完了</button></td>
  </tr>
<tr>
    <td><button>オーダー確認を作成 ▼</button></td>
<td><button disabled>出荷通知を作成</button></td>
<td><button>請求書を作成</button></td>
<td></td>
<td>
      <button>ダウンロード</button>
      <button>印刷</button>
      <button>その他</button>
    </td>
  </tr>
<tr>
    <td>オーダー詳細</td>
<td><a href="#">オーダー履歴</a></td>
    <td colspan="3"></td>
  </tr>
</table>

NTT DATA  
Trusted Global Innovator

<table>
  <tr>
    <td>
      <b>送信者:</b><br>
      株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation<br>
      日本<br>
      135-6033 東京都 Tokyo To 江東区 Koto Ku<br>
      豊洲 3の3の3 豊洲センタービル_Toyosucenter- Bld., 3-3-3, Toyosu<br>
      +81 (050) 55469064<br>
      BA
    </td>
<td>
      <b>受信者:</b><br>
      株式会社エヌ・ティ・ティ・ロジスコ - TEST<br>
      日本<br>
      135-6033 東京都 江東区<br>
      豊洲 豊洲センタービル（３３階）<br>
      電話: <br>
      FAX: <br>
      ariba_test_anid@kits.nttdata.co.jp
    </td>
<td>
      <b>注文書</b><br>
      (新規)<br>
      PO10251251<br>
      金額: ¥10,000 JPY<br>
      バージョン: 1
    </td>
  </tr>
</table>

<table>
  <thead>
    <tr>
      <th>明細番号</th>
      <th>納入日程行の数</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>返品</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td></td>
<td>SC251-T039110<br>【単価契約】オーディオカンファレンス</td>
<td>サービス</td>
<td>1 (月額)</td>
<td></td>
<td>2021年11月9日</td>
<td>¥10,000 JPY</td>
<td>¥10,000 JPY</td>
<td>¥1,000 JPY</td>
<td><a href="#">詳細</a></td>
    </tr>
  </tbody>
</table>

<small>
オーダーの送信日時: 2021年11月9日 (火曜日) 午後 5:04 GMT+09:00  
Ariba Network での受信日時: 2021年11月9日 (火曜日) 午後 5:04 GMT+09:00  
この注文書の送信者は NTT DATA AN01412508927-T であり、Ariba Network が配送しました。
</small>

<table>
  <tr>
    <td>小計: ¥10,000 JPY</td>
  </tr>
<tr>
    <td>税合計 (概算): ¥1,000 JPY</td>
  </tr>
<tr>
    <td>合計 (概算): ¥11,000 JPY</td>
  </tr>
</table>

<table>
  <tr>
    <td><button>オーダー確認を作成 ▼</button></td>
<td><button disabled>出荷通知を作成</button></td>
<td><button>請求書を作成</button></td>
<td></td>
<td>
      <button>ダウンロード</button>
      <button>印刷</button>
      <button>その他</button>
    </td>
  </tr>
</table>

<button>完了</button>


---


# ３－４．オーダー確認画面表示手順 -Ariba-_1/3

通知メールを経由せずに、Aribaから直接オーダー内容を確認することもできます。

1. Aribaにログインし、「オーダー」タブを押下します

SAP Business Network エンタープライズアカウント

ホーム　ビジネスチャンス　ワークベンチ　**オーダー**　履行　請求書　支払い　カタログ　レポート　メッセージ

「オーダー」を押下します

2. 表示されたサブメニューから「注文書」を押下します

ホーム　ビジネスチャンス　ワークベンチ　オーダー　履行　請求書　支払い　カタログ　レポート　メッセージ

「注文書」を押下します


---


# ３－４．オーダー確認画面表示手順 -Ariba-_2/3

3．「注文書」画面が表示されます。対象オーダーの「オーダー番号」を押下します

<table>
  <thead>
    <tr>
      <th colspan="9">注文書</th>
    </tr>
<tr>
      <th>注文書</th>
      <th>確認対象品目</th>
      <th>出荷対象品目</th>
      <th>返品品目</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="4">
        <details>
          <summary>検索フィルタ</summary>
        </details>
      </td>
    </tr>
<tr>
      <td colspan="9">オーダー/リリース (100+)</td>
    </tr>
<tr>
      <th>種類</th>
      <th>オーダー番号</th>
      <th>バージョン</th>
      <th>顧客</th>
      <th>照会</th>
      <th>出荷先住所</th>
      <th>発注元住所</th>
      <th>コラボレーション依頼</th>
    </tr>
<tr>
      <td>オーダー</td>
<td>
        <button>PO〇〇〇〇〇</button>
      </td>
<td>1</td>
<td>■■■■■</td>
<td>■■■■■</td>
<td>未指定</td>
<td>PRO〇〇〇-RO〇〇〇</td>
<td></td>
    </tr>
  </tbody>
</table>

> 「オーダー番号」を押下します



---


# ３－４．オーダー確認画面表示手順 -Ariba- _3/3

4．通知を受けたオーダーが表示されます。内容をご確認ください。

<table>
  <tr>
    <td colspan="4">注文書: PO10251251</td>
<td><button>完了</button></td>
  </tr>
<tr>
    <td><button>オーダー確認を作成 ▼</button></td>
<td><button disabled>出荷通知を作成</button></td>
<td><button>請求書を作成</button></td>
<td></td>
<td></td>
  </tr>
<tr>
    <td>オーダー詳細</td>
<td><a href="#">オーダー履歴</a></td>
    <td colspan="3"></td>
  </tr>
</table>

## NTT DATA  
Trusted Global Innovator

送信者:  
株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation  
日本  
135-6033 東京都 江東区  
豊洲３の３の３ 豊洲センタービル, Toyosucenter- Bld., 3-3-3, Toyosu  
電話: +81 (050) 55469064  

受信者:  
株式会社エヌ・ティ・ティ・ロジスコ - TEST  
日本  
135-6033 東京都 江東区  
豊洲センタービル（３３階）  
電話:  
FAX:  
電子メール: ariba_test_anid@kits.nttdata.co.jp  

注文書 (新規)  
PO10251251  
金額: ¥10,000 JPY  
バージョン: 1  

<table>
  <thead>
    <tr>
      <th>明細番号</th>
      <th>納入日程行の数</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>返品</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td></td>
<td>SC251-T039110</td>
<td>サービス</td>
<td>1 (月額)</td>
<td></td>
<td>2021年11月9日</td>
<td>¥10,000 JPY</td>
<td>¥10,000 JPY</td>
<td>¥1,000 JPY</td>
<td><a href="#">詳細</a></td>
    </tr>
  </tbody>
</table>

【単価契約】オーディオカンファレンス

オーダーの送信日時: 2021年11月9日 (火曜日) 午後 5:04 GMT+09:00  
Ariba Network での受信日時: 2021年11月9日 (火曜日) 午後 5:04 GMT+09:00  
この注文書の送信者は NTT DATA AN01412508927-T であり、Ariba Network が配送しました。

<table>
  <tr>
    <td>小計:</td>
<td>¥10,000 JPY</td>
  </tr>
<tr>
    <td>税合計 (概算):</td>
<td>¥1,000 JPY</td>
  </tr>
<tr>
    <td>合計 (概算):</td>
<td>¥11,000 JPY</td>
  </tr>
</table>

<table>
  <tr>
    <td><button>オーダー確認を作成 ▼</button></td>
<td><button disabled>出荷通知を作成</button></td>
<td><button>請求書を作成</button></td>
<td></td>
<td><button>完了</button></td>
  </tr>
</table>



---

３－５．コラボレーション依頼画面よりオーダーを検索する方法

   コラボレーションを実施した案件に限り、注文書は「オーダー＞注文書」画面からだけではなく、「ビジネスチャンス
   ＞コラボレーション依頼」画面からも参照可能です。コラボレーション依頼画面では案件の「タイトル」を参照し、
   対象の注文書を探すことができます。
   ※PO番号による検索はできません。最新の注文書を参照する場合は項目「注文書」を降順でソートしてください。

   ≥

     088 5/TO                                                   (no value)                          V
     111809:                      I                             (no value)                          V
                 303              E
     8 148                         V
                 20713-202726

                                                                 #6014# 100                          V  1 Utyr

                                                    「注文書」を降順でソート                                        $^{-}$ 1  V >>

   1             511J6                              168                                       1R                  A
    PR365220                           NTT DATA     20207228     PO1 01 41538  ¥60000 JPY     t4170
    R2402                                           11:06:44                                  U\r
    PR363194-                          NTT DATA     202716       PO1 01 40839  ¥300 JPY       117
    R2164                                          3:20:34                                    U\qr$
    PR362818                           NTT DATA     20207168     PO1 01 40835  ¥300 JPY       117
    R2089                                          9:00:40                                    U\qr}$
    PR362817-                          NTT DATA     20207168     PO1 01 40751  #1 200 JPY     17
                                                    9:0915

   © 2022 NTT DATA Corporation                      36

---


# ３－６．オーダー確認実施手順_1/8

オーダー確認の実施手順をご案内します。  
※建設業法対象工事の案件は、CECTRUST-Light上で契約締結するため、Aribaでのオーダー確認は不要です。（本手順省略可能）  
なお、Aribaでオーダー確認を実施した場合でも、バイヤへの連絡は不要です。

1. 表示された「オーダー詳細」の「支払条件」から「さらに表示」を押下します  
※添付ファイルがある場合は内容を確認します

---

SAP Business Network

注文書: PO70000015

[画面イメージ]  
- 「オーダー詳細」タブが選択されている  
- 「支払条件」の横に「さらに表示」ボタンがある  
- 添付ファイル欄にファイル名（例: t.txt (text/plain)）が表示されている（存在する場合）

---

NTT DATA  
Trusted Global Innovator

送信者:  
株式会社エヌ・ティ・ティ・データ NTT DATA Corporation  
日本  
135-6033 東京都江東区豊洲3の3の3 豊洲センタービル, Toyosucenter-Bld., 3-3-3, Toyosu

注文者:  
PO70000015  
金額: ¥600 JPY  
バージョン: 1

支払条件:  
ZOOR Paid at the end of the month following the acceptance inspection month

---

> 「さらに表示」を押下します  
> ※（存在する場合）添付ファイルを確認します



---


# ３－６．オーダー確認実施手順_2/8

2. 「その他の情報」の詳細が表示されます。表示された「オーダー詳細」画面内容がコラボレーション時と相違ない旨を確認します。  
※添付ファイルはコラボレーション時と異なることがあります。 例：見積書はオーダーには添付されません

---

注文書: PO10251195

<table>
  <tr>
    <td>
      <button>オーダー確認を作成 ▼</button>
      <button>出荷通知を作成</button>
      <button>請求書を作成</button>
    </td>
  </tr>
</table>

---

<table>
  <tr>
    <td>送信者:</td>
<td>株式会社エヌ・ティ・ティ・データ北海道 NTT DATA HOKKAIDO CORPORATION</td>
  </tr>
<tr>
    <td>住所:</td>
<td>060-0002 北海道札幌市中央区北2条西4丁目1番地 北海道ビルディング Hokkaido Building, 4-1, Kita 2 Jonishi, Chuo Ku</td>
  </tr>
<tr>
    <td>電話:</td>
<td>+81 (011) 2817011</td>
  </tr>
</table>

---

<table>
  <tr>
    <td>注文書 (新規)</td>
<td>PO10251195</td>
  </tr>
<tr>
    <td>金額:</td>
<td>¥10,001 JPY</td>
  </tr>
<tr>
    <td>バージョン:</td>
<td>1</td>
  </tr>
</table>

---

> ※添付ファイルはコラボレーション時と異なることがあります。  
> 例：見積書はオーダーには添付されません

---

<button>OK</button>

---

SAP © 2021 SAP SE or an SAP affiliate company. All rights reserved.

© 2022 NTT DATA Corporation


---


# ３－６．オーダー確認実施手順_3/8

3. 表示内容の確認後、「明細」から「詳細」を押下します

<table>
  <thead>
    <tr>
      <th>出荷先</th>
      <th>請求先</th>
      <th>届け先</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        株式会社エヌ・ティ・ティ・データ████████████<br>
        CORPORATION<br>
        日本<br>
        060-0002 北海道████████████<br>
        中央区北２条████████████████████a<br>
        2 Jonishi, Chuo Ku<br><br>
        出荷先コード: PLT9990520<br>
        電話: +81 (011) 2817011<br>
        電子メール: xxxxxxxxxx@nttdata-hokkaido.co.jp
      </td>
<td>
        株式会社エヌ・ティ・ティ・データ████████████<br>
        CORPORATION<br>
        日本<br>
        060-0002 北海道████████████<br>
        中央区北２条████████████████████<br>
        2 Jonishi, Chuo Ku<br><br>
        電話: +81 (011) 2817011
      </td>
<td>
        テスト鈴木████<br>
        株式会社エヌ・ティ・ティ・データ████████████████████<br>
        CORPORATION
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="12">明細</th>
    </tr>
<tr>
      <th>明細番号</th>
      <th>納入日程行の数</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>返品</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
      <th> </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td></td>
<td>SC146-020102<br>維持フェーズにおける委託契約、システム開発を伴わない運用保守・BPO・コールセンター</td>
<td>サービス</td>
<td>1（金額補足欄を参照）</td>
<td>1</td>
<td>2021年9月21日</td>
<td>¥10,001 JPY</td>
<td>¥10,001 JPY</td>
<td>¥1,000 JPY</td>
<td><button>詳細</button></td>
    </tr>
  </tbody>
</table>

> オーダーの送信日時: 2021年9月21日 (火曜日) 午後 4:37 GMT+09:00  
> Ariba Network での受信日時: 2021年9月21日 (火曜日) 午後 4:37 GMT+09:00  
> この注文書の送信者は NTT DATA AN01412508927-T であり、Ariba Network が配送しました。

> 「詳細」を押下します

<table>
  <tbody>
    <tr>
      <td>小計:</td>
<td>¥10,001 JPY</td>
    </tr>
<tr>
      <td>請求合計:</td>
<td>¥22,113 JPY</td>
    </tr>
<tr>
      <td>税合計 (概算):</td>
<td>¥1,000 JPY</td>
    </tr>
<tr>
      <td>合計 (概算):</td>
<td>¥11,001 JPY</td>
    </tr>
  </tbody>
</table>



---


# ３－６．オーダー確認実施手順_4/8

4．「明細」の詳細が表示されます。内容をご確認ください

<table>
  <thead>
    <tr>
      <th>明細番号</th>
      <th>納入日程行の数</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>返品</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td></td>
<td>SC98-010103<br>事務用品・什器類の購入</td>
<td>サービス</td>
<td></td>
<td>1 (個)</td>
<td>2021年11月2日</td>
<td>¥600 JPY</td>
<td>¥600 JPY</td>
<td>¥60 JPY</td>
<td><a href="#">概要</a></td>
    </tr>
  </tbody>
</table>

**状況**  
1 - 確認済み・新しい日付（完了予定日: 2021年11月18日）

<table>
  <thead>
    <tr>
      <th>税カテゴリ</th>
      <th>税率(%)</th>
      <th>課税対象金額</th>
      <th>税額</th>
      <th>課税地</th>
      <th>説明</th>
      <th>免除の詳細</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>消費税</td>
<td>10</td>
<td>¥600 JPY</td>
<td>¥60 JPY</td>
<td>72_外税10%仕入</td>
<td>Tax excluded from the price(10%)</td>
<td></td>
    </tr>
  </tbody>
</table>

**GenericDetail**  
品目情報（要求内容・品名）: テスト鈴木様一式検収１  
保守パックを含む: いいえ

---

**その他の情報**

<table>
  <tbody>
    <tr>
      <td>購入申請明細番号：</td>
<td>1</td>
    </tr>
<tr>
      <td>申請者：</td>
<td>新井 昭子（NTTデータ/テレネ モバイル事業部/テレネ モバイル事業部 / 事業部長 / dmyshiken@nttdata.co.jp）</td>
    </tr>
<tr>
      <td>申請番号：</td>
<td>PR55</td>
    </tr>
<tr>
      <td>支払方法 (Payment Method)：</td>
<td>1_現金払い_Cash payment</td>
    </tr>
<tr>
      <td>契約締結方法 (Method of concluding a contract)：</td>
<td>1_注文書_PurchaseOrderOnly</td>
    </tr>
<tr>
      <td>支払条件・検収条件 (Payment conditions / Acceptance conditions)：</td>
<td>1_一括支払（固定額）_Lump-sum payment (fixed)</td>
    </tr>
<tr>
      <td>分類ドメイン：</td>
<td>custom</td>
    </tr>
<tr>
      <td>分類コード：</td>
<td>010103</td>
    </tr>
  </tbody>
</table>

オーダーの送信日時: 2021年11月2日 (火曜日) 午前 9:54 GMT+09:00  
Ariba Network での受信日時: 2021年11月2日 (火曜日) 午前 9:54 GMT+09:00  
この注文書の送信者は NTT DATA Admin-S - TEST4TH AN01725546562-T であり、Ariba Network が配送しました。

<table>
  <tbody>
    <tr>
      <td>小計：</td>
<td>¥600 JPY</td>
    </tr>
<tr>
      <td>税合計（概算）：</td>
<td>¥60 JPY</td>
    </tr>
<tr>
      <td>合計（概算）：</td>
<td>¥660 JPY</td>
    </tr>
  </tbody>
</table>



---


# ３－６．オーダー確認実施手順_5/8

5. オーダー内容に問題がないことを確認のうえ、「オーダー確認の作成」を押下し、表示されるサブメニューから「オーダー全体の確認」を押下します

---

SAP Business Network エンタープライズアカウント

注文書: PO70000020

| 操作手順 | 説明                         |
|----------|------------------------------|
| ①       | 「オーダー確認の作成」を押下します |
| ②       | 表示されるサブメニューから「オーダー全体の確認」を押下します |

---

NTT DATA  
Trusted Global Innovator

送信者:  
株式会社エヌ・ティ・ティ・データ NTT DATA Corporation  
日本  
135-6033 東京都 江東区 豊洲３の３の３ 豊洲センタービル Toyosucenter-Bld., 3-3-3, Toyosu

---

注文書 (新規)  
PO70000020  
金額: $1,000,000.00 USD  
バージョン: 1

---

[OK] ボタン

---

© 2022 NTT DATA Corporation


---


# ３－６．オーダー確認実施手順_6/8

6．「オーダー全体の確認」画面が表示されますので、「次へ」を押下します

<table>
  <thead>
    <tr>
      <th colspan="2">注文書の確認</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="width: 20%;">
        <ol>
          <li>オーダー全体の確認</li>
          <li>オーダー確認の提出</li>
        </ol>
      </td>
<td>
        <b>オーダー確認のヘッダー</b><br>
        オーダー確認番号：<input type="text" /> <br>
        関連注文書番号：PO70000020<br>
        顧客：NTT DATA Admin-S - TEST4TH<br>
        サプライヤ参照用番号：<input type="text" /><br><br>

        <b>追加情報</b><br>
        $[OCNotification_label]In order to confirm receipt of this order, please be sure to press "submit" button on the order confirmation submission screen. However, please note that the agreement will not be concluded<br><br>

        <b>出荷および税に関する情報</b><br>
        完了予定日：<input type="text" />　税額（概算）：<input type="text" /><br>
        コメント：<br>
        <textarea rows="3" cols="50"></textarea><br><br>

        <b>明細</b><br>
        

<table>
          <thead>
            <tr>
              <th>明細番号</th>
              <th>品番 / 説明</th>
              <th>種類</th>
              <th>数量（単位）</th>
              <th>希望納入日</th>
              <th>単価</th>
              <th>小計</th>
              <th>税</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>1</td>
<td>SC134-120110<br>海外仕入先とのイベント・セミナー・運送・印刷などの委託契約 Consignment contracts for events, seminars, transportation, printing, etc. with overseas suppliers</td>
<td>サービス</td>
<td>1（金額補足欄を参照）</td>
<td>2021年12月31日</td>
<td>$1,000,000.00 USD</td>
<td>$1,000,000.00 USD</td>
<td>$0.00 USD</td>
            </tr>
          </tbody>
        </table>

      </td>
    </tr>
  </tbody>
</table>

> 「次へ」を押下します

[次へ] ボタン（青色）が画面右上に表示されている。



---


# ３－６．オーダー確認実施手順_7/8

7．「オーダー確認の提出」画面が表示されます。「提出」を押下します

<table>
  <thead>
    <tr>
      <th colspan="2">注文書の確認</th>
      <th colspan="7"></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>①</td>
<td>オーダー全体の確認</td>
      <td colspan="7"></td>
    </tr>
<tr>
      <td>②</td>
<td>オーダー確認の提出</td>
      <td colspan="7"></td>
    </tr>
  </tbody>
</table>

## オーダー確認の更新

オーダー確認番号：無題 2021/11/18  
サプライヤ参照用番号：

<table>
  <thead>
    <tr>
      <th>明細番号</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>数量（単位）</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td>SC134-120110<br>海外仕入先とのイベント・セミナー・運送・印刷などの委託契約_Consignment contracts for events, seminars, transportation, printing, etc. with overseas suppliers<br>現在のオーダー状況:<br>1 確認済み: 特記なし</td>
<td>サービス</td>
<td>1（金額補足欄を参照）</td>
<td>2021年12月31日</td>
<td>$1,000,000.00 USD</td>
<td>$1,000,000.00 USD</td>
<td>$0.00 USD</td>
    </tr>
  </tbody>
</table>

> 「提出」を押下します

[前へ] [提出] [終了]



---


# ３－６．オーダー確認実施手順_8/8

8. 「オーダー詳細」画面が再表示されます。「OK」を押下して、処理を終了します

<table>
  <thead>
    <tr>
      <th colspan="4">注文書: PO70000020</th>
      <th><button>OK</button></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2">
        <button>オーダー確認を作成 ▼</button>
        <button>出荷通知を作成</button>
        <button>請求書を作成</button>
      </td>
      <td colspan="3"></td>
    </tr>
<tr>
      <td><b>オーダー詳細</b></td>
<td><a href="#">オーダー履歴</a></td>
      <td colspan="3"></td>
    </tr>
<tr>
      <td colspan="5">
        <b>NTT DATA</b><br/>
        Trusted Global Innovator
      </td>
    </tr>
<tr>
      <td colspan="2">
        送信者:<br/>
        株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation<br/>
        日本<br/>
        135-6033 東京都 Tokyo To 江東区 Koto Ku<br/>
        豊洲３の３の３ 豊洲センタービル_Toyosucenter-Bld., 3-3-3, Toyosu
      </td>
      <td colspan="2" rowspan="2" style="background-color:#000000;"></td>
<td>
        注文者<br/>
        (確認済み)<br/>
        PO70000020<br/>
        金額: $1,000,000.00 USD<br/>
        バージョン: 1
      </td>
    </tr>
<tr>
      <td colspan="2">
        支払条件<br/>
        支払期間7日
      </td>
<td>
        ルーティング状況: 受信確認済み<br/>
        関連ドキュメント: 無題 2021/11/18<br/>
        仕入請求書: 2021/11/1
      </td>
    </tr>
<tr>
      <td colspan="5"><b>明細</b></td>
    </tr>
<tr>
      <th>明細番号</th>
      <th>納入日履行の数</th>
      <th>品番 / 説明</th>
      <th>種類</th>
      <th>返品</th>
      <th>数量 (単位)</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
    </tr>
<tr>
      <td>1</td>
<td>1</td>
<td>SC134-120110</td>
<td>サービス</td>
<td>1 (金額指定欄を参照)</td>
<td></td>
<td>2021年12月31日</td>
<td>$1,000,000.00 USD</td>
<td>$1,000,000.00 USD</td>
<td>$0.00 USD</td>
<td><a href="#">詳細</a></td>
    </tr>
<tr>
      <td colspan="11">
        海外仕入先とのイベント・セミナー・運送・印刷などの委託契約_Consignment contracts for events, seminars, transportation, printing, etc. with overseas suppliers
      </td>
    </tr>
<tr>
      <td colspan="11" style="font-size: smaller;">
        オーダーの送信日時: 2021年11月11日(木曜日) 午後 5:20 GMT+09:00<br/>
        Ariba Networkでの受信日時: 2021年11月11日(木曜日) 午後 5:20 GMT+09:00<br/>
        この注文書の送信者はNTT DATA Admin-S - TEST4TH AN01725546562-Tであり、Ariba Networkが配送しました。
      </td>
    </tr>
<tr>
      <td colspan="8" style="text-align: right;">
        小計: $1,000,000.00 USD<br/>
        税合計(概算): $0.00 USD<br/>
        合計(概算): $1,000,000.00 USD
      </td>
    </tr>
<tr>
      <td colspan="5">
        <button>オーダー確認を作成 ▼</button>
        <button>出荷通知を作成</button>
        <button>請求書を作成</button>
      </td>
      <td colspan="3"></td>
<td><button>OK</button></td>
    </tr>
  </tbody>
</table>

> 「OK」を押下します



---


# ３－７．オーダー確認後にご対応いただきたいこと

* 人材派遣の場合、受注後にe-staffingの契約登録が必要になります。ただし、契約締結の行為自体はAribaのオーダー確認に基づいて実施をお願い致します。

* CECTRUST-Light登録のサプライヤについては、商品分類：建業法工事の案件に限り、発注後にCECTRUST-Lightで契約業務（注文書の受領、契約締結）を実施ください。
  - CECTRUST-Light の操作方法は以下URLにて参照いただけます。  
  https://www.construction-ec.com/cectrust-light/manual/index.html


---


# ３－８．オーダー状況_1/3

画面表示項目の「オーダー状況」では、オーダー確認の対応要否を確認できます。  
オーダー状況はオーダー/リリース画面、オーダー詳細画面でご確認いただけます。  
なお、オーダー確認を実施する前のオーダー状況名は新規契約と変更契約とで異なっています。

<table>
<thead>
<tr>
  <th></th>
  <th>オーダー確認前</th>
  <th>オーダー確認後</th>
</tr>
</thead>
<tbody>
<tr>
  <td>オーダー/リリース画面</td>
<td>
    オーダー状況：「新規」 ※変更契約は「変更済み」<br>
    

<table>
      <tr>
        <td>種類</td>
<td>オーダー番号</td>
<td>バージョン</td>
<td>顧客</td>
<td>照会</td>
<td>出荷先住所</td>
<td>オーダー状況</td>
      </tr>
<tr>
        <td>オーダー</td>
<td>PO:OOOO</td>
<td>1</td>
<td>■■■■■</td>
<td>■■■■■</td>
<td>■■■■■</td>
<td>新規</td>
      </tr>
    </table>

  </td>
<td>
    オーダー状況：「確認済み」<br>
    

<table>
      <tr>
        <td>種類</td>
<td>オーダー番号</td>
<td>バージョン</td>
<td>顧客</td>
<td>照会</td>
<td>出荷先住所</td>
<td>オーダー状況</td>
      </tr>
<tr>
        <td>オーダー</td>
<td>PO:OOOO</td>
<td>1</td>
<td>■■■■■</td>
<td>■■■■■</td>
<td>■■■■■</td>
<td>確認済み</td>
      </tr>
    </table>

  </td>
</tr>
<tr>
  <td>オーダー詳細画面</td>
<td>
    オーダー状況：「新規」 ※変更契約は「変更済み」<br>
    

<table>
      <tr>
        <td colspan="2">NTT DATA</td>
      </tr>
<tr>
        <td colspan="2">Trusted Global Innovator</td>
      </tr>
<tr>
        <td>送信者：</td>
<td>株式会社エヌ・ティ・ティ・データ 日本 東京都 江東区 豊洲３の３の３ 豊洲センタービル</td>
      </tr>
<tr>
        <td>注文書</td>
<td>（新規） PO3112</td>
      </tr>
<tr>
        <td>金額</td>
<td>¥1,000 JPY</td>
      </tr>
<tr>
        <td>バージョン</td>
<td>1</td>
      </tr>
    </table>

    <br>
    <div>オーダー<span style="color:red;">未確認</span>の旨が表示されます</div>
  </td>
<td>
    オーダー状況：「確認済み」<br>
    

<table>
      <tr>
        <td colspan="2">NTT DATA</td>
      </tr>
<tr>
        <td colspan="2">Trusted Global Innovator</td>
      </tr>
<tr>
        <td>送信者：</td>
<td>株式会社エヌ・ティ・ティ・データ 日本 東京都 江東区 豊洲３の３の３ 豊洲センタービル</td>
      </tr>
<tr>
        <td>注文書</td>
<td>（確認済み） POoooo</td>
      </tr>
<tr>
        <td>金額</td>
<td>¥300,000 JPY</td>
      </tr>
<tr>
        <td>バージョン</td>
<td>1</td>
      </tr>
    </table>

    <br>
    <div>オーダー<span style="color:red;">確認済み</span>の旨が表示されます</div>
  </td>
</tr>
</tbody>
</table>



---


# ３－８．オーダー状況_2/3

注文書ステータスの種類は以下の通り。

<table>
<thead>
<tr>
<th>#</th>
<th>オーダー状況</th>
<th>説明</th>
<th>備考</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>新規</td>
<td>新規注文が発出されたときに表示されるステータスです。</td>
<td>移行案件に対する変更契約（打ち直し）が行われた場合にも表示されます。</td>
</tr>
<tr>
<td>2</td>
<td>変更済み</td>
<td>変更注文が発出された際に表示されるステータスです。</td>
<td>自動更新案件に対する期間変更が行われた場合にもこちらのステータスが表示されます。</td>
</tr>
<tr>
<td>3</td>
<td>確認済み</td>
<td>注文書に対してオーダー確認が行われた場合に表示されるステータスです。</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>請求書発行済み</td>
<td>注文書に紐づく請求書が発行された場合に表示されるステータスです。</td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>取り消し済み</td>
<td>注文が取消(キャンセル)された場合に表示されるステータスです。</td>
<td>注文書が変更された場合に変更前の注文書は取り消し済みのステータスになります。</td>
</tr>
</tbody>
</table>



---


# ３－８．オーダー状況_3/3

検索フィルタに表示されるオーダー状況のステータスには運用対象外のものがあります

<table>
  <thead>
    <tr>
      <th colspan="2">検索フィルタ</th>
      <th colspan="2">オーダーの状況</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>顧客名:</td>
<td>
        <select>
          <option>すべての顧客</option>
        </select>
      </td>
<td>オーダーの状況:</td>
<td>
        <select>
          <option>すべて</option>
          <option>新規</option>
          <option>変更済み</option>
          <option>確認済み</option>
          <option>処理エラー</option>
          <option>出荷済み</option>
          <option>受入済み</option>
          <option>返品済み</option>
          <option>サービス提供済み</option>
          <option>請求書発行済み</option>
          <option>一部確認済み</option>
          <option>一部出荷済み</option>
          <option>一部受入済み</option>
          <option>サービス一部提供済み</option>
          <option>一部請求書発行済み</option>
          <option>一部却下済み</option>
          <option>一部入荷待ち</option>
          <option>処理中</option>
          <option>却下済み</option>
          <option>承認済み</option>
        </select>
      </td>
    </tr>
<tr>
      <td>オーダー番号:</td>
<td>
        <input type="radio" checked> 番号の一部
        <input type="radio"> 正確な番号
        <br>
        <input type="text">
      </td>
<td>表示:</td>
<td>
        <select>
          <option>すべて</option>
        </select>
      </td>
    </tr>
<tr>
      <td>バイヤーの地域コード:</td>
<td><input type="text"></td>
<td>オーダーの表示順:</td>
<td>
        <input type="radio" checked> 作成日
        <input type="radio"> 照会日
      </td>
    </tr>
<tr>
      <td>請求書番号:</td>
<td><input type="text"></td>
<td>日付範囲:</td>
<td>
        <select>
          <option>過去31日間</option>
        </select>
        <br>
        2021年11月17日 - 2021年12月17日
      </td>
    </tr>
  </tbody>
</table>

> 以下のステータスについては運用対象外です。
> * 処理エラー
> * 出荷済み
> * 受入済み
> * 返品済み
> * サービス提供済み
> * 一部確認済み
> * 一部出荷済み
> * 一部受入済み
> * サービス一部提供済み
> * 一部請求書発行済み
> * 一部却下済み
> * 一部入荷待ち
> * 処理中
> * 却下済み
> * 承認済み

<table>
  <thead>
    <tr>
      <th>種類</th>
      <th>オーダー番号</th>
      <th>バージョン</th>
      <th>顧客</th>
      <th>照会</th>
      <th>出荷先住所</th>
      <th>発注元住所</th>
      <th>コラボレーション依頼</th>
      <th>オーダー状況</th>
      <th>決済</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>オーダー</td>
<td>PO10251474</td>
<td>1</td>
<td>NTT DATA</td>
<td></td>
<td>9995659999<br>11,222<br>アイスランド</td>
<td>未指定</td>
<td></td>
<td>¥10,000</td>
<td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10251342</td>
<td>1</td>
<td>NTT DATA</td>
<td></td>
<td>9995659999<br>11,222<br>アイスランド</td>
<td>未指定</td>
<td></td>
<td>¥10,000</td>
<td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10251251</td>
<td>1</td>
<td>NTT DATA</td>
<td></td>
<td>9995659999<br>11,222<br>アイスランド</td>
<td>未指定</td>
<td></td>
<td>¥10,000</td>
<td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10251250</td>
<td>1</td>
<td>NTT DATA - NTT-</td>
<td></td>
<td>北海道 XXX事業部</td>
<td>未指定</td>
<td></td>
<td></td>
<td></td>
    </tr>
  </tbody>
</table>



---


# ３－９．オーダーの修正・却下

オーダー内容は、バイヤーサプライヤ間でコラボレーション前に合意していることを運用の前提としています。オーダー受領後に修正が発生しないようにご留意ください。  
やむを得ない事情によりオーダー受領後に修正の必要が生じた場合には、メール等の手段を用いてオフラインでバイヤーとの認識合わせを実施してください。なお、サプライヤがAribaでオーダーを却下することはできません。バイヤーによってオーダーが取り消され、内容を修正した後に再度発注されるのをお待ちください。

<table>
  <thead>
    <tr>
      <th colspan="3">注文書: PO70000014</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <select>
          <option>オーダー確認を作成</option>
          <option>オーダー全体を確認</option>
          <option>明細を更新</option>
          <option disabled>オーダー全体を却下</option>
        </select>
      </td>
<td><button disabled>出荷通知を作成</button></td>
<td><button>請求書を作成</button></td>
    </tr>
  </tbody>
</table>

> 「オーダー全体の却下」は使用できません

NTT DATA  
Trusted Global Innovator


---


# ３－１０．オーダー表示の一覧をExcel形式で出力する_１/４

オーダー表示一覧をExcel形式で出力するための手順をご案内します  
ソートによる並び替え、チーム内での一覧の管理・共有等、用途に合わせてご利用ください  
※CSV等の別の形式を希望する場合は、お手数ですが各自で変換ください

1. Aribaにログインして「オーダー」を押下し、表示された一覧から「注文書」を押下します

<table>
  <tr>
    <td>ホーム</td>
<td>ビジネスチャンス ▼</td>
<td>ワークベンチ</td>
<td><b>オーダー ▼</b></td>
  </tr>
</table>

→ 「オーダー」を押下します

<table>
  <tr>
    <td><b>注文書</b></td>
  </tr>
</table>

→ 「注文書」を押下します


---


# ３－１０．オーダー表示の一覧をExcel形式で出力する_２/４

2. オーダー//リリースの一覧が表示されましたら「表オプションメニュー」を押下します

<table>
  <thead>
    <tr>
      <th>種類</th>
      <th>オーダー番号</th>
      <th>バージョン</th>
      <th>顧客</th>
      <th>照会</th>
      <th>出荷先住所</th>
      <th>発送元住所</th>
      <th>コラボレーション状態</th>
      <th>金額</th>
      <th>日付</th>
      <th>オーダー状況</th>
      <th>決済</th>
      <th>請求済み</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>オーダー</td>
<td><a href="#">PO10153014</a></td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西 市区町村, 都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR388381-R3484</a></td>
<td>¥100,000 JPY</td>
<td>2020年11月6日</td>
<td>請求書発行済み</td>
<td>請求書</td>
<td>¥100,000 JPY</td>
    </tr>
<tr>
      <td>オーダー</td>
<td><a href="#">PO10153012</a></td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西 市区町村, 都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR388380-R3483</a></td>
<td>¥100,000 JPY</td>
<td>2020年11月6日</td>
<td>請求書発行済み</td>
<td>請求書</td>
<td>¥100,000 JPY</td>
    </tr>
<tr>
      <td>オーダー</td>
<td><a href="#">PO10152885</a></td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西 市区町村, 都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR389304-R3478</a></td>
<td>¥800,000 JPY</td>
<td>2020年11月5日</td>
<td>一部請求書発行済み</td>
<td>請求書</td>
<td>¥500,000 JPY</td>
    </tr>
<tr>
      <td>オーダー</td>
<td><a href="#">PO10152904</a></td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西 市区町村, 都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR388306-R3479</a></td>
<td>¥300,000 JPY</td>
<td>2020年11月5日</td>
<td>請求書発行済み</td>
<td>請求書</td>
<td>¥300,000 JPY</td>
    </tr>
<tr>
      <td>オーダー</td>
<td><a href="#">PO10152856</a></td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西 市区町村, 都道府県 日本</td>
<td>未指定</td>
<td><a href="#">PR388902-R3457</a></td>
<td>¥50 JPY</td>
<td>2020年10月29日</td>
<td>請求書発行済み</td>
<td>請求書</td>
<td>¥200 JPY</td>
    </tr>
  </tbody>
</table>

> 「表オプションメニュー」を押下します

3. 表示メニューからExcelにエクスポートの配下にあるエクスポートの方法を選択して保存します

<table>
  <tbody>
    <tr>
      <td>Excel にエクスポート</td>
<td>一覧からExcelにエクスポートを探します</td>
    </tr>
<tr>
      <td>すべてをエクスポート</td>
<td>エクスポート方法を選択し押下します</td>
    </tr>
<tr>
      <td>現在のページをエクスポート</td>
<td></td>
    </tr>
  </tbody>
</table>

※エクスポートの違いについて  
* 全てのエクスポート・・・全ページを出力します。  
* 現在のページをエクスポート・・・現在表示されているページのみを出力します。


---


# ３－１０．オーダー表示の一覧をExcel形式で出力する_３/４

4．保存したExcelファイルを開きます

> Microsoft Excel  
>  
> 'data.xls' のファイル形式と拡張子が一致しません。ファイルが破損しているか、安全ではない可能性があります。発行元が信頼できない場合は、このファイルを開かないでください。ファイルを開きますか？  
> [はい(Y)] [いいえ(N)] [ヘルプ(H)]

> Excelファイルを開く際に上記のような警告が出ますが、ダウンロードしたファイルが自動で『webページ（*.htm, *.html）』の形式となるクラウドサービス側の仕様によるものです。  
> 以降の手順にしたがい、ファイル形式を変更し再保存することで、ファイルを立ち上げた際の警告は表示されなくなります  
> ※警告メッセージに対して「はい」を選択してください。（セキュリティ上の問題は発生致しません）

5．開いたExcelファイルの編集を有効にし、ファイルから名前を付けて保存を押下します

> [ファイル]  
> 保護ビュー 注意 — インターネットから入手したファイルは、ウイルスに感染している可能性があります。編集する必要がなければ、保護ビューのままにしておくことをお勧めします。  
> [編集を有効にする(E)]

編集を有効にした後、ファイルから名前を付けて保存を押下します



---


# ３－１０．オーダー表示の一覧をExcel形式で出力する_４/４

6. 任意に命名し、ファイルの種類をwebページからExcelに変更し保存します

<table>
  <tr>
    <td>ファイル名(N):</td>
<td>サンプル1.xlsx</td>
<td>ファイル名（任意に設定）を入力します</td>
  </tr>
<tr>
    <td>ファイルの種類(T):</td>
<td>Excel ブック (*.xlsx)</td>
<td>ファイルの種類を（*.htm, *.html）からExcelに変更し、保存します</td>
  </tr>
</table>

> ※ファイルの種類はExcel以外もお選びいただけます。任意でご利用ください

7. 保存したファイルを立ち上げても警告が表示されなくなりました。

<table>
  <thead>
    <tr>
      <th>A</th><th>B</th><th>C</th><th>D</th><th>E</th><th>F</th><th>G</th><th>H</th><th>I</th><th>J</th><th>K</th><th>L</th><th>M</th><th>N</th><th>O</th><th>P</th><th>Q</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>種類</td>
<td>オーダー番号</td>
<td>バージョン</td>
<td>顧客</td>
<td>出荷先住所</td>
<td>発注元住所</td>
<td>コラボレーション依頼</td>
<td>金額</td>
<td>日付</td>
<td>オーダー状況</td>
<td>決済</td>
<td>請求済</td>
<td>改訂状況</td>
<td>アクション</td>
<td></td><td></td><td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10144864</td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西<br>市区町村、都道府県<br>日本</td>
<td>未指定</td>
<td>PR378760-R3421</td>
<td>¥100,000 JPY</td>
<td>2020年10月23日</td>
<td>新規</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td>アクション</td>
<td></td><td></td><td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10144863</td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西<br>市区町村、都道府県<br>日本</td>
<td>未指定</td>
<td></td>
<td>¥3,000,000 JPY</td>
<td>2020年10月23日</td>
<td>確認完了</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td>アクション</td>
<td></td><td></td><td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10144814</td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西<br>市区町村、都道府県<br>日本</td>
<td>未指定</td>
<td></td>
<td>¥99 JPY</td>
<td>2020年10月21日</td>
<td>新規</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td>アクション</td>
<td></td><td></td><td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10144806</td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西<br>市区町村、都道府県<br>日本</td>
<td>未指定</td>
<td></td>
<td>¥198 JPY</td>
<td>2020年10月21日</td>
<td>新規</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td>アクション</td>
<td></td><td></td><td></td>
    </tr>
<tr>
      <td>オーダー</td>
<td>PO10144773</td>
<td>1</td>
<td>NTT DATA</td>
<td>NTTデータ関西<br>市区町村、都道府県<br>日本</td>
<td>未指定</td>
<td>PR376203-R3409</td>
<td>¥400,000 JPY</td>
<td>2020年10月19日</td>
<td>新規</td>
<td>請求書</td>
<td>¥0 JPY</td>
<td>原本</td>
<td>アクション</td>
<td></td><td></td><td></td>
    </tr>
  </tbody>
</table>



---


# ３－１１．監督員変更の場合の注文請書の要否について

監督員の**変更**が行われる場合、バイヤは従来通り、オフラインで「監督員変更通知書」を使用して変更を通知します。その際、バイヤはAribaでの監督員変更（情報更新）を実施しないため、変更注文書の送信はありません。  
なお、監督員のみが変更される場合、サプライヤによる**システム上での対応は生じません。**  
※バイヤがAribaで監督員のみの変更を実施した場合は変更注文書が送信されますが、サプライヤによるオーダー確認の操作は不要です。  
（貴社の判断でオーダー確認を実施しても問題はありません）

> **注意！**  
> 監督員を含めた契約情報の変更がある場合は、オーダー確認が必要です。

<table>
  <thead>
    <tr>
      <th colspan="2">監督員変更通知書</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>○ ○ ○ ○ 株式会社</td>
<td>平成　年　月　日</td>
    </tr>
<tr>
      <td>＿＿＿＿＿＿＿＿＿＿＿＿＿＿殿</td>
<td>株式会社（監督員）</td>
    </tr>
<tr>
      <td>所属</td>
<td>氏名　印</td>
    </tr>
<tr>
      <td>契約件名：</td>
<td>（契約番号：第　号）</td>
    </tr>
<tr>
      <td colspan="2">標記について、下記のとおり監督員変更の通知をします。</td>
    </tr>
<tr>
      <td>（新）所属</td>
<td>（旧）所属</td>
    </tr>
<tr>
      <td>（新）氏名</td>
<td>（旧）氏名</td>
    </tr>
<tr>
      <td>電話番号</td>
<td>－</td>
    </tr>
<tr>
      <td>変更日</td>
<td>平成　年　月　日</td>
    </tr>
  </tbody>
</table>



---


# ３－１２．システム上変更契約時に編集できない項目への対応について_1/2

変更契約の際にシステム都合によりバイヤが変更ができない項目※1が存在します。  
当該項目を変更する場合は、バイヤ側で既存の注文の取消、新規注文の再発行を行います。

1. バイヤ側で項目変更前の注文書の取消を行うと、注文書のステータスが「取り消し済み」に更新されます。

---

## 変更前

<table>
  <tr>
    <td>NTT DATA</td>
<td></td>
  </tr>
<tr>
    <td colspan="2">取消済みの注文書はステータスが「取り消し済み」となります。</td>
  </tr>
<tr>
    <td>NTT DATA Corporation</td>
<td>ITEST</td>
  </tr>
<tr>
    <td>PO10251474</td>
<td></td>
  </tr>
<tr>
    <td>〒135-6033</td>
<td>¥10,000 JPY</td>
  </tr>
<tr>
    <td>3-3-3 Toyosucenter-Bld. 3-3-3, Toyosu</td>
<td></td>
  </tr>
<tr>
    <td>Tel: +81 (050) 55469064</td>
<td>FAX:</td>
  </tr>
<tr>
    <td>Email: ariba_test_anid@kits.nttdata.co.jp</td>
<td></td>
  </tr>
</table>

---

2. バイヤ側で項目変更のための新規注文を作成、再発行します。

## 変更後

<table>
  <tr>
    <td>NTT DATA</td>
<td></td>
  </tr>
<tr>
    <td colspan="2">ステータスが「新規」の注文書が再発行されます。</td>
  </tr>
<tr>
    <td>NTT DATA Corporation</td>
<td>ITEST</td>
  </tr>
<tr>
    <td>PO70000030</td>
<td></td>
  </tr>
<tr>
    <td>〒135-6033</td>
<td>¥500,000 JPY</td>
  </tr>
<tr>
    <td>3-3-3 Toyosucenter-Bld., 3-3-3, Toyosu</td>
<td></td>
  </tr>
<tr>
    <td>FAX:</td>
<td></td>
  </tr>
<tr>
    <td>Email: ariba_test_anid@kits.nttdata.co.jp</td>
<td></td>
  </tr>
</table>

---

> ※1 変更契約時に項目内容が変更ができない項目  
> 支払方法、支払条件・検収条件、商品分類※2、品番、ベンダ（仕入先情報）、連絡先  
> ※2 誤った商品分類で発注を行った場合についても同様です



---


# ３－１２．システム上変更契約時に編集できない項目への対応について_2/2

再発行された注文書の「金額補足欄」には、紐づけのためにバイヤによって元注文書のPO番号が記載されます。  
※変更箇所を識別するために、金額補足欄または添付ファイルへの変更箇所（項目名）の記載を希望する場合は、バイヤ側で入力するように事前に調整ください。

<table>
  <thead>
    <tr>
      <th colspan="2">その他の情報</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>購入申請明細番号：</td>
<td>1</td>
    </tr>
<tr>
      <td>申請者：</td>
<td>devqne018（会社名　組織名　メールアドレス）</td>
    </tr>
<tr>
      <td>申請番号：</td>
<td>PR1000013554</td>
    </tr>
<tr>
      <td>支払条件・検収条件 (Payment conditions/Acceptance conditions)：</td>
<td>3_毎月支払（固定額）・初回検収のみ_Monthly payment (fixed) / Inspection only the first month</td>
    </tr>
<tr>
      <td>支払方法 (Payment Method)：</td>
<td>1_銀行VAN支払_Bank VAN payment</td>
    </tr>
<tr>
      <td>契約方式(Method of Contract)：</td>
<td>1_注文書_Purchase order only</td>
    </tr>
<tr>
      <td>金額補足欄(Amount Description)：</td>
<td>PO番号xxxxxxxに対する変更契約です。元注文書のPO番号が記載されています。</td>
    </tr>
<tr>
      <td>分類ドメイン：</td>
<td>custom</td>
    </tr>
<tr>
      <td>分類コード：</td>
<td>020110</td>
    </tr>
  </tbody>
</table>



---


# ３－１３．注文情報画面のコメント掲載内容について

コメント欄では下記「コメントに表示される情報」を確認することが可能です。なお、発注事由に「新規契約」、「変更契約」のいずれかが含まれていないときは、オーダー確認の処理は不要です。

<table>
  <thead>
    <tr>
      <th>項目</th>
      <th>説明</th>
      <th>表示例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>バージョン</td>
<td>注文書のバージョン(版数)</td>
<td>1</td>
    </tr>
<tr>
      <td>発注事由</td>
<td>発注事由</td>
<td>新規契約/契約変更/監督員変更/取消契約</td>
    </tr>
<tr>
      <td>元注文書</td>
<td>変更前の元注文書のPO番号<br>※バージョン2以降のコメントに表示</td>
<td>PO99999999-999</td>
    </tr>
<tr>
      <td>注文受付番号</td>
<td>表示されている注文書の注文受付番号</td>
<td>U99-999999</td>
    </tr>
<tr>
      <td>基本統一伝票番号</td>
<td>注文に紐づく基本統一伝票番号</td>
<td>T21-00005000, T21-00006000</td>
    </tr>
  </tbody>
</table>



---


# ３－１４．注文金額の「（概算）」表示について

システム制約により、注文書の右下にある注文金額欄には「（概算）」の文言が表示されます。確定額の契約でも表示されますのでご注意ください。  
なお、概算契約か確定契約かは「契約区分」の項目で規定します。  
※本欄の記載は影響しません。

---

<table>
  <thead>
    <tr>
      <th colspan="4">注文書</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>POOOOO</td>
<td></td>
<td></td>
<td>SENERT</td>
    </tr>
  </tbody>
</table>

---

<table>
  <thead>
    <tr>
      <th colspan="4">NTT DATA</th>
    </tr>
<tr>
      <td colspan="4">Trusted Global Innovator</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>送信者：</td>
<td>株式会社エヌ・ティ・ティ・データ</td>
<td>日本</td>
<td>135-6090 東京都 江東区 豊洲3の3の3 豊洲センタービル</td>
    </tr>
<tr>
      <td>電話番号：</td>
<td>+81 (050) 5546 9064</td>
<td></td>
<td></td>
    </tr>
  </tbody>
</table>

---

<table>
  <thead>
    <tr>
      <th>明細番号</th>
      <th>品番／説明</th>
      <th>種類</th>
      <th>数量（単位）</th>
      <th>希望納入日</th>
      <th>単価</th>
      <th>小計</th>
      <th>税</th>
      <th>詳細</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
<td>SC136-010101<br>PC・サーバなどのハードウェア購入、ハードウェアのインシデントサービス</td>
<td>サービス</td>
<td>1（個）</td>
<td>（黒塗り）</td>
<td>¥100 JPY</td>
<td>¥100 JPY</td>
<td>¥8 JPY</td>
<td><a href="#">詳細</a></td>
    </tr>
  </tbody>
</table>

---

注文書右下の注文金額欄（赤枠部分）：

<table>
  <tbody>
    <tr>
      <td>税合計（概算）：</td>
<td>¥8 JPY</td>
    </tr>
<tr>
      <td>合計（概算）：</td>
<td>¥108 JPY</td>
    </tr>
  </tbody>
</table>

> 確定額の契約であったとしても（概算）が表示されますが、支払金額には影響しません。



---


# ３－１５．注文書の表示項目について_1/11

サプライヤ側の注文書PDFの主な表示項目について説明します。  
※商品分類「製品購入」で紹介します。ほかの商品分類の注文書は別紙「注文書サンプル」を参照ください

<table>
<thead>
<tr>
  <th>#</th>
  <th>項目名</th>
  <th>説明</th>
</tr>
</thead>
<tbody>
<tr>
  <td>❶</td>
<td>注文書</td>
<td>オーダー番号</td>
</tr>
<tr>
  <td>❷</td>
<td>バージョン</td>
<td>新規の場合は１、変更の場合は前バージョン＋１</td>
</tr>
<tr>
  <td>❸</td>
<td>送信者</td>
<td>バイヤ側の会社名、住所や連絡先</td>
</tr>
<tr>
  <td>❹</td>
<td>受信者</td>
<td>サプライヤ側の会社名、住所や連絡先</td>
</tr>
<tr>
  <td>❺</td>
<td>金額</td>
<td>税抜き注文金額</td>
</tr>
<tr>
  <td>❻</td>
<td>支払条件</td>
<td>目安の日数<br>具体的な支払期日は次頁「その他の情報」にある❽支払条件にて確認ください</td>
</tr>
<tr>
  <td>❼</td>
<td>コメント</td>
<td>３－１３．注文情報画面のコメント掲載内容について を参照ください</td>
</tr>
</tbody>
</table>

---

注文書例（抜粋）:

- 注文書番号: `PO70003707`
- バージョン: `1`
- 送信者:  
  株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation  
  日本  
  135-6033 東京都江東区豊洲3の3の3 豊洲センタービル_Toyosucenter-Bld., 3-3-3, Toyosu  
- 受信者:  
  試験用ダミーサプライヤ57 - TEST  
  日本  
  135-0633 東京都 kotoku toyosu  
  電話: （記載なし）  
  FAX: （記載なし）  
  電子メール: ariba2021_test@kits.nttdata.co.jp  
- 金額: `¥300,000 JPY`（税抜き注文金額）
- 支払条件: 支払期間60日（目安の日数）
- コメント:  
  Comment Type: General  
  Comment Body:  
  バージョン:1  
  発注理由: 新規契約  
  注文受付番号: U22-152767  
  基本統一伝票番号: T22-30185800, T22-30185900  
  Comment By: （記載なし）



---


# ３－１５．注文書の表示項目について_2/11

<table>
<thead>
<tr>
<th>＃</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td>❽</td>
<td>支払条件</td>
<td>支払期日<br>※業法等の特別な理由がない限り、「検収月の翌月末日払い」とさせていただきます</td>
</tr>
<tr>
<td>❾</td>
<td>会社コード</td>
<td>バイヤ側の会社コード</td>
</tr>
<tr>
<td>❿</td>
<td>購買ユニット名</td>
<td>バイヤ側の購買組織名</td>
</tr>
<tr>
<td>⓫</td>
<td>購買の法的条件</td>
<td>契約成立の要件、契約条件に関する条文</td>
</tr>
</tbody>
</table>

> Comment By:  
> 青木 麻美子（ＮＴＴデータ／ＣＯ統本　購買部　企画／ＣＯ統本　購買部　企画　／課長代理 / Kdcxrsum.Hdudjxfkm@staging.nttdata.com）  
> Comment Date: 2022-06-26T19:49:26-07:00

> その他の情報  
> 支払条件：検収月の翌月末日払い_Paid at the end of the month following the acceptance inspection month  
> 会社コード：9910030  
> 購買ユニット名：株式会社エヌ・ティ・ティ・データ　ＣＯ統本　購買部　企画  
> 購買の法的条件：  
> ■契約成立について  
> 契約成立の要件・方式についてはAribaNetwork上の「契約条件」に応じて、以下の対応をお願いいたします。

> 「AribaNetworkに関する利用条件」「Ariba利用の手引書」に従い、操作を行ってください。  
> ■Contract conclusion  
> Regarding the requirement/condition of contract conclusion, please follow the below instructions in accordance with Terms and Conditions on AribaNetwork.  
> Please make sure that you should follow the "Terms and Condition of Use AribaNetwork" and/or Ariba Usage Guides

> 1)契約条件が「本帳票に記載した条件のみ」の場合  
> 本注文の受領をもって契約成立とします。  
> 1)In case that the "Terms and Conditions" on Ariba is "Only the terms and conditions of this order";  
> The contract shall be concluded by receiving this order.

> 2)契約条件が「本帳票に記載した条件のみ」以外の場合  
> 注文内容及び、添付ファイルを確認を上、本注文の諾否をご判断ください。  
> 本注文を受諾する場合は、「オーダー確認」の操作による意思表示により契約成立となります。  
> その後、変更・取消は行えません。  
> 2)In case that the "Terms and Conditions" on Ariba is not "Only the terms and conditions of this order";  
> Please make a decision on the order based on the attached files and the contents of proposals.  
> In case that you shall accept this order, the contract shall be concluded by operating "Order Confirmation" and you cannot change or cancel this order.


---


# ３－１５．注文書の表示項目について_3/11

  
    

<table>
    <thead>
    <tr>
        <th>＃</th>
        <th>項目名</th>
        <th>説明</th>
    </tr>
    </thead>
    <tr>
        <td colspan="3">GenericDetail</td>
    </tr>
<tr>
        <td>⓬</td>
<td>変更注文(新規打ち
直し)</td>
<td>システム制約によって、本来は変更契約である案件を新規契約として発注
<br/>
する場合に「はい」を表示
<br/>
ケース：初期移行/バイヤ会社側の組織整備/仕入先統廃合
<br/>
※詳細は2-12. 旧システムからの移行案件の注文情報の変更について を参照く
<br/>
ださい</td>
    </tr>
<tr>
        <td>⓭</td>
<td>契約件名</td>
<td>案件名称（原則、見積書と一致）</td>
    </tr>
<tr>
        <td>⓮</td>
<td>契約締結の注意事項</td>
<td>契約締結に当たっての注意事項</td>
    </tr>
<tr>
        <td>⓯</td>
<td>契約条件</td>
<td>バイヤと合意した契約条件</td>
    </tr>
<tr>
        <td>⓰</td>
<td>基本契約(文書名)</td>
<td>契約条件にて「基本契約に定める条件」を選択した場合に文書名を表示
<br/>
※契約条件で基本契約以外が設定されている場合は表示されません</td>
    </tr>
<tr>
        <td>⓱</td>
<td>調達目的</td>
<td>以下のいずれかが設定されます
• 自社利用（自社/自社）
• グループ内利用（自社/G社）
• サービス提供（自社/他社）
• グループ向けサービス提供（自社/G社）
• 再販（他社/他社）</td>
    </tr>
<tr>
        <td>⓲</td>
<td>基本契約書(日付)</td>
<td>基本契約書（文書名）の締結日付
<br/>
※契約条件で基本契約以外が設定されている場合は表示されません</td>
    </tr>
<tr>
        <td>⓳</td>
<td>添付ファイル</td>
<td>申し送り事項等、バイヤが添付した場合に表示
<br/>
※案件ごとに契約内容を取り決める場合は、本欄に添付されます</td>
    </tr>
<tr>
        <td>⓴</td>
<td>出荷先/届け先</td>
<td>納品先情報 ※届け先1行目に受領者名が表示されます</td>
    </tr>
<tr>
        <td>21</td>
<td>請求先</td>
<td>バイヤ側の会社名、住所や電話番号
<br/>
※バイヤ会社の本社情報が表示されます。案件での書面送付先とは異なる場所が
<br/>
表示されている可能性がありますので、送付前にバイヤ担当者に確認ください</td>
    </tr></table>

    
      <p>■拒否の意思表示について<br>
      発注を拒否する場合は、契約の調整をした担当者までご連絡をお願いします。<br>
      ■Concerning the expression of will to refuse the order<br>
      If you would like to turn down the order, please contact the person in charge of coordinating the contract.</p>

      <p>■その他<br>
      NTTデータグループから貴社（受信者）への発注取引は、単価基本契約書に基づく発注取引を除き、NTTデータマネジメントサービス株式会社が契約処理を代行しています。<br>
      ■Others<br>
      NTT DATA MANAGEMENT SERVICE Corporation take over the contract procedure except the transaction of Unit Price Contract on behalf of NTT DATA as an outsourcing firm.</p>

      
        
          ⓬ GenericDetail:
          変更注文（新規打ち直し） 0_いいえ_No
        

          ⓭（Order Remake）:
          
        

          ⓮ 契約件名(Contract Name):
          sample_注文書
        

          ⓯ 契約締結の注意事項（Precautions concerning while concluding a contract）:
          契約条件は本帳票に記載した条件を除き以下の通りとする。_T&amp;C shall be as follows excluding the terms described in this order.
        

          ⓰ 契約条件（Terms and Conditions）:
          1_基本契約に定める条件_Terms and conditions of master agreement
        

          ⓱ 基本契約書（文書名）（Master Agreement Name）:
          sample_基本契約書
        

          ⓲ 調達目的(購入物品の所有者/利用者)(Objective of Procurement (Owners/Users)):
          1_自社利用（自社/自社）_In-house use (in-house/in-house)
        

          ⓳ 基本契約書（日付）（Master Agreement Date）:
          2022/05/01
        

          ⓴ 添付ファイル
          sample_連絡事項.txt (text/plain)
        
      

      

<table>
        <tr>
          <td>⓴ 出荷先</td>
        </tr>
<tr>
          <td>NTTデータ購買部_TC34F<br>
          日本<br>
          135-6033 東京都 江東区<br>
          豊洲3-3-3 豊洲センタービル<br><br>
          出荷先コード: ADBuyer41341961<br>
          電子メール: xxxxxxxxxx@nttdata-hokkaido.co.jp</td>
        </tr>
      </table>

    </td>
<td>
      

<table>
        <tr>
          <td>21 請求先</td>
        </tr>
<tr>
          <td>株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation<br>
          日本<br>
          135-6033 東京都 Tokyo To 江東区 Koto Ku 豊洲３の３の３ 豊洲センタービル<br>
          _Toyosucenter- Bld., 3-3-3, Toyosu</td>
        </tr>
      </table>

    </td>
<td>
      

<table>
        <tr>
          <td>⓴ 届け先</td>
        </tr>
<tr>
          <td>sample<br>
          NTTデータ購買部_TC34F</td>
        </tr>
      </table>

    </td>
  </tr>
</table>



---


# ３－１５．注文書の表示項目について_4/11

<table>
<thead>
<tr>
<th>#</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td>22</td>
<td>明細番号 等</td>
<td>
当該明細に関する情報<br>
・品番/説明<br>
・種類<br>
　※システム制約により、すべての契約で「サービス」が表示されます。具体的な内容は下段の説明内容で確認ください<br>
・数量<br>
・希望納入日<br>
・単価、合計、税情報
</td>
</tr>
<tr>
<td>23</td>
<td>状況</td>
<td>
請求書発行状況やオーダー確認の実施状況が記載されます<br>
例：オーダー確認実施済み、請求書発行済みの場合<br>
　１ 請求書発行済み<br>
　１ - 確認済み - 特記なし
</td>
</tr>
<tr>
<td>24</td>
<td>税</td>
<td>消費税情報</td>
</tr>
<tr>
<td>25</td>
<td>詳細</td>
<td>明細情報の詳細<br>※商品分類によって表示項目が異なります</td>
</tr>
<tr>
<td>26</td>
<td>購入申請明細番号</td>
<td>明細番号</td>
</tr>
<tr>
<td>27</td>
<td>申請者</td>
<td>バイヤ側申請者情報</td>
</tr>
<tr>
<td>28</td>
<td>申請番号</td>
<td>購入申請番号</td>
</tr>
<tr>
<td>29</td>
<td>コラボレーション依頼</td>
<td>コラボレーション依頼番号<br>※コラボレーション実施時のみ表示</td>
</tr>
</tbody>
</table>

---

### 注文書明細イメージ（左側の画像内容）

- 明細番号: 1
- 品番/説明: SC97-010101 サービス  
  PC・サーバなどのハードウェア購入、ハードウェアのインシデントサービス
- 種類: サービス
- 返品: 1 (個)
- 希望納入日: 2022年7月31日
- 単価: ¥200,000 JPY
- 小計: ¥200,000 JPY
- 税: ¥20,000 JPY

---

### 状況欄

- 1 - 未確認 -

---

### 税情報欄

<table>
<thead>
<tr>
<th>税カテゴリ</th>
<th>税率(%)</th>
<th>課税対象金額</th>
<th>税額</th>
<th>課税の詳細</th>
<th>免除の詳細</th>
</tr>
</thead>
<tbody>
<tr>
<td>消費税</td>
<td>10</td>
<td>¥200,000 JPY</td>
<td>¥20,000 JPY</td>
<td>72_外税10%仕入_Tax excluded from the price(10%)</td>
<td></td>
</tr>
</tbody>
</table>

---

### 明細詳細情報

- 品目情報（要求内容・品名）: サーバ  
  (Item Information (Request Contents or Item Name))  
- 保守パックを含む (Including Maintenance Packs): いいえ

---

### その他の情報

- 購入申請明細番号: 1
- 申請者: 青木 麻美子（NTTデータ／CO統本 購買部 企画／CO統本 購買部 企画／課長代理 / Kdcxrsum.Hdudjxfkm@staging.nttdata.com）
- 申請番号: PR14269
- コラボレーション依頼: PR14269-R2322
- 依頼タイトル: sample_注文書
- 金額種別欄 (Amount Description): sample
- 支払方法 (Payment Method): 1_現金払い_Cash payment
- 契約締結方法 (Method of concluding a contract): 1_注文書_PurchaseOrderOnly
- 支払条件・検収条件 (Payment conditions / Acceptance conditions): 1_一括支払（固定額）_Lump-sum payment (fixed)
- 分類ドメイン: custom
- 分類コード: 010101



---


# ３－１５．注文書の表示項目について_5/11

<table>
<thead>
<tr>
<th>#</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td>30</td>
<td>依頼タイトル</td>
<td>タイトルの表示<br>※作成ルール“バイヤ会社名/担当者氏名よりサプライヤ組織名 /担当者氏名へ_案件名”<br>※コラボレーション実施時のみ表示</td>
</tr>
<tr>
<td>31</td>
<td>金額補足欄</td>
<td>発注金額や発注に関する連絡事項<br>※バイヤが入力した場合のみ表示されます</td>
</tr>
<tr>
<td>32</td>
<td>支払方法</td>
<td>発注元(バイヤ)に応じた支払方法の表示<br>・バイヤ側がNTTデータの場合は「PF払い」か「現金払い」のいずれか<br>・バイヤ側がNTTデータグループの場合は「現金払い」のみ</td>
</tr>
<tr>
<td>33</td>
<td>契約締結方法</td>
<td>契約締結方法</td>
</tr>
<tr>
<td>34</td>
<td>支払条件・検収条件</td>
<td>契約内容に合わせた支払条件・検収条件<br>例：1_一括支払(固定額)<br>　　4_毎月支払(固定額).毎月検収</td>
</tr>
<tr>
<td>35</td>
<td>小計</td>
<td>税抜注文金額</td>
</tr>
<tr>
<td>36</td>
<td>合計(概算)</td>
<td>税込注文金額<br>※契約が概算契約かどうかに関わらず「(概算)」と表示される仕様です。製品購入の場合、（概算）の表示があったとしても確定額での契約となり、表示金額が発注金額となります</td>
</tr>
</tbody>
</table>

---

### 注文書表示例（左側のイメージ内容）

- 購入申請番号: 2
- 品番/説明: SC97-010101 サービス
- 種類: 1 (個)
- 希望納入日: 2022年7月31日
- 単価: ¥100,000 JPY
- 小計: ¥100,000 JPY
- 税: ¥10,000 JPY

#### 状況
- 1 - 未確認 -

#### 税

<table>
<thead>
<tr>
<th>税カテゴリ</th>
<th>税率(%)</th>
<th>課税対象金額</th>
<th>税額</th>
<th>課税地</th>
<th>説明</th>
<th>免除の詳細</th>
</tr>
</thead>
<tbody>
<tr>
<td>消費税</td>
<td>10</td>
<td>¥100,000 JPY</td>
<td>¥10,000 JPY</td>
<td>72_外税10%仕入_Tax excluded from the price(10%)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

#### GenericDetail
- 品目情報（要求内容・品名）: PC
- 保守パックを含む（Including Maintenance Packs）: いいえ

#### その他の情報
- 購入申請明細番号: 2
- 申請者: 青木 麻美子（NTTデータ/CO統本 購買部 企画/CO統本 購買部 企画/課長代理 / Kdcxrsum.Hdudjxfkm@staging.nttdata.com）
- 申請番号: PR14269
- コラボレーション依頼: PR14269-R2322
- 依頼タイトル: sample_注文書
- 金額補足欄 (Amount Description): sample
- 支払方法 (Payment Method): 1_現金払い_Cash payment
- 契約締結方法 (Method of concluding a contract): 1_注文書_PurchaseOrderOnly
- 支払条件・検収条件 (Payment conditions / Acceptance conditions): 1_一括支払（固定額）_Lump-sum payment (fixed)
- 分類ドメイン: custom
- 分類コード: 010101

---

#### オーダーの送信日時
- 2022年6月27日（月曜日）午後3:25 GMT+09:00
- Ariba Networkでの受信日時: 2022年6月27日（月曜日）午後3:25 GMT+09:00
- この注文書の送信者は NTT DATA Admin-S-TEST4TH
- AN01725546562-であり、Ariba Networkが配送しました。
- このオーダーと関連付けられた添付があります。オンラインで表示できます。

---

#### 金額表示（右下）

<table>
<tbody>
<tr>
<td>小計:</td>
<td>¥300,000 JPY</td>
</tr>
<tr>
<td>税額（概算）:</td>
<td>¥30,000 JPY</td>
</tr>
<tr>
<td>合計（概算）:</td>
<td>¥330,000 JPY</td>
</tr>
</tbody>
</table>



---


# ３－１５．注文書の表示項目について_6/11

サプライヤ側の注文書PDFの主な表示項目について説明します。  
※商品分類「システム開発」で紹介します。ほかの商品分類の注文書は別紙「注文書サンプル」を参照ください

<table>
<thead>
<tr>
<th>#</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td>❶</td>
<td>注文書</td>
<td>オーダー番号</td>
</tr>
<tr>
<td>❷</td>
<td>バージョン</td>
<td>新規の場合は１、変更の場合は前バージョン＋１</td>
</tr>
<tr>
<td>❸</td>
<td>送信者</td>
<td>バイヤ側の会社名、住所や連絡先</td>
</tr>
<tr>
<td>❹</td>
<td>受信者</td>
<td>サプライヤ側の会社名、住所や連絡先</td>
</tr>
<tr>
<td>❺</td>
<td>金額</td>
<td>税抜き注文金額</td>
</tr>
<tr>
<td>❻</td>
<td>支払条件</td>
<td>目安の日数  
具体的な支払期日は次頁「その他の情報」にある❽支払条件にて確認ください</td>
</tr>
<tr>
<td>❼</td>
<td>コメント</td>
<td>３－１３．注文情報画面のコメント掲載内容について を参照ください</td>
</tr>
</tbody>
</table>

---

注文書PDFイメージ例（左側に番号対応の説明あり）：

- 注文書番号: PO70003808
- バージョン: 1
- 送信者:  
  株式会社エヌ・ティ・ティ・データ NTT DATA Corporation  
  日本  
  135-6033 東京都 Tokyo To 江東区 Koto Ku  
  豊洲３の３の３ 豊洲センタービル_Toyosucenter-Bld., 3-3-3, Toyosu
- 受信者:  
  試験用タミーサプライヤ57 - TEST  
  日本  
  135-0633 東京都 kotoku  
  toyosu  
  電話: （空欄）  
  FAX: （空欄）  
  電子メール: ariba2021_test@kits.nttdata.co.jp
- 金額: ￥1,000,000 JPY（税抜き）
- 支払条件: 支払期間60日
- コメント:  
  Comment Type: General  
  Comment Body:  
  バージョン: 1  
  発注事由: 新規契約  
  注文受付番号: U22-152813  
  基本統一伝票番号: T22-30190200  
  Comment By: （空欄）



---


# ３－１５．注文書の表示項目について_7/11

<table>
<thead>
<tr>
<th>#</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td>その他の情報</td>
<td colspan="2"></td>
</tr>
<tr>
<td>❽</td>
<td>支払条件</td>
<td>支払期日<br>※業法等の特別な理由がない限り、「検収月の翌月末日払い」とさせていただきます</td>
</tr>
<tr>
<td>❾</td>
<td>会社コード</td>
<td>バイヤ側の会社コード</td>
</tr>
<tr>
<td>❿</td>
<td>購買ユニット名</td>
<td>バイヤ側の購買組織名</td>
</tr>
<tr>
<td>⓫</td>
<td>購買の法的条件</td>
<td>契約成立の要件、契約条件に関する条文</td>
</tr>
</tbody>
</table>

> Comment By:  
> 青木 麻美子（ＮＴＴデータ／ＣＯ統本　購買部　企画／ＣＯ統本　購買部　企画／課長代理 / Kdcxrsum.Hdudjxfkm@staging.nttdata.com）  
> Comment Date: 2022-06-28T05:34:24-07:00

その他の情報  
支払条件:  
検収月の翌月末日払い_Paid at the end of the month following the acceptance inspection month

会社コード: 9910030  
購買ユニット名: 株式会社エヌ・ティ・ティ・データ　ＣＯ統本　購買部　企画  
購買の法的条件: ■契約成立について  
契約成立の要件・方式についてはAribaNetwork上の「契約条件」に応じて、以下の対応をお願いいたします。  
「AribaNetworkに関する利用条件」「Ariba利用の手引書」に従い、操作を行ってください。  

* Contract conclusion  
Regarding the requirement/condition of contract conclusion, please follow the below instructions in accordance with Terms and Conditions on AribaNetwork.  
Please make sure that you should follow the “Terms and Condition of Use AribaNetwork” and/or Ariba Usage Guides  

1) 契約条件が「本帳票に記載した条件のみ」の場合  
本注文の受領をもって契約成立とします。  
1) In case that the “Terms and Conditions” on Ariba is “Only the terms and conditions of this order”;  
The contract shall be concluded by receiving this order.  

2) 契約条件が「本帳票に記載した条件のみ」以外の場合  
注文内容及び、添付ファイルを確認を上、本注文の諾否をご判断ください。  
本注文を受諾する場合は、「オーダー確認」の操作による意思表示により契約成立となります。  
その後、変更・取消は行えません。  
2) In case that the “Terms and Conditions” on Ariba is not “Only the terms and conditions of this order”;  
Please make a decision on the order based on the attached files and the contents of proposals.  
In case that you shall accept this order, the contract shall be concluded by operating “Order Confirmation” and you cannot change or cancel this order.  

■拒否の意思表示について  
発注を拒否する場合は、契約の調整をした担当者までご連絡をお願いします。  
■Concerning the expression of will to refuse the order  
If you would like to turn down the order, please contact the person in charge of coordinating the contract.



---


# ３－１５．注文書の表示項目について_8/11

■その他  
NTTデータグループから6貴社（受信者）への発注取引は、単価基本契約書に基づく発注取引を除き、NTTデータマネジメントサービス株式会社が契約処理を代行しています。  
■Others  
NTT DATA MANAGEMENT SERVICE Corporation take over the contract procedure except the transaction of Unit Price Contract on behalf of NTT DATA as an outsourcing firm.

<table>
    <thead>
    <tr>
        <th>＃</th>
        <th>項目名</th>
        <th>説明</th>
    </tr>
    </thead>
    <tr>
        <td colspan="3">GenericDetail</td>
    </tr>
<tr>
        <td>⓬</td>
<td>変更注文(新規打ち
直し)</td>
<td>システム制約によって、本来は変更契約である案件を新規契約として発注
<br/>
する場合に「はい」を表示
<br/>
ケース：初期移行/バイヤ会社側の組織整備/仕入先統廃合
<br/>
※詳細は2-12. 旧システムからの移行案件の注文情報の変更について を参照く
<br/>
ださい</td>
    </tr>
<tr>
        <td>⓭</td>
<td>契約件名</td>
<td>案件名称（原則、見積書と一致）</td>
    </tr>
<tr>
        <td>⓮</td>
<td>業務委託内容</td>
<td>業務委託内容の表示</td>
    </tr>
<tr>
        <td>⓯</td>
<td>契約区分</td>
<td>当該契約が「確定契約」と「概算契約」のどちらであるかを表示</td>
    </tr>
<tr>
        <td>⓰</td>
<td>契約締結の注意事項</td>
<td>契約締結に当たっての注意事項</td>
    </tr>
<tr>
        <td>⓱</td>
<td>契約条件</td>
<td>バイヤと合意した契約条件</td>
    </tr>
<tr>
        <td>⓲</td>
<td>基本契約(文書名)</td>
<td>契約条件にて「基本契約に定める条件」を選択した場合に文書名を表示
<br/>
※契約条件で基本契約以外が設定されている場合は表示されません</td>
    </tr>
<tr>
        <td>⓳</td>
<td>契約条件の詳細</td>
<td>各種契約条件を表示
<br/>
※「契約条件の補足」「実費精算（上限金額）」）など、バイヤが情報の入
<br/>
力や条件の有効化をしないと表示されない項目があります</td>
    </tr></table>

⓬ GenericDetail:  
変更注文（新規打ち直し）_0_いいえ_No
⓭ （Order Remake）:
⓮ 契約件名(Contract Name):  
sample_注文書
⓯ 業務委託内容（Consignment Contents）:  
sample_業務委託内容
⓰ 契約区分（Contract Category）:  
1_確定額_Finalized amount
⓱ 契約締結の注意事項（Precautions concerning while concluding a contract）:  
契約条件は本帳票に記載した条件を除き以下の通りとする。_T&C shall be as follows excluding the terms described in this order.
⓲ 契約条件（Terms and Conditions）:  
1_基本契約に定める条件_Terms and conditions of master agreement
⓳ 基本契約書（文書名）（Master Agreement Name）:  
sample_基本契約書
⓴ 再委託の有無（Allow Reconsignment）:  
はい
21 契約不適合責任がある（Defect Liability）:  
はい
22 著作権の帰属（Attribution of Copyrights）:  
1_発注者に帰属_Belong to the ordering party
23 契約条件の補足（Supplement of the Terms of the Contract）:  
sample_契約条件の補足
24 契約条件の注意事項（Notes on the Terms of the Contract）:  
1_契約条件で指定される条件（以下「本契約条件」という。）に優先して、「契約不適合責任があるか」、「著作権の帰属」、「契約条件の補足」が適用されるものとし記載される条件以外は本契約条件のとおりとする
25 実費精算を行う（Reimbursement Out-of-Pocket Expence）:  
はい
26 実費精算を行う場合の宿泊上限（国内）（Upper Limit of Accommodation Expenses in the Case of Reimbursement (Domestic)）.Amount:  
8,500
27 実費精算を行う場合の宿泊上限（国内）（Upper Limit of Accommodation Expenses in the Case of Reimbursement (Domestic)）.Currency:  
JPY



---


# ３－１５．注文書の表示項目について_9/11

<table>
<thead>
<tr>
<th>#</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="3">GenericDetail</td>
</tr>
<tr>
<td>⓴</td>
<td>契約期間開始日、終了日</td>
<td>契約期間を表示</td>
</tr>
<tr>
<td>21</td>
<td>基本契約書(日付)</td>
<td>基本契約書（文書名）の締結日付<br>※契約条件で基本契約以外が設定されている場合は表示されません</td>
</tr>
<tr>
<td>22</td>
<td>監督員情報</td>
<td>監督員の表示</td>
</tr>
<tr>
<td>23</td>
<td>添付ファイル</td>
<td>申し送り事項等、バイヤが添付した場合に表示<br>※案件ごとに契約内容を取り決める場合は、本欄に添付されます<br>※複数納期がある場合、「分割支払別表」にて納期等連絡します</td>
</tr>
<tr>
<td>24</td>
<td>出荷先/届け先</td>
<td>納品先情報　※届け先1行目に受領者名が表示されます</td>
</tr>
<tr>
<td>25</td>
<td>請求先</td>
<td>バイヤ側の会社名、住所や電話番号<br>※バイヤ会社の本社情報が表示されます。案件の書面送付先とは異なる場所が表示されている可能性がありますので、送付前にバイヤ担当者に確認ください</td>
</tr>
</tbody>
</table>

---

### 注文書表示例（一部）

- 実費精算を行う場合の宿泊上限（海外）（Upper Limit of Accommodation Expenses in the Case of Reimbursement (Overseas)）Amount: 0
- 実費精算を行う場合の宿泊上限（海外）（Upper Limit of Accommodation Expenses in the Case of Reimbursement (Overseas)）Currency: JPY
- 自動継続を行う（Renew Automatically）: いいえ
- 契約期間開始日（Effective Date）: 2022/07/01
- 契約期間終了日（Expiration Date）: 2022/12/31
- 基本契約書（日付）（Master Agreement Date）: 2022/03/31
- 監督員情報（Supervisor Information）: 張 龍子（株式会社エヌ・ティ・ティ・データ　ＣＯ統本　購買部　企画　部長）
- 添付ファイル: sample_連絡事項.txt (text/plain)、Y_188K_分割支払別表.xlsx (application/vnd.openxmlformats-officedocument.spreadsheetml.sheet)

---

### 出荷先

NTTデータ購買部_TC34F  
日本  
135-6033 東京都 江東区 豊洲3-3-3 豊洲センタービル  

出荷先コード: ADBuyer41341961  
電子メール: xxxxxxxxx@nttdata-hokkaido.co.jp  

---

### 請求先

株式会社エヌ・ティ・ティ・データ_NTT DATA Corporation  
日本  
135-6033 東京都 Tokyo To 江東区 Koto Ku 豊洲 3 の 3 の 3 豊洲センタービル  
_Toyosucenter- Bld., 3-3-3, Toyosu  

---

### 届け先

sample_受取人  
NTTデータ購買部_TC34F  



---


# ３－１５．注文書の表示項目について_10/11

<table>
<thead>
<tr>
<th>#</th>
<th>項目名</th>
<th>説明</th>
</tr>
</thead>
<tbody>
<tr>
<td>26</td>
<td>購入申請明細番号</td>
<td>
当該明細に関する情報
<ul>
<li>品番/説明</li>
<li>種類
<ul>
<li>※システム制約により、すべての契約で「サービス」が表示されます。具体的な内容は下段の説明内容で確認ください</li>
</ul>
</li>
<li>数量</li>
<li>希望納入日</li>
<li>単価、合計、税情報</li>
</ul>
</td>
</tr>
<tr>
<td>27</td>
<td>状況</td>
<td>
請求書発行状況やオーダー確認の実施状況が記載されます  
例：オーダー確認実施済み、請求書発行済みの場合  
　１ 請求書発行済み  
　１ - 確認済み - 特記なし
</td>
</tr>
<tr>
<td>28</td>
<td>税</td>
<td>消費税情報</td>
</tr>
<tr>
<td>29</td>
<td>詳細</td>
<td>
明細情報の詳細  
※商品分類によって表示項目が異なります
</td>
</tr>
</tbody>
</table>

---

注文書明細のイメージ例（左側の画像部分）：

<table>
<thead>
<tr>
<th>明細番号</th>
<th>購入日程行の数</th>
<th>品番/説明</th>
<th>種類</th>
<th>返品</th>
<th>数量（単位）</th>
<th>希望納入日</th>
<th>単価</th>
<th>小計</th>
<th>税</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>SC107-020101<br>開発フェーズにおける委託契約</td>
<td>サービス</td>
<td>1（総額）</td>
<td>2022年12月31日</td>
<td>¥1,000,000 JPY</td>
<td>¥1,000,000 JPY</td>
<td>¥100,000 JPY</td>
</tr>
</tbody>
</table>

---

状況欄（番号27）  
```
1 - 未確認 -
```

---

税情報欄（番号28）

<table>
<thead>
<tr>
<th>税カテゴリ</th>
<th>税率(%)</th>
<th>課税対象金額</th>
<th>税額</th>
<th>課税地</th>
<th>説明</th>
<th>免除の詳細</th>
</tr>
</thead>
<tbody>
<tr>
<td>消費税</td>
<td>10</td>
<td>¥1,000,000 JPY</td>
<td>¥100,000 JPY</td>
<td>72_外税10%仕入_Tax excluded from the price(10%)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

---

詳細欄（番号29）

```
GenericDetail
納入物がある (There Are Deliverables) : はい
納入物の名称 (Names of the Deliverables) : sample_納入物
事前確認/検査を行う (Make a Preliminary Check/Inspection) : はい
事前確認/検査基準文書（文書名）(Preliminary Check/Inspection Standard Document (Document Name)) : sample_基準文書
事前確認/検査基準文書（日付）(Preliminary Check/Inspection Standard Document (Date)) : 2022/07/01
```

---

© 2022 NTT DATA Corporation


---


# ３－１５．注文書の表示項目について_11/11

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>項目名</th>
      <th>説明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>30</td>
<td>購入申請明細番号</td>
<td>明細番号</td>
    </tr>
<tr>
      <td>31</td>
<td>申請者</td>
<td>バイヤ側申請者情報</td>
    </tr>
<tr>
      <td>32</td>
<td>申請番号</td>
<td>購入申請番号</td>
    </tr>
<tr>
      <td>33</td>
<td>コラボレーション依頼</td>
<td>コラボレーション依頼番号<br>※コラボレーション実施時のみ表示</td>
    </tr>
<tr>
      <td>34</td>
<td>依頼タイトル</td>
<td>タイトルの表示<br>※作成ルール“バイヤ会社名/担当者氏名よりサプライヤ組織名/担当者氏名へ_案件名”<br>※コラボレーション実施時のみ表示</td>
    </tr>
<tr>
      <td>35</td>
<td>金額補足欄</td>
<td>発注金額や発注に関する連絡事項<br>※バイヤが入力した場合のみ表示されます</td>
    </tr>
<tr>
      <td>36</td>
<td>支払方法</td>
<td>発注元(バイヤ)に応じた支払方法の表示<br>・バイヤ側がNTTデータの場合は「PF払い」か「現金払い」のいずれか<br>・バイヤ側がNTTデータグループの場合は「現金払い」のみ</td>
    </tr>
<tr>
      <td>37</td>
<td>契約締結方法</td>
<td>契約締結方法</td>
    </tr>
<tr>
      <td>38</td>
<td>支払条件・検収条件</td>
<td>契約内容に合わせた支払条件・検収条件<br>例： 1_一括支払(固定額)<br>4_毎月支払(固定額).毎月検収</td>
    </tr>
<tr>
      <td>39</td>
<td>小計</td>
<td>税抜注文金額</td>
    </tr>
<tr>
      <td>40</td>
<td>合計(概算)</td>
<td>税込注文金額<br>※契約が概算契約かどうかに関わらず「(概算)」と表示される仕様です。<br>製品購入の場合、（概算）の表示があったとしても確定額での契約となり、表示金額が発注金額となります</td>
    </tr>
  </tbody>
</table>

> **その他の情報**  
> 購入申請明細番号: 1  
> 申請者: 青木 麻美子（NTTデータ/CO統本 購買部 企画 / CO統本 購買部 企画 / 課長代理 / Kdcxrsum.Hdudjxfkm@staging.nttdata.com）  
> 申請番号: PR14563  
> コラボレーション依頼: PR14563-R2372  
> 依頼タイトル: sample_タイトル  

> **金額補足欄 (Amount Description):**  
> sample_金額補足欄  
> 支払方法 (Payment Method): 1_現金払い_Cash payment  
> 契約締結方法 (Method of concluding a contract): 2_注文書＋請書_Purchase order and confirmation  
> 支払条件・検収条件 (Payment conditions / Acceptance conditions): 8_分割支払（不定期）_Irregular payment  
> 分類ドメイン: custom  
> 分類コード: 020101  

> オーダーの送信日時: 2022年6月28日（火曜日）午後 10:07 GMT+09:00  
> Ariba Networkでの受信日時: 2022年6月28日（火曜日）午後 10:07 GMT+09:00  
> この注文書の送信者は NTT DATA Admin-S - TEST41TH AN01725546562-T であり、Ariba Network が配送しました。  
> このオーダーと関連付けられた添付があります。オンラインで表示できます。  

<table>
  <tbody>
    <tr>
      <td>小計:</td>
<td>¥ 1,000,000 JPY</td>
    </tr>
<tr>
      <td>税合計（概算）:</td>
<td>¥ 100,000 JPY</td>
    </tr>
<tr>
      <td>合計（概算）:</td>
<td>¥ 1,100,000 JPY</td>
    </tr>
  </tbody>
</table>



---


# （参考）オフライン（CECTRUST-Light、FAX）注文書フォーマット

---

## 旧

取引先様名　　　　　　　　　　　　　　注文番号 XXXXX  
株式会社NTTデータ  

＊＊＊注文書＊＊＊  
下記の通り注文しますので、諾否をご通知ください。

---

概要情報  
・・・・・

仕入先情報  
・・・・・

契約方法及び契約内容  
・・・・・

契約情報  
・・・・・

要求元情報  
・・・・・

支払情報  
・・・・・

詳細情報  
・・・・・

<<<最終ページ>>>

---

## 新

取引先様名　　　　　　　　　　　　　　オーダー番号 XXXXX　※1参照  
株式会社NTTデータ  

＊＊＊注文書＊＊＊  
10日営業日以内に折り返し請書を送付ください。  
送付頂けない場合は商法の定めに従います。　※2参照

---

概要情報  
・・・・・  
> 概要情報や仕入先情報など各項目の詳細情報は契約毎に異なります。

仕入先情報  
・・・・・

要求元情報  
・・・・・

支払情報  
・・・・・

契約条件  
・・・・・

契約情報  
・・・・・

詳細情報  
・・・・・

<<<最終ページ>>>

---

> 青字：旧システムとの変更点


---


# ※1 オフライン（CECTRUST-Light、FAX）注文書番号体系について

<table>
<thead>
<tr>
<th>旧</th>
<th>新</th>
</tr>
</thead>
<tbody>
<tr>
<td>
取引先様名  
注文番号 XXXXX  
株式会社NTTデータ  
＊＊＊注文書＊＊＊  
・・・・・  
契約情報  
注文受付番号：Uで始まる10桁の番号  
契約番号：12桁の番号  
・・・・・  
詳細情報  
明細項番01　基本統一伝票番号①：12桁の番号  
明細項番02　基本統一伝票番号②：12桁の番号  
・・・・・  
</td>
<td>
取引先様名  
オーダー番号 XXXXX  
株式会社NTTデータ  
＊＊＊注文書＊＊＊  
・・・・・  
契約情報  
注文受付番号：Uで始まる10桁の番号  
~~契約番号：12桁の番号~~  
・・・・・  
詳細情報  
明細項番01　基本統一伝票番号①：12桁の番号  
明細項番02　基本統一伝票番号②：12桁の番号  
・・・・・  
</td>
</tr>
<tr>
<td colspan="2">
> 【補足】  
> * 「契約番号」の番号体系は新システムではございません  
> * 変更注文書が発行された場合、オーダー番号のVerが上がります  
> （例：V0 ⇒ V1）  
>  
> 【補足】1明細につき番号は1つ（旧システム通りです）
</td>
</tr>
</tbody>
</table>



---


# ※2 オフライン（CECTRUST-Light、FAX）注文書見出し文について

> （注）人材派遣：事務派遣、もしくはSE派遣

<table>
  <thead>
    <tr>
      <th>契約締結方法</th>
      <th>商品分類</th>
      <th>帳票見出し文</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>「注文書」</td>
<td>全て</td>
<td>下記のとおり注文しますので、諾否をご通知ください。</td>
    </tr>
<tr>
      <td rowspan="2">「注文書・請書」</td>
<td>「人材派遣」</td>
<td>10営業日以内に折り返し派遣承諾書を送付ください。</td>
    </tr>
<tr>
      <td>「人材派遣」以外</td>
<td>10営業日以内に折り返し請書を送付ください。送付頂けない場合は商法の定めに従います。</td>
    </tr>
<tr>
      <td rowspan="2">「契約書」</td>
<td>「人材派遣」</td>
<td>10営業日以内に折り返し派遣承諾書を送付ください。注文書発出後、速やかに契約書を取り交わすものとします。</td>
    </tr>
<tr>
      <td>「人材派遣」以外</td>
<td>注文書発出後、速やかに契約書を取り交わすものとします。</td>
    </tr>
<tr>
      <td>「その他」</td>
<td>全て</td>
<td>下記のとおり注文しますので、諾否をご通知ください。</td>
    </tr>
  </tbody>
</table>



---


# 改訂履歴


---


# 改訂履歴

<table>
    <tr>
        <td>項番</td>
<td>改訂日</td>
<td>改訂箇所</td>
<td>改訂概要</td>
<td>版数</td>
    </tr>
<tr>
        <td>1</td>
<td>2019/11/18</td>
<td>-</td>
<td>第1版完成</td>
<td>1.0</td>
    </tr>
<tr>
        <td>2</td>
<td>2020/3/11</td>
<td>P28、29</td>
<td>オーダー詳細確認時に「さらに表示」を押下することを追加
<br/>
及び、添付ファイルの確認を追加</td>
<td>1.1</td>
    </tr>
<tr>
        <td>3</td>
<td>2020/8/4</td>
<td>P12、13
P14、15
P16、17
P18
P27
P36</td>
<td>下記事項について追加
<br/>
・POバージョンの採番ルール
<br/>
・注文書/請書の保存期間とDL方法
<br/>
・コラボレーション対象案件の判別
<br/>
・変更注文発行条件とオーダー確認
<br/>
・コラボレーション画面のオーダー検索
<br/>
・オーダー確認後の対応</td>
<td>1.2</td>
    </tr>
<tr>
        <td>4</td>
<td>2020/10/1</td>
<td>-</td>
<td>Aribaレイアウト変更に伴う画面キャプチャ修正</td>
<td>1.3</td>
    </tr>
<tr>
        <td rowspan="4">５</td>
        <td rowspan="4">2020/12/25</td>
<td>２－２</td>
<td>「注文書上のコラボレーション依頼番号表示箇所」：新規作成</td>
        <td rowspan="4">2.1</td>
    </tr>
<tr>
        <td>２－６</td>
<td>「注文書および注文請書の保存期間とダウンロード方法」：新規作成</td>
    </tr>
<tr>
        <td>３－４</td>
<td>「オーダー確認画面表示手順 -Ariba-_3/3」：内容更新</td>
    </tr>
<tr>
        <td>３－６</td>
<td>「オーダー確認実施手順_1/8」：内容更新</td>
    </tr></table>



---


# 改訂履歴

<table>
    <thead>
    <tr>
        <th>項番</th>
        <th>改訂日</th>
        <th>改訂箇所</th>
        <th>改訂概要</th>
        <th>版数</th>
    </tr>
    </thead>
    <tr>
        <td rowspan="4">５</td>
        <td rowspan="4">2020/12/25</td>
<td>３－１０</td>
<td>「オーダー表示の一覧をExcel形式で出力する」：新規作成</td>
        <td rowspan="4">2.1</td>
    </tr>
<tr>
        <td>３－１１</td>
<td>「監督員変更の場合の注文請書の要否について」：新規作成</td>
    </tr>
<tr>
        <td>３－１２</td>
<td>「注文情報から移行案件の特定方法」：新規作成</td>
    </tr>
<tr>
        <td>参考</td>
<td>「オフライン（CECTRUST-Light、FAX）注文書フォーマット」新規作
<br/>
成</td>
    </tr>
<tr>
        <td rowspan="6">６</td>
        <td rowspan="6">2022/1/18</td>
<td>ー</td>
<td>UI変更に伴い、画面キャプチャを最新版に更新</td>
        <td rowspan="6">2.2</td>
    </tr>
<tr>
        <td>１－１</td>
<td>「本手引書に関して」：内容更新</td>
    </tr>
<tr>
        <td>２－５</td>
<td>「注文変更時のPOバージョンの採番ルール」について：削除
<br/>
「注文書および注文請書のデータ削除条件設定方法」：新規作成</td>
    </tr>
<tr>
        <td>２－９</td>
<td>「変更注文書の発行条件とオーダー確認の実施について」：内容更新</td>
    </tr>
<tr>
        <td>２－１０</td>
<td>「製品購入(ソフトウェア)で契約期間が伴わない契約について」：新規
<br/>
作成</td>
    </tr>
<tr>
        <td>２－１１</td>
<td>「自動更新条件付き保守契約の変更契約発出について」：新規作成</td>
    </tr></table>



---


# 改訂履歴

<table>
    <thead>
    <tr>
        <th>項番</th>
        <th>改訂日</th>
        <th>改訂箇所</th>
        <th>改訂概要</th>
        <th>版数</th>
    </tr>
    </thead>
    <tr>
        <td rowspan="8">7</td>
        <td rowspan="8">2022/1/18</td>
<td>２－１２</td>
<td>「旧システムからの移行案件の注文情報の変更について」：新規作成</td>
        <td rowspan="8">2.2</td>
    </tr>
<tr>
        <td>２－１３</td>
<td>「初期移行案件に対する取消注文について」：新規作成</td>
    </tr>
<tr>
        <td>２－１４</td>
<td>「緊急修理の注文書上の表示について」：新規作成</td>
    </tr>
<tr>
        <td>３－８</td>
<td>「オーダー状況」：内容更新（ページ追加）</td>
    </tr>
<tr>
        <td>３－１２</td>
<td>「注文情報から移行案件の特定方法」：削除
<br/>
「システム上変更契約時に編集できない項目への対応について」：新
<br/>
規作成</td>
    </tr>
<tr>
        <td>３－１３</td>
<td>「注文情報画面のコメント掲載内容について」：新規作成</td>
    </tr>
<tr>
        <td>３－１４</td>
<td>「注文額の概算表示について」：新規作成</td>
    </tr>
<tr>
        <td>３－１５</td>
<td>「注文書の表示項目について」：新規作成</td>
    </tr></table>



---


# 改訂履歴

<table>
    <thead>
    <tr>
        <th>番</th>
        <th>改訂日</th>
        <th>改訂箇所</th>
        <th>改訂概要</th>
        <th>版数</th>
    </tr>
    </thead>
    <tr>
        <td rowspan="11">8</td>
        <td rowspan="11">2022/7/25</td>
<td>１－１</td>
<td>「本手引書に関して」：内容更新</td>
        <td rowspan="11">２.３</td>
    </tr>
<tr>
        <td>２－５</td>
<td>画面キャプチャを含む説明文を全面変更</td>
    </tr>
<tr>
        <td>２－９</td>
<td>注意書きを追記</td>
    </tr>
<tr>
        <td>２－１１</td>
<td>注意書きを追記</td>
    </tr>
<tr>
        <td>２－１２</td>
<td>画面キャプチャを含む説明文を変更</td>
    </tr>
<tr>
        <td>２－１３</td>
<td>注意書きを追記</td>
    </tr>
<tr>
        <td>２－１４</td>
<td>「緊急修理の注文書上の表示について_1/2」：説明文を修正</td>
    </tr>
<tr>
        <td>３－４</td>
<td>「オーダー確認画面表示手順-Ariba-_3/3」：複数単金に関する別紙
<br/>
資料の言及を削除（別途、整理予定）</td>
    </tr>
<tr>
        <td>３－５</td>
<td>説明文を修正</td>
    </tr>
<tr>
        <td>３－６</td>
<td>「オーダー確認実施手順_2/8」：注意書きを追記</td>
    </tr>
<tr>
        <td>３－７</td>
<td>CECTrustLightの操作方法について追記</td>
    </tr></table>



---


# 改訂履歴

<table>
  <thead>
    <tr>
      <th>番</th>
      <th>改訂日</th>
      <th>改訂箇所</th>
      <th>改訂概要</th>
      <th>版数</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">8</td>
      <td rowspan="3">2022/7/25</td>
<td>３－１２</td>
<td>「システム上変更契約時に編集できない項目への対応について_2/2」：注意書きを追記</td>
      <td rowspan="3">2.3</td>
    </tr>
<tr>
      <td>３－１４</td>
<td>注意書きを追記</td>
    </tr>
<tr>
      <td>３－１５</td>
<td>「システム開発」の注文書を追加</td>
    </tr>
  </tbody>
</table>



---


NTT DATA  
Trusted Global Innovator

© 2022 NTT DATA Corporation
