CSEとCSE Extensionの両方で利用されているクラスで、CSEのデータの管理、主に読み書きをやってくれます。

先にいくつかの構造体と列挙型を挙げます。

## Structure / Enum

### CSEType

列挙型で、`defaultCSE, privateCSE, quickCSE`があります。

### CSEData

Encodableな構造体で、ひとつのカスタム検索エンジンの設定を表現できます。

### DeviceCSEs

Identifiable, Hashableな構造体で、iCloudにアップロードするデバイスのカスタム検索エンジンの設定を扱うために利用されます。

iCloud関連機能はCloudKitManagerクラスが担当しているのでここでは割愛します。

---

ここからは利用可能な関数の説明を行います。

## getCSEData

デバイスに保存されている指定されたカスタム検索エンジンのデータを、CSEData型で返します。

第一引数はCSETypeで検索エンジンの種類を指定します。デフォルトは`defaultCSE`です。

`id`引数はString?型で、第一引数が`quickCSE`の時にのみ使用されます。デフォルトは`nil`です。Quick Search Engineのキーワードを指定します。

## getAllQuickCSEData

デバイスに保存されている全てのQuick Search Engineのデータを、[String: CSEData]型で返します。

引数はありません。

## parseCSEData

受け取った辞書型のカスタム検索エンジンのデータをCSEData型の状態にして返します。

第一引数は[String: Any]型で、カスタム検索エンジンのデータを入れてください。Stringの部分を見て、欠損しているデータはデフォルト値が設定され、不要なデータは無視されます。

`id`引数はString?型で、Quick Search Engineのキーワードを指定します。デフォルト値は`nil`です。

## CSEDataToDictionary

受け取ったCSEData型のデータを[String: Any]型にして返します。主にUserDefaultsに保存したりする時に使用します。

第一引数はCSEData型で、変換して欲しいカスタム検索エンジンのデータを入れます。

第一引数が[String: CSEData]型の場合、複数のQuick Search Engineのデータとして扱われ、そのリストを[String: Any]型で返します。

