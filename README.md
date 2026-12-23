# PowerPlatform-PowerApps-PowerAutomate-Dataverse-Import-Export

Dataverse への一括インポート／エクスポート

## 書き出しの方法の選び方

| 目的 | 方法 |
| --- | --- |
| Excel で直してから、アプリに取り込み直す | 2. 静的ワークシート |
| Excel で、最新のデータを何度も見る | 4. 動的ワークシート |
| 一覧で選んだ行だけを書き出す | 6. レコードを選択 |
| テーブルの主な列を CSV にして、別の環境に取り込む | 1. データのエクスポート |
| 選択肢 (複数)、関連の ID、作成日などを含めて、定期的に書き出す | 7. ListItems |
| BigInt の列も含めて書き出す | 9. DataverseWebApiListItems |

### 方法ごとの違い

`MyItem` テーブルの 1 行を、10 通りの方法で書き出した結果です。リンク先に、書き出したファイルがあります。

| 方法 | 行数の上限 | 選択肢 | 関連 (ルックアップ) | 含まれない列 | 手間 |
| --- | --- | --- | --- | --- | --- |
| [1. データのエクスポート](Data/Exported/MyItems/1.%20%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%EF%BC%9E%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%EF%BC%9E%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%EF%BC%9E%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88) | 行数の記載なし。12 分を超えると失敗する | 表示名 | GUID。`MySystemUser` は Microsoft Entra ID のオブジェクト ID、`MyCustomer` は含まれない | 選択肢 (複数)、所有者、作成者、作成日、更新者、更新日。`MyBigInteger` は空 | テーブルごとに画面で操作する |
| [2. 静的ワークシート](Data/Exported/MyItems/2.%20%E3%83%A2%E3%83%87%E3%83%AB%E9%A7%86%E5%8B%95%E5%9E%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%9EExcel%E3%81%AB%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%EF%BC%9E%E9%9D%99%E7%9A%84%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%B7%E3%83%BC%E3%83%88) | 100,000 行 | 表示名 | 名前 | ビューにない列 | ビューごとに画面で操作する |
| [3. 静的ワークシート (ページのみ)](Data/Exported/MyItems/3.%20%E3%83%A2%E3%83%87%E3%83%AB%E9%A7%86%E5%8B%95%E5%9E%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%9EExcel%E3%81%AB%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%EF%BC%9E%E9%9D%99%E7%9A%84%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%B7%E3%83%BC%E3%83%88%EF%BC%88%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E3%81%BF%EF%BC%89) | 表示中のページ | 表示名 | 名前 | ビューにない列 | ページごとに画面で操作する |
| [4. 動的ワークシート](Data/Exported/MyItems/4.%20%E3%83%A2%E3%83%87%E3%83%AB%E9%A7%86%E5%8B%95%E5%9E%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%9EExcel%E3%81%AB%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%EF%BC%9E%E5%8B%95%E7%9A%84%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%B7%E3%83%BC%E3%83%88) | 100,000 行 | 表示名 | 名前 | 書き出すときに選ばなかった列 | 1 回書き出せば、Excel で更新できる |
| [5. 動的ピボットテーブル](Data/Exported/MyItems/5.%20%E3%83%A2%E3%83%87%E3%83%AB%E9%A7%86%E5%8B%95%E5%9E%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%9EExcel%E3%81%AB%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%EF%BC%9E%E5%8B%95%E7%9A%84%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB) | 100,000 行 | 集計用 | 集計用 | 書き出すときに選ばなかった列 | 1 回書き出せば、Excel で更新できる |
| [6. レコードを選択](Data/Exported/MyItems/6.%20%E3%83%A2%E3%83%87%E3%83%AB%E9%A7%86%E5%8B%95%E5%9E%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%9E%E3%83%AC%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E9%81%B8%E6%8A%9E%EF%BC%9EExcel%E3%81%AB%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88) | 選択した行 | 表示名 | 名前 | ビューにない列 | 行を選んで操作する |
| [7. ListItems](Data/Exported/MyItems/7.%20%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%95%E3%83%AD%E3%83%BC%EF%BC%9EListItems) | 100,000 行 | 値と表示名 | GUID、名前、参照先のテーブル名 | BigInt | フローを実行する |
| [8. GetItem](Data/Exported/MyItems/8.%20%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%95%E3%83%AD%E3%83%BC%EF%BC%9EGetItem) | 1 行 | 値と表示名 | GUID、名前、参照先のテーブル名 | BigInt | フローを実行する |
| [9. DataverseWebApiListItems](Data/Exported/MyItems/9.%20%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%95%E3%83%AD%E3%83%BC%EF%BC%9EDataverseWebApiListItems) | 5,000 行 | 値 | GUID | なし | フローを実行する |
| [10. DataverseWebApiGetItem](Data/Exported/MyItems/10.%20%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%95%E3%83%AD%E3%83%BC%EF%BC%9EDataverseWebApiGetItem) | 1 行 | 値 | GUID | なし | フローを実行する |

- 7 から 10 の「値」は、`100000000` のような数値です。複数の選択肢は `100000000,100000001` のようにコンマで区切られます
- Excel では、複数の選択肢は `MyChoice1; MyChoice2` のように、表示名がセミコロンで区切られます
- ファイル列には、どの方法でもファイルの ID が入ります。ファイルの中身は書き出しません
- 画像列は、CSV と JSON では Base64 の文字列、Excel では空になります
- 列ごとの対応は、CSV と JSON (1、7 ～ 10) が [CSV.md](CSV.md)、Excel (2 ～ 6) が [EXCEL.md](EXCEL.md) にあります

行数の上限は、次の公式ドキュメントで 2026 年 12 月に確認しました。

- [Excel または CSV からデータをインポートし、CSV にエクスポートする](https://learn.microsoft.com/power-apps/maker/data-platform/data-platform-import-export)
- [静的ワークシートへのエクスポート](https://learn.microsoft.com/power-apps/user/export-excel-static-worksheet)
- [動的ワークシートへのエクスポート](https://learn.microsoft.com/power-apps/user/export-excel-dynamic-worksheet)
- [行を一覧にする (Power Automate)](https://learn.microsoft.com/power-automate/dataverse/list-rows)
- [ページングされた結果 (Web API)](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query/page-results)

## 取り込むときの注意

2023 年 4 月に、書き出した CSV をデータフローで取り込んだときの結果です。

- 選択肢 (複数) の列は、値と表示名のどちらでも、区切り文字を変えても取り込めなかった。[関連する質問](https://powerusers.microsoft.com/t5/Microsoft-Dataverse/Dataflow-standard-v2-Integration-of-multiple-choices/td-p/872942)
- `ChildItem` の親は、`ParentItem` の代替キー (`ya_name`) で指定する。書き出した CSV の GUID のままでは「A record with the specified key values does not exist」というエラーになる。[GUID を名前に置き換えた CSV](Data/Exported/ParentChildItems/1.%20%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%EF%BC%9E%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%EF%BC%9E%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%EF%BC%9E%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88/ya_childitems_parentitem%E3%82%92name%E3%81%AB%E7%BD%AE%E6%8F%9B.csv) を使う
- 親を GUID で指定する場合は、Excel アドインを使う

## ソリューション 1.1.0.0 の使い方

`Solutions/Sasago_1_1_0_0.zip` をインポートします。1.0.0.0 は、接続参照が含まれていないため、ほかの環境にはインポートできません。

インポートのときに、次の値を設定します。

- 接続: Microsoft Dataverse と `HTTP with Microsoft Entra ID (事前承認)`。後者は `DataverseWebApi` で始まる 2 つのフローだけが使う
- 環境変数 `環境の URL` (`ya_SasagoEnvironmentUrl`): Web API を呼び出す環境の URL。例: `https://yourorg.crm7.dynamics.com`。末尾の `/` は付けない

### ListItems

`MyItem` の全行を CSV にします。CSV は、実行の履歴の `CSV テーブルの作成` で確認できます。

- 入力の [書き出す列] に、列の論理名をコンマで区切って入力する。空なら、すべての列を書き出す。画像やリッチテキストの列は 1 行のサイズが大きいので、行数が多いときは必要な列だけを指定する
- 書き出した件数と、別に数えた元の件数を比べ、違うときは「失敗」で終わる。両方の件数は `件数` で確認できる

### 1.0.0.0 からの変更点

- 接続参照をソリューションに入れた
- `DataverseWebApiListItems` と `DataverseWebApiGetItem` の URL を環境変数に替えた
- `ListItems` に改ページを設定し、上限を 5,000 行から 100,000 行にした。件数の照合を加え、`ya_name` が空の行も書き出すようにした
- 削除済みのデータフローの定義 (3 つ) を外した。取り込み元のファイルが特定の環境の OneDrive にあり、ほかの環境では使えないため

---

Copyright (c) 2023 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
