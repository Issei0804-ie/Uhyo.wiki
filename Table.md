クラウドのRDB

|カラム名 or テーブル名  |型  |補足  |
|---|---|---|
|RoomInfos  |  |  |
|RoomNumber|int(8)  |  |
|HostUser  |varchar(255)  |  |
|ClientUser  |varchar(255)  |  |

クラウドのKVS(Number[0])

|Key  |Value  |補足  |
|---|---|---|
|uniqueID  |UserName  | uniqueIDはバックエンドで作成 | 

クラウドのKVS(Number[1])
Bearerヘッダを用いて認証を行うために使用する。
別のAPIがよしなにやってくれるため気にする必要なし！

ローカルのDBMS
|カラム名 or テーブル名  |型  |補足  |
|---|---|---|
|User  |  |  |
|UserName  |varchar(255)  |  |
|Win  |int(8) unsigned  |  |
|Lose  |int(8) unsigned  |  |
|Match  |int(8) unsigned  | |