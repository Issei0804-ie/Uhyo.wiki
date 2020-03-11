クラウドのRDB

キュー情報ストレージ(redis[0])

|Key  |Value |
|---|---|
|uniqueID|"OK"|

ルーム情報(redis[1])

|key|value|value|value|
|---|---|---|---|
|RoomNumber|HostUserToken|ClientUserToken|
|int(autoInc)|string|string|

認証トークンストレージ(redis[2])

|Key  |Value  |補足  |
|---|---|---|
|uniqueID|RoomNumber| uniqueIDはバックエンドで作成 | 

コマ情報ストレージ(redis[3])

|Key  |Value  |Value  |補足  |
|---|---|---|---|
|uniqueID| コマのx座標 | コマのy座標| list型|
