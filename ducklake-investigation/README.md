# DuckLakeの調査

## 概要

DuckLakeは、Icebergなどのカタログに対して思いのほか書き込み・変更機能の要望が多いことから生まれた。

それらのカタログでは書き込みに際してACID特性(特にAtomicity)を維持するのが大変である。
複数オブジェクトを整合性を維持して追加する必要があるから。

またカタログの入り口として小規模ではあるがデータベース(RDBMS)が必要。
RDBMSがあるならばメタデータやマニフェストも全てテーブルで表現したほうが、
ACID特性を満たすのは容易だし、JSONやAVROの表現が不要になりシンプルになる。
データは従来通りS3などのストレージ。

という目論見で作られたのがDuckLake。
中身はスキーマ定義と、各ユースケースにおけるSQLによる操作例、つまりアクセスパターン。

DuckDBではducklake拡張を導入すればDuckLake機能が使える。
バックエンドとしては SQLite, DuckDB, PostgreSQL が選択可能。

MotherDuckはDuckLakeをベースにしたマネージドサービス。

MoraineはDuckLakeベースなんだけど、
バックエンドにRDBMSではなくSlateDBというKVSを使うもの。
