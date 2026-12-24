# SPDX Lite ガイドライン (日本語版)

本文書は、組織間で授受されるオープン ソース ソフトウェア (Open Source Software, OSS)とその他のソフトウェア パッケージに関して、主にOSSライセンスを遵守するために必要となる「ライセンス情報[^licenseinfo]」を作成する手順を示す事を目的としています。本文書では、ライセンス情報の授受を容易に行うための情報共有フォーマットとして、SPDX Liteを取り上げ、その記載方法などをガイドします。なお、SPDX Lite自体は汎用的に利用可能ですが、本文書における解説や事例としては、一般ユーザーに広範囲に配布（販売）される製品（組込み機器）を想定して記載しています。

[^licenseinfo]:本ドキュメントではOSSの配布に伴い提供すべき各種情報、その他のソフトウェア パッケージに関わるライセンス条件などを示す情報を、総称して「ライセンス情報」と記載します。

## 目次

1. [ライセンス情報の必要性](#1-ライセンス情報の必要性)
1. [必要なライセンス情報の項目](#2-必要なライセンス情報の項目)
1. [ライセンス情報の作成手順](#3-ライセンス情報の作成手順)
1. [ライセンス情報のテンプレートと記載例](#4-ライセンス情報のテンプレートと記載例)

## 1. ライセンス情報の必要性 

OSSは、ソフトウェア開発には必要不可欠なものとなっています。OSSは誰でも自由に利用できますが、利用するためには一定の条件に従う必要があります。その条件に従うために、利用しているOSSのライセンス情報が必要になります。

OSSが製品に組み込まれて販売されるまでには、OSSを入手して部品に組み込む会社、その部品を入手して製品に組み込む会社、その製品を購入してエンドユーザへ販売する会社といったように複数の企業が関係します。OSSのライセンスを遵守するためには、これらサプライチェーン上に位置する全ての企業が正確なライセンス情報を提供することが必要になります。サプライチェーン上で1社でもライセンス情報を正確に提供できないと、その企業より下流にある企業全てがOSSライセンスを遵守できなくなります。OSSのサプライチェーンに関係する担当者全員が理解して正確に作業することによって、適切にOSSの各ライセンスの条件を遵守することが可能になります。

ライセンス情報の必要性についての詳細は、[「オープンソースソフトウェアライセンス遵守に関する一般公衆ガイド」](https://github.com/OpenChain-Project/Reference-Material/blob/master/OpenChain-Supplier-Education/en/Legacy/Supplier-Education-Leaflet-OpenChain-2.0-(Pre-ISO-IEC-5230)/ja/supplier-leaflet-ja.pdf)を参照して下さい。

組織間でOSSを授受する際に、同時にライセンス情報を添付するには、以下の二つの課題があります。

・ライセンス情報には、OSS名や、そのバージョン、入手先など多岐に渡る情報が含まれるため、担当者が全体を正確に理解しないと、不十分な情報しか提供されない可能性があります。

・受け取る側が要求するフォーマットや、そのフォーマットに含まれる情報は、組織によって異なることがあるため、提供側組織における業務が煩雑になる可能性があります。

上記課題を検討した上で、本文書は、必要十分で最低限のライセンス情報を定義することで、簡単で正確なライセンス情報の生成が誰にでも可能となることを目指しています。また、必要十分で最低限のライセンス情報をSPDX Liteとして定義し、SPDX仕様に提案しています[^spdxlite]。以下では、簡単にSPDXおよびSPDX Liteについて説明します。

[^spdxlite]: この表現は現在では正確ではありませんが、歴史的経緯を尊重してこのままにしておきます。SPDX LiteはSPDX 2.2でSPDXの一部（Appendix VIII）として取り込まれました(SPDX 2.3ではAnnex G)。なお、本ガイドラインはSPDX 2.2/2.3を対象としており、SPDX 3.0以降には対応していません。

#### SPDX

ライセンス情報を扱うためのプロジェクトとして、Linux Foundation傘下に[Software Package Data Exchange (SPDX) Workgroup](https://spdx.dev/)[^spdx]があります。
SPDX Workgroupは、SPDXフォーマットを定義しており、このフォーマットは、ソフトウェア パッケージに関連するソフトウェア名やバージョン、ライセンス、著作権表示などの情報を共有するための標準的なフォーマットです。以下、単にSPDXと記載した場合には、SPDXフォーマットのことを示します。また、OSSのコードをスキャンしてSPDXフォーマットでライセンス情報を出力するツール（[FOSSology](https://www.fossology.org/)等）も公開されています。

[^spdx]: SPDXは現在"System Package Data Exchange"の略ですが、ここも歴史的経緯を尊重してこのままにしておきます。SPDX Lite提案当時は"Software Package Data Exchange"の略でした。

#### SPDX Lite

SPDXはライセンス情報を共有するために非常に優れたフォーマットです。 しかし、ツールのスキャンにより得られるSPDX準拠のライセンス情報は、えてして膨大なものとなり、手作業によりライセンス情報を作成する組織において、コンプライアンス維持の上で課題となっていることも事実です。 そこで、SPDX Liteが、サプライチェーンにおけるライセンス条件の遵守のために、最低限の必須情報を記述するためのフォーマットとして、定義されました。 実ビジネスで運用されていて実績のあるデータを集め、それらを、定義するために十分な内容としています。 したがって、ツールによるライセンス情報収集と並行して、手作業・目視によるライセンス情報授受が可能な項目をリストアップしています。

以下はSPDX Liteのサンプルです。 spread sheetなどに必要なライセンス情報を入力するだけで簡単に作成できます。

![spdx-lite](https://user-images.githubusercontent.com/21073492/59993340-ee596500-968a-11e9-8783-5cf9a95ee351.png)

#### SPDXとSPDX Liteの位置づけ

SPDX Liteは、必要な項目（タグ）について、手書き入力や人手による視認を行う際の作業を考慮し、必要な情報に厳選しています。 SPDXの定義で必須とされるタグについてはSPDX Liteでも含まれており、下記の特徴を持っています。

* **記載内容の厳選と必須なライセンス情報は網羅**
  * 必要な情報が厳選されている一方で、必須なライセンス情報は含んでいるため、議論のベース、初心者の誘導という点でSPDX Liteはベスト
* **一つのソフトウェア パッケージに、一つのライセンス情報を記載するという平易な構成**
  * 付加的な情報が含まれない平易な構成であるため、人による高い可読性を維持できる
* **SPDXのMandatory（必須）な項目をすべて包含**
  * 本家SPDXとの互換性があるため、SPDX関連の各種ツールを用いたSPDX Liteファイルの運用・管理も容易にできる

当然ながら、SPDXフォーマットによるライセンス情報は、細やかな記載が可能であり、ソフトウェア パッケージ全体に含まれるすべてのソースコードの情報を詳細に記載できます。そのため、サプライチェーン上でSPDXかSPDX Liteのどちらのフォーマットで授受するかはもちろん、「ベースとしてSPDX Liteを活用しつつ、必要に応じて詳細情報を追加・拡張して運用する」 といった柔軟な対応も含め、目的に応じてビジネス当事者間の議論で決定すればよいと、言えます。

## 2. 必要なライセンス情報の項目

SPDX Liteの項目と各項目の必要な理由を以下に記載します。

**※ 表中の "cardinality of SPDX" の表記ルールについて**
- "cardinality of SPDX"がMandatory（必須）の項目はSPDXの仕様を満たすために必須な項目です。
- Optional（任意）の項目は、SPDXの仕様としてはOptionalですが、SPDX Liteの仕様としては記載されることが必要です。
- Conditionalの項目については、SPDX Liteにおいても記載が任意の項目です。
- "cardinality of SPDX"で、manyと記載されている項目は、SPDXフォーマットからの変換などを行った場合に、同名称のタグが複数存在し得ることを示していますが、oneであれば、一つのSPDX Liteファイルの中に、同名称のタグは一つだけ存在することになります。


### SPDX Liteの項目一覧
| # | corresponding SPDX v2.2 section no. | License Info. (tag) | cardinality of SPDX |
|:-----|:----|:-----------------------|:--------------|
|L1.1  |2.1  | SPDX Version           | Mandatory, one |
|L1.2  |2.2  | Data License           | Mandatory, one |
|L1.3  |2.3  | SPDX Identifier        | Mandatory, one |
|L1.4  |2.4  | Document Name          | Mandatory, one |
|L1.5  |2.5  | SPDX Document Namespace| Mandatory, one |
|L1.6  |2.8  | Creator	              | Mandatory, one or many |
|L1.7  |2.9  | Created                | Mandatory, one |
|L2.1  |3.1  | Package Name           | Mandatory, one |
|L2.2  |3.2  | Package SPDX Identifier| Mandatory, one |
|L2.3  |3.3  | Package Version        | Optional, one |
|L2.4  |3.4  | Package File Name      | Optional, one |
|L2.5  |3.7  | Package Download Location | Mandatory, one (v2.2) / Optional, one (v2.3) |
|L2.6  |3.8  | Files Analyzed         | Optional, one |
|L2.7  |3.11 | Package Home Page      | Optional, one |
|L2.8  |3.13 | Concluded License      | Mandatory, one (v2.2) / Optional, one (v2.3)[^v2.3]|
|L2.9  |3.15 | Declared License       | Mandatory, one (v2.2) / Optional, one (v2.3)[^v2.3]|
|L2.10 |3.16 | Comments on License    | Optional, one |
|L2.11 |3.17 | Copyright Text         | Mandatory, one |
|L2.12 |3.20 | Package Comment        | Optional, one |
|L3.1  |6.1  | License Identifier     | Conditional (mandatory, one) |
|L3.2  |6.2  | Extracted Text         | Conditional (mandatory, one) |
|L3.3  |6.3  | License Name           | Conditional (mandatory, one) |
|L3.4  |6.5  | License Comment        | Conditional (mandatory, one) |

[^v2.3]: ライセンス関連の記載はSPDX（本体）のv2.2では必須でしたが、（本体の）v2.3では必須ではなくなりました。SPDX Liteはライセンス情報の授受を主目的に使われることを想定していますので、v2.2、v2.3のどちらでも、この項目の記載は必須です。

各タグの内容で特定できない項目がある場合は、"NOASSERTION"を記載します。

### L1.1  SPDX Version
SPDXの仕様のバージョンを記載します。
本項目はSPDXのどの仕様に従っているかを特定するために利用します。

### L1.2  Data License
SPDX Liteファイルのライセンスを記載します。
SPDXの仕様に従うためには、本項目には"CC0-1.0"と記載します。

### L1.3  SPDX Identifier
SPDX Liteファイルの識別子です。SPDXの仕様に従い、ここには"SPDXRef-DOCUMENT"と記載します。

### L1.4  Document Name
SPDX Liteファイルのファイル名を記載します。

### L1.5  SPDX Document Namespace
Uniform Resource Identifier（URI）を使用してSPDX Liteファイルの名前空間を記載します。
各SPDX Liteファイルで一意になるように決めてください。本項目はSPDX Liteファイルを外部から参照するために利用します。

### L1.6  Creator
SPDX Liteファイルの作成者を記載します。
本項目は誰が (ツールの場合は、何が)作成したかを特定するために利用します。
- 個人は「Person:」を記載します。
- 組織は「Organization:」を記載します。
- ツールは「Tool:」を記載します。

### L1.7  Created
SPDX Liteファイルを作成した日時を記載します。

### L2.1  Package Name
ソフトウェア パッケージの名称を記載します。
本項目は使用しているソフトウェアを特定するために利用します。

### L2.2  Package SPDX Identifier
ソフトウェア パッケージの識別子です。SPDX Liteファイルの中で一意になるように決めてください。それ以外は提供する側で自由に決めて構いません。本項目はソフトウェア パッケージの名称などだけでは区別できないパッケージを区別するために利用します。
SPDX Liteファイルを結合したりツールに取り込んだりする場合に一意であることを保証するのは受領側の責任です。

### L2.3  Package Version
ソフトウェア パッケージのバージョンを記載します。
本項目は使用しているソフトウェアのバージョンを特定するために利用します。

### L2.4  Package File Name
ソフトウェア パッケージの実ファイル名を記載します。
本項目は使用しているソフトウェアの実ファイルを特定するために利用します。 これはPackage Nameと実ファイルが名称の違いにより、関連付けできない場合があるため本項目を必要とします。

### L2.5  Package Download Location
ソフトウェア パッケージの入手先（ダウンロードしたURL等）を記載します。
本項目は使用しているソフトウェアと同じソフトウェア（ソースコードやパッケージファイル）を入手するために利用します。ダウンロードURLが存在しない場合（物理媒体で納品する場合など）は NOASSERTION と記載します。

### L2.6  Files Analyzed
SPDX Liteファイルを手作業で作成する場合に"false"を記載します。このタグは、自動化ツールなどが、ライセンス情報をソースコードなどのファイルからスキャンし解析したことを示すタグで、手作業でSPDX Liteファイルを作成した場合には、"false"を記載しなければなりません。

### L2.7  Package Home Page
ソフトウェア パッケージのホームページ（プロジェクトや製品のトップページ・紹介サイト等）を記載します。
本項目は使用しているソフトウェアの脆弱性情報などのコミュニティ情報を入手するために利用します。
情報サイト等がない場合は NOASSERTION と記載します。
※ Package Download Location（L2.5）が「ファイルそのものの取得先」を指すのに対し、Package Home Page（L2.7）は「プロジェクトや製品のWebサイト」を指します。

### L2.8  Concluded License
SPDX Liteファイルの作成者がソフトウェア パッケージに適用されると結論したライセンスを記載します。（例: デュアルライセンス等の複数の選択肢から自組織で選択・特定したライセンスなど）
Concluded LicenseがDeclared Licenseと異なる場合、Comments on Licenseに説明を記載すべきです。 NOASSERTIONと記載する場合には、Comments on Licenseに説明を記載した方が良いです。 本項目は使用しているソフトウェアのライセンスを特定するために利用します。
なお、記載するライセンス名は[SPDX License ListのIdentifier](https://spdx.org/licenses/)（MITやApache-2.0など、主要なオープンソースライセンスの標準識別子）に従って記載する事を推奨します。

### L2.9  Declared License
ソフトウェア パッケージの作成者が宣言したライセンスを記載します。複数のライセンスが含まれている場合は、SPDX構文に従い「AND」や「OR」を用いて併記・列記します（例: LGPL-2.1-only AND MIT）。
なお、記載するライセンス名は[SPDX License ListのIdentifier](https://spdx.org/licenses/)に従って記載する事を推奨します。

### L2.10  Comments on License
SPDX Liteファイルの作成者がライセンスに関連する補足情報やライセンスを結論した（Concluded）理由を記載します。 本項目は「Concluded LicenseとDeclared Licenseが異なる理由」や「判断が困難でNOASSERTIONとした背景」など、ライセンス判断に関する具体的な根拠や留意事項を補足するために利用します。

### L2.11  Copyright Text
ソフトウェア パッケージの著作権表示[^copyrighttext]を記載します。
特定のライセンスでは配布時に著作権表示を提供する必要があります。本項目は使用しているソフトウェアの著作権表示を特定するために利用します。

[^copyrighttext]: ここでの「著作権表示」は法律上の詳細な著作権区分（著作者人格権・財産権等）の分析を求めるものではありません。ソースコード等にテキストとして記載されている、例えば「Copyright 2026 Sample Software Works Inc.」、「(c) 2026 Sample Software Works Inc.」、「Copyright 2018-2022 Project Authors, 2026 Taro Yamada」などの文字列を指します。

### L2.12  Package Comment
本項目は、SPDXの仕様上、自由記載が可能な項目です。SPDX Liteでは、サプライチェーンにおけるライセンス管理に有効な、下記のようなソフトウェア パッケージに関する追加情報を記載することを推奨しています。

**(1) ModificationRecord**
ソフトウェア パッケージが改変されている場合は"true"を、改変されていない場合は"false"を記載します。
OSSのソースコードに独自の修正を加えたり、OSSのソースコードを一部流用する場合は、改変されていると判断するため"true"を記載します。
特定のライセンスでは改変有無に応じた条件が定められているため、本項目を利用してソフトウェアの改変を明示します。
ソフトウェア パッケージが、「"Package Download Location"に記載された入手先からダウンロードしたソフトウェアそのもの」と、「それに対するパッチファイル」のそれぞれ別個のファイルで構成されており、コンパイル段階でパッチが適用される形態をとる場合を考えます。また、それぞれ個別のSPDX Liteファイルで分離管理されているとしましょう。その場合、ソフトウェア パッケージとして提供されるコンパイル前のソフトウェアは、改変されていないため、"false"と記載されることになります。逆に、パッチが適用された状態のソースコードや成果物をひとまとめのパッケージとして提供する場合は、改変ありとして "true" を記載します。

**(2) CompileOptions**
コンパイル オプションによって、適用されるライセンスや対象範囲が変わる場合（例: FFmpegのコンパイルにおいて特定の外部ライブラリを有効化・無効化する設定など）、そのコンパイル オプションを本項目に記載します。これにより、どのようなコンパイル条件でそのライセンスが適用（あるいは除外）されているかを明確にします。

**(3) LinkMethodology**
特定のライセンスではソフトウェアのリンク方法によって、相手方に与える影響が異なります。そのため、ソフトウェアのリンク方法を明示するために本項目を利用します。 ソフトウェア パッケージに含まれるソフトウェアが動的リンク又は静的リンクのどちらを用いているかを記載します。

**(4) Any other sub-tags**
ソフトウェア パッケージに関する、追加情報であれば、上記以外の任意のサブ項目を追加して記載可能です。

### L3.1  License Identifier
[SPDX License List](https://spdx.org/licenses/)（MITやApache-2.0など、主要なオープンソースライセンスの標準識別子一覧）に掲載されていないライセンス（独自ライセンスや商用ライセンス等）の場合、識別子を記載します。SPDX Liteファイルの中で一意になるように決めてください。「LicenseRef-」で始まり、英数字と記号（_-+）からなる文字列であれば、提供する側で自由に決めて構いません。[^LicenseRef]本項目は使用しているソフトウェアのライセンスを特定するために利用します。
SPDX Liteファイルを結合したりツールに取り込んだりしたりする場合に一意であることを保証するのは受領側の責任です。

[^LicenseRef]: 以前ここには「提供する側で自由に決めて構いません。」と書いていましたが、検証ツール等で厳密にチェックされる場合があるため、「LicenseRef-」で始まり、英数字と記号（_-+）からなる文字列にすることを推奨します。

### L3.2  Extracted Text
[SPDX License List](https://spdx.org/licenses/)に掲載されていないライセンスの場合、ライセンス条文を記載します。
本項目は使用しているソフトウェアのライセンスを補足するために利用します。

### L3.3  License Name
[SPDX License List](https://spdx.org/licenses/)に掲載されていないライセンスの場合、ライセンス名を記載します。
本項目は使用しているソフトウェアのライセンス名を特定するために利用します。

### L3.4  License Comment
[SPDX License List](https://spdx.org/licenses/)に掲載されていないライセンスの場合、ライセンスに関連する情報を記載します。
本項目は使用しているソフトウェアのライセンスを補足するために利用します。


## 3. ライセンス情報の作成手順

ライセンス情報は分かる範囲でできる限り記載することが大切です。 ソフトウェアサプライチェーンにおいて、ライセンス情報を受け取る側はライセンスを遵守するために少しでも多くの情報を必要とします。そのため、明確でない場合もできる限りのライセンス情報を記載してコメントに明確でない旨を記載することを推奨します。

ライセンス情報を記載したファイル(SPDX, SPDX Liteなど)を作成するには、ソースコードをスキャンするツールによって生成する他、手作業で作成する場合に、記載するライセンス情報を絞り込んだSPDX Liteファイルを直接作成する手段を選択することも可能です。

### ライセンス情報を作成するツールに関する情報

The Linux Foundationが、ソフトウェア開発に関連する各種ツールについて、情報をまとめたサイトを作成しています。それらを参考に、ツールを選択できます。

- 日本語: https://www.linuxfoundation.jp/resources/open-source-guides/tools-managing-open-source-programs/
- 英語版: https://www.linuxfoundation.org/resources/open-source-guides/tools-managing-open-source-programs/


### 手作業でライセンス情報ファイルを作成する場合
例としてbusybox-1.30.1のライセンス情報を手作業で作成する手順を以下に記載します。 ここではbusybox-1.30.1のソースコードの「busybox-1.30.1.tar.bz2」が入手済みである事を想定します。

#### L1.1 SPDX Version
-> SPDX-2.2

この文書を作成している段階では、SPDX Liteは、SPDX 2.2 Appendix VIIIで規定されるフォーマットに準じていますので、"SPDX-2.2"と記載します。

#### L1.2 Data License
-> 「CC0-1.0」あるいは「Copyright このファイルを作成した会社」

ライセンス情報を収めたファイルそのもののライセンス情報を記載します。SPDXの仕様に厳密に従うためには、本項目には"CC0-1.0"と記載します。

#### L1.3 SPDX Identifier
-> SPDXRef-DOCUMENT

ライセンス情報をまとめたファイルの識別子です。SPDXの仕様に厳密に従うためには、本項目には"SPDXRef-DOCUMENT"と記載します。（手作業の運用において結合などの予定がなければ任意の文字列が使われることもありますが、ツール互換性のために固定することを推奨します。）

SPDX Liteファイルを結合したりツールに取り込んだりしたりする場合に一意であることを保証するのは受領側の責任です。

#### L1.4 Document Name
-> SPDX_Lite_busybox-1.30.1_"日付"

ファイル名と同一にするのが基本です。

#### L1.5 SPDX Document Namespace
-> http://spdx.org/spdxdocs/busybox-1.30.1-unique-string

URLの形式で、他と重複しない一意な値を記載します。

#### L1.6 Creator
-> 「Tool: ライセンス情報を作成したツール名」あるいは、「Person: 作成者のメールアドレス」

ツールを用いて作成した場合など、ツール名が入りますが、このファイルを受け取った側が、問い合わせできる先を記載することが望ましいとされています。

#### L1.7 Created
-> YYYY-MM-DDTHH:MM:SSZ  (例えば、2020-08-10T01:23:45Z)

SPDXの仕様に厳密に従うためには、本項目には"YYYY-MM-DDTHH:MM:SSZ"（UTC表記のISO 8601形式）と記載します。[^date]

[^date]: 以前ここには「年月日を8桁で記載する方法（YYYY-MM-DD）で構いません。」と書いていましたが、検証ツール等で厳密にチェックされる場合があるため、時刻（かつUTC表記）まで記載することを強く推奨します。日付のみで管理していた場合は、末尾に「T00:00:00Z」を付加することで仕様に準拠できます。

#### L2.1 Package Name
-> busybox

同じOSSやソフトウェアパッケージで、名寄せをする場合に混乱しないことが望ましく、入手したソースコードのファイル名やソースコード内の「README」などから、正式な名称を判断して記載します。

#### L2.2 Package SPDX Identifier
-> SPDXRef-1

ソフトウェア パッケージの識別子で、ライセンス情報ファイルの中で一意になるように決めます。
本項目はソフトウェア パッケージの名称などだけでは区別できないパッケージを区別するために利用します。
SPDX Liteファイルを結合したりツールに取り込んだりしたりする場合に一意であることを保証するのは受領側の責任です。

#### L2.3 Package Version
-> 1.30.1

入手したソースコードのファイル名や、ソースコード入手先に記載されている情報から判断して記載します。

#### L2.4 Package File Name
-> 「busybox-1.30.1.tar.bz2」や「busybox-1.30.1_modified_by_修正実施社_提供日付.tar.bz2」

入手したソースコードをダウンロードした時点でのファイル名や、ソフトウェアパッケージを提供する時のファイル名から判断して記載します。

※ソースコードを改変して提供する場合の記載方法については「補足」を参照してください。


#### L2.5 Package Download Location
-> 「https://busybox.net/downloads/busybox-1.30.1.tar.bz2」 あるいは 「https://github.com/提供者/提供パッケージ」 や、「NOASSERTION」

入手したソースコードのダウンロード先、または自社で提供するパッケージの配布先URLを記載します。ダウンロードURLが存在しない場合（物理媒体で納品する場合など）は NOASSERTION と記載します。

※ソースコードを改変して提供する場合の記載については「補足」を参照してください。


#### L2.6 Files Analyzed
-> false

手作業で作成した場合にはfalseを記載します。
SPDX Liteフォーマットによるライセンス情報ファイルは、概ね手作業で作成されることが想定されていますので、多くの場合、このタグはfalseとなります。

#### L2.7 Package Home Page
-> https://busybox.net/about.html

開発プロジェクトが開設しているWebサイト（プロジェクト紹介ページや製品情報ページ）のURLを記載します。個別の受託開発などで情報サイトを設けていない場合などは NOASSERTION と記載します。
この事例では、インターネットでbusyboxのホームページを検索して記載しています。

※ソースコードを改変して提供する場合の記載方法については「補足」を参照してください。


#### L2.8 Concluded License
-> GPL-2.0-only

ソースコード内の「LICENSE」やホームページ等から判断し、最終的にソフトウェア パッケージに適用されると結論したライセンスを記載します。デュアルライセンスのように複数のライセンスが宣言されている場合は、選択したライセンスを記載します。

※入手したソースコードと修正パッチを分離して提供する場合など、改変に伴う詳細なライセンスの扱いについては末尾の「補足」を参照してください。

入手したソースコード内の「COPYING」,「LICENSE」,「README」などのファイルや各ソースファイルのヘッダー部分を確認してください。 ソースコード内にライセンスが記載されたファイルが無い場合は、特定したPackage Home Pageにライセンスの情報があるか確認してください。

Concluded LicenseがDeclared Licenseと異なる場合、Comments on Licenseに説明を記載すべきです。 NOASSERTIONと記載する場合には、Comments on Licenseに説明を記載した方が良いです。

OSSではなく、プロプライエタリな提供物に関するライセンス情報ファイルでは、このタグは、「Proprietary」との記述になります。

なお、記載するライセンス名は[SPDX License ListのIdentifier](https://spdx.org/licenses/)に従って記載する事を推奨します。

#### L2.9 Declared License
-> GPL-2.0-only

ソフトウェア パッケージの作成者が宣言したライセンスを、入手したソースコード内の「COPYING」,「LICENSE」,「README」などのファイルや各ソースファイルのヘッダー部分を確認して記載します。
ソースコード内にライセンスが記載されたファイルが無い場合は、特定したPackage Home Pageにライセンスの情報があるか確認してください。

ソフトウェア パッケージが、複数のライセンスを持つ部品から構成されている場合、それらのライセンスをSPDX規約に則り「AND」演算子等を用いて併記・列記します。
【記載例】
LGPL-2.1-only AND MIT

なお、記載するライセンス名は[SPDX License ListのIdentifier](https://spdx.org/licenses/)に従って記載する事を推奨します。

#### L2.10 Comments on License
-> NOASSERTION（または「Declared LicenseはGPL-2.0 / BSDのデュアルライセンスだが、自組織としてはGPL-2.0を選択した」等の補足文章）

Concluded Licenseの決定根拠や、ライセンス情報が複雑で補足が必要な場合に具体的な説明を記載します。特段の補足情報がない場合は NOASSERTION を記載します。

#### L2.11 Copyright Text
-> NOASSERTION

今回は、ソースコードも併せて提供していますので、改めてパッケージ内のすべての著作権表示を抽出するのではなく、NOASSERTIONと記載しています。これでも差し支えありません。

OSSではなく、プロプライエタリな提供物に関するライセンス情報ファイルでは、本項目にその提供物の著作権表示を記載します。（例えば、自社で作成したものであれば、「Copyright 2026 Our Company Co.」などの自社の著作権表示。）

#### L2.12  Package Comment
本項目は、SPDXの仕様上、自由記載が可能な項目です。SPDX Liteで推奨されている、サプライチェーンにおけるライセンス管理に有効な、下記のようなソフトウェア パッケージに関する追加情報を記載します。

**(1) ModificationRecord**

-> false、もしくはtrue

入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立てる場合で、提供物を「入手したソースコード」と、「修正パッチ」を別々のファイルとして提供し、ライセンス情報ファイルも、提供するソースファイル・パッチのそれぞれに別個に作成する場合、提供するソースファイルのライセンス情報ファイルには、ModificationRecordとしてfalseを記載します。

一方、入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立て、提供物を「修正後のソースコードを一体で」提供する場合には、ModificationRecordとしてtrueを記載します。

**(2) CompileOptions**

-> 「CONFIG_ABC=no」など

コンパイル オプションによって、適用されるライセンスや対象範囲が変わる場合、そのコンパイル オプションを本項目に記載します。
busyboxでは、ここは.configファイルで制御しますので、必要に応じて.configファイルの内容を記載します。今回は.configファイルも含めソースコード一式を提供している前提ですので、「.configファイルを参照のこと」としても良いでしょう。

**(3) LinkMethodology**

-> 記載しない、もしくは、Static あるいは Dynamic

特定のライセンスではソフトウェアのリンク方法によって、 相手方に与える影響が異なります。そのため、ソフトウェアのリンク方法を明示するために本項目を利用します。 ソフトウェア パッケージに含まれるソフトウェアが動的リンク又は静的リンクのどちらを用いているかを記載します。

busyboxのように、アプリケーション一式をソフトウェア パッケージとして提供する場合には、リンク方法によって、入手元のライセンス条件が変わることはありませんので、記載しないことになります。

**(4) Any other sub-tags**

ソフトウェア パッケージに関する、追加情報であれば、任意のサブ項目を追加可能です。今回はこれ以上追加する情報はありませんので、記載しません。

#### L3.1  License Identifier
-> NOASSERTION あるいは SPDXRef-LICENSE-00001

[SPDX License List](https://spdx.org/licenses/)に掲載されているライセンス（busyboxでは「GPL-2.0-only」）のOSSの場合、こちらの項目は使いませんので「NOASSERTION」とします。[^toolerror]

[^toolerror]: ここでは「使わない（対象外）」という意味で NOASSERTION と記載していますが、ツールで処理しようとすると、この記述が原因でエラーになってしまうことがあります。そのため、標準的なライセンス（GPLなど）のみの場合には、ツールを通す前にあらかじめこれらの項目自体を（行ごと）削除しておくか、該当部分を空欄にしておくなどの実務的な対応が必要になるかもしれません。

#### L3.2  Extracted Text
-> NOASSERTION

[SPDX License List](https://spdx.org/licenses/)に掲載されていないライセンスの場合、ライセンス条文を記載します。
本項目に記載を行う場合には、ライセンス条文の全文を記載します。

[SPDX License List](https://spdx.org/licenses/)に掲載されているライセンス（busyboxでは「GPL-2.0-only」）のOSSの場合、こちらの項目は使いませんので「NOASSERTION」とします。

#### L3.3  License Name
-> NOASSERTION

[SPDX License List](https://spdx.org/licenses/)に掲載されていないライセンスの場合、ライセンス名を記載します。
本項目に記載を行う場合には、ライセンス名として記載されているライセンス条文のタイトルなどを転記します。

[SPDX License List](https://spdx.org/licenses/)に掲載されているライセンス（busyboxでは「GPL-2.0-only」）のOSSの場合、こちらの項目は使いませんので「NOASSERTION」とします。

#### L3.4  License Comment
-> NOASSERTION

[SPDX License List](https://spdx.org/licenses/)に掲載されていないライセンスの場合、ライセンスに関連する情報を記載します。
本項目は使用しているソフトウェアのライセンスを補足するために利用します。

[SPDX License List](https://spdx.org/licenses/)に掲載されているライセンス（busyboxでは「GPL-2.0-only」）のOSSの場合、こちらの項目は使いませんので「NOASSERTION」とします。


## 4. ライセンス情報のテンプレートと記載例

### SPDX Lite記入テンプレート
- [Microsoft Excel用テンプレート(.xltx)](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/template/SPDXLite-Template.xltx)
   Microsoft Excelなどで手作業で作成する場合に利用できます。
- [LibreOffice用テンプレート(.ots)](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/template/SPDXLite-Template.ots)
   LibreOffice Calcなどで手作業で作成する場合に利用できます。
- [tag:value形式用テンプレート(.txt)](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/template/tag-value.txt)
   SPDXのtag:value形式で作成するためのテキストファイルです。テキストエディタなどで編集できます。

**【注意】対応するSPDXバージョンについて**  
ここで提供しているテンプレートは、**SPDX 2.2 / 2.3** で定義されているSPDX Lite（SPDX 2.2 Appendix VIII / SPDX 2.3 Annex G）に基づいています。データモデルが異なる **SPDX 3.0（およびSPDX 3のLiteプロファイル）には対応していません**のでご注意ください。

スプレッドシート形式のテンプレートに記載されている「SPDX Section no.」は、本ガイドラインで「corresponding SPDX v2.2 section no.」と記載されているSPDX v2.2仕様書上のsection番号に対応しています。

スプレッドシート形式のテンプレートには、入力先として以下の二つのシートが用意されています。
- SPDX Liteファイル毎の情報を記載するシート（"Document Creation Information"シート、2章の L1.1〜L1.7 に相当）
- ライセンス情報を記載するシート（"Package Information"シート、2章の L2.1〜L3.4 に相当）

両方のシートへの記載が必要です。

なお、SPDX Liteファイル全体に関する情報と個々のソフトウェアパッケージに関する情報を区別するため、テンプレートでは別個のシートとして独立させています。[^template-sheet]
[^template-sheet]: 以前は「SPDX Liteファイル毎の情報」は「ライセンス情報」と比べて更新頻度が低いとの考えから、「概ね、記載変更の必要がないため、別個のシートとして独立したテンプレートにしています。」と書いていました。ですが、例えば、パッケージ情報を追加するたびにCreatedも更新することになるので、更新頻度の差ではありません。ただし、L1とL2、L3で分けるのは概念として妥当と考えられますので、今でも当初の構造を維持しています。

### OSS単独の構成
単一のOSSパッケージ（SPDX tools）を対象とした記載例です。
- [SPDX tools の記載例（tag:value形式）](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/sample/SPDX-tools-spdxlite.txt)

### 受託開発の納品物でOSSを利用している構成
受託開発の納品物において、複数のOSSを組み合わせて利用している場合の記載例です。1つのファイル内に複数のパッケージ情報（Package Information）を並べて記載する形式のサンプルとなっています。
- [受託開発の納品物向け記載例（スプレッドシート）](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/sample/SPDX-Lite-sample.xlsx)

### その他の記載例
複数のOSSが含まれるパッケージなどの記載例を、以下に収納しています(\* )。
- [その他の記載例一覧（GitHubディレクトリ）](https://github.com/OpenChain-Project/OpenChain-JWG/tree/master/subgroups/sbom-sg/outcomes/SPDX-Lite/sample)
- [SPDX tools（Apache Log4jをライブラリとして利用している設定、tag:value形式）](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/sample/SPDXtools-log4j-SPDXLite.txt)

(\* )これらの事例を収めたファイルやシートは、一部、議論途上もしくは古い仕様案で記載されたものがあります。準拠すべきフォーマットについては、最新版のテンプレートをご利用ください。

### 組込み製品でOSSを活用している構成
Linux kernelソースコードの入手先が変わる一例
（サプライチェーンを下っていくに従って、「入手先」を記載変更する事例）[^nolink]
[^nolink]: 対応する例が見当たらないですが、歴史的経緯を尊重してこのままにしておきます。

### サプライチェーンで受け渡す際の構成
4社の受託開発の納品物で複数のOSSを利用している場合の記載例です。
4社からそれぞれ納品されるOSS情報を1ファイルに纏め、サプライチェーン下流にOSS情報を受け渡す場合の例になります。

![SupplyChain](./SupplyChain-en.png)

- [4社のSPDX Liteファイル](https://github.com/OpenChain-Project/OpenChain-JWG/tree/master/subgroups/sbom-sg/outcomes/SPDX-Lite/sample/sample_in_supply_chain)
- [4社の納品物のOSS情報を1ファイルに纏めたファイル](https://github.com/OpenChain-Project/OpenChain-JWG/blob/master/subgroups/sbom-sg/outcomes/SPDX-Lite/sample/sample_in_supply_chain/spdx_lite_sample_all.xlsx)

## 補足: ソースコードに修正を加えて提供する場合
入手したソースコードに修正（パッチ）を加えて配布・納品する場合、提供形態（「元コードとパッチを別々に提供」か「一体で提供」か）によって各タグの記載方法が異なります。

### L2.4 Package File Name
入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立てる場合で、提供物を「入手したソースコード」と、「修正パッチ」を別々のファイルとして提供する場合、ライセンス情報ファイルも、提供するソースファイル・パッチのそれぞれに別個に作成することが望ましく、「入手したソースコード」のファイル名は、ダウンロードなどで入手した時点の、正確なファイル名を記載します。

### L2.5 Package Download Location
入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立てる場合で、提供物を「入手したソースコード」と、「修正パッチ」を別々のファイルとして提供する場合、ライセンス情報ファイルも、提供するソースファイル・パッチのそれぞれに別個に作成することが望ましく、「入手したソースコード」のダウンロード先を、「入手したソースコード」のライセンス情報に記載します。
「修正パッチ」のダウンロード先についても、可能ならば、「修正パッチ」のライセンス情報ファイルに記載しますが、物理媒体で納品する場合などには「NOASSERTION」と記載します。

一方、入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立て、提供物を「修正後のソースコードを一体で」提供する場合には、提供物のダウンロード先を記載します。物理媒体で納品する場合などには「NOASSERTION」と記載します。


### L2.7 Package Home Page
入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立てる場合で、提供物を「入手したソースコード」と、「修正パッチ」を別々のファイルとして提供する場合、ライセンス情報ファイルも、提供するソースファイル・パッチのそれぞれに別個に作成することが望ましく、「入手したソースコード」の開発プロジェクトが開設しているプロジェクト紹介サイトなどを、「入手したソースコード」のライセンス情報に記載します。

一方、入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立て、提供物を「修正後のソースコードを一体で」提供する場合や、「修正パッチ」のライセンス情報ファイルを別個に作成する場合、「修正後のソフトウェア パッケージ」や「修正パッチ」の情報サイト（製品情報のページなど）についても、可能ならばライセンス情報ファイルに記載しますが、個別の受託開発などで情報サイトなどを設けていない場合などには「NOASSERTION」と記載します。

### L2.8 Concluded License
入手したソースコードに修正を加えて、ソフトウェア パッケージに仕立てる場合で、提供物を「入手したソースコード」と、「修正パッチ」を別々のファイルとして提供する場合でも、「修正パッチ」の側には、修正パッチを作成した組織・企業が定義したライセンス条件が記載されますが、多くの場合、「入手したソースコード」のライセンス条件に沿ったライセンスを与えられます。
