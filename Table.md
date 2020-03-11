
ルーム情報(redis[0])

|key|value|value|
|---|---|---|
|RoomNumber|HostUserToken|ClientUserToken|
|int(autoInc)|string|string|

認証トークンストレージ(redis[1])

|Key  |Value  |補足  |
|---|---|---|
|uniqueID|RoomNumber| uniqueIDはバックエンドで作成 | 

コマ情報ストレージ(redis[2])

|Key  |Value  |Value  |補足  |
|---|---|---|---|
|uniqueID| コマのx座標 | コマのy座標| list型|
