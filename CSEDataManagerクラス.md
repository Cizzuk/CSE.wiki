CSEとCSE Extensionの両方で利用されているクラスで、CSEのデータの管理、主に読み書きをやってくれます。

先にいくつかの構造体と列挙型を挙げます。

## Structure / Enum

### CSEType

列挙型で、`defaultCSE, privateCSE, quickCSE`があります。

### CSEData

Encodable, Equatableな構造体で、ひとつのカスタム検索エンジンの設定を管理できます。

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

## checkQuickCSEExists

特定のキーワードのクイック検索エンジンがすでに存在するかをBool型で返す関数です。

第一引数はString型で、調べたいクイック検索エンジンのキーワードを入れます。

## parseCSEData

受け取った辞書型のカスタム検索エンジンのデータをCSEData型の状態にして返します。

第一引数は[String: Any]型で、カスタム検索エンジンのデータを入れます。Stringの部分を見て、欠損しているデータはデフォルト値が設定され、不要なデータは無視されます。

第一引数が[String: [String: Any]]型の場合、複数のクイック検索エンジンとして処理されます。

`id`引数はString?型で、Quick Search Engineのキーワードを指定します。デフォルト値は`nil`です。

## CSEDataToDictionary

受け取ったCSEData型のデータを[String: Any]型にして返します。主にUserDefaultsに保存したりする時に使用します。

第一引数はCSEData型で、変換して欲しいカスタム検索エンジンのデータを入れます。

第一引数が[String: CSEData]型の場合、複数のQuick Search Engineのデータとして扱われ、そのリストを[String: [String: Any]]型で返します。

## parseDeviceCSEs

DeviceCSEs型のデータをDefault Search Engine, Private Search Engine, Quick Search Enginesのデータに分解します。

`defaultCSE: CSEData, privateCSE: CSEData, quickCSE: [String: CSEData]`で返されます。

第一引数はDeviceCSEs型で、分解して欲しいデバイスのデータを入れます。

## saveCSEData

カスタム検索エンジンの設定をデバイスに保存し、可能な場合はiCloudにアップロードします。アップロードはCloudKitManagerクラスで行われます。

第一引数はCSEData型で、保存したいカスタム検索エンジンのデータを入れます。

`uploadCloud`引数はBool型で、falseにするとiCloudのアップロードをせずに保存します。デフォルト値は`true`です。

### 第二引数がCSEType型の場合

指定された検索エンジンのデータとして保存します。デフォルト値は`defaultCSE`です。

`defaultCSE`または`privateCSE`でないと保存されません。

### 第二引数がString型?の場合

Quick Search Engineのデータとして保存されます。

第二引数に元のキーワードを入れます。`nil`でない場合は元のキーワードのデータを削除します。

第一引数のkeywordに変更先のキーワードを入れます、このキーワードのデータとして保存します。

replace引数にtrueを入れると、すでにキーワードが使用されている場合に上書きします。デフォルト値はfalseです。

この場合はエラーがthrowsされることもあります。エラーは同クラスのsaveCSEDataError列挙型で返されます。各エラーは以下の通りです。

#### keyBlank

変更先のキーワードが空白(`""`)です。Quick Search Engineのキーワードは空白にできません。

#### urlBlank

URLが空白(`""`)です。Quick Search EngineのURLは空白にできません。

#### keyUsed

変更先のキーワードがすでに使用されています。replaceがtrueの場合は発生しません。

## replaceQuickCSEData

デバイスの全てのQuick Search Engineを上書きします。

これは主にiCloudからの復元時、あるいは初期化時に使用されます。

第一引数は[String: CSEData]型あるいは[String: [String: Any]]で、Quick Search Engineのリストを入れます。

## deleteQuickCSE

デバイスからひとつのQuick Search Engineを削除します。

第一引数はString型で、キーワードを指定します。

## cleanPostData

CSEData型のpostから、不要なデータを削除して`[[String: String]]`型で返します。

`"key"`または`"value"`が欠損していたり、空白(`""`)だったりするデータを削除します。

第一引数は`[[String: String]]`型でフィルタして欲しいPOST Dataを入れます。

## postDataToString

`[[String: String]]`型の状態のPOSTデータをFirefoxなどで利用されている形のテキストデータに変換します。

第一引数は`[[String: String]]`型で、変換したいPOSTデータを入れます。

joinおよびseparator引数は任意で、共にString型で、それぞれデフォルトは`=`と`&`です。keyとvalueの接続部分と、POSTデータ同士の接続部分の記号になります。

## postDataToDictionary

Firefoxなどで利用されているテキストデータになっているPOSTデータを、CSEで利用可能な`[[String: String]]`型に変換します。

第一引数はString型で、変換したいPOSTデータを入れます。

joinおよびseparator引数は任意で、共にString型で、それぞれデフォルトは`=`と`&`です。keyとvalueの接続部分と、POSTデータ同士の接続部分の記号になります。

## removeSafariCheckParameters

第一引数はString型で、渡されたURLから、Safari特有のチェック用パラメータをURLから削除して返します。

## exportDeviceCSEsAsJSON

デバイス上の全てのカスタム検索エンジンの設定をString?形式で返します。`nil`の場合はパースに失敗しています。

JSONの中には`"type": "net.cizzuk.cse.deviceCSEs"`と`version`キーに書き出し時のCSEのバージョンが記録されます。

## importDeviceCSEsFromJSON

JSONからカスタム検索エンジンの設定を復元して上書きします。

第一引数はString型で、UTF-8のJSONデータを入れます。

失敗した場合、jsonErrorを投げます。

## importDeviceCSEs

DeviceCSEs型のデータからデバイス上の検索エンジンの設定を上書きします。バックアップの復元で利用しています。

from引数はDeviceCSEs型で、保存したいデータを入れます。

## jsonDictToString

第一引数はAny型で、これに入れられたデータをJSONへ変換し、String?型で返します。失敗した場合nilが返されます。

CSEDataやDeviceCSEsの変換に用いられています。
