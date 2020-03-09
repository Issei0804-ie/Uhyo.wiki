クラウドのRDB

|カラム名 or テーブル名  |型  |補足  |
|---|---|---|
|RoomInfos  |  |  |
|RoomNumber|int(8)  |  |
|HostUserToken  |varchar(255)  |  |
|ClientUserToken  |varchar(255)  |  |

クラウドのKVS(Number[0])

|Key  |Value  |補足  |
|---|---|---|
|token  |OtherToken  | uniqueIDはバックエンドで作成 | 

クラウドのKVS(Number[1])

|Key  |Value  |Value  |補足  |
|---|---|---|---|
|uniqueID| コマのx座標 | コマのy座標| list型|