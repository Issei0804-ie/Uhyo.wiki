# HTTP(/auth)
## Request

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  fixed_value  |  string  |

## Response

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  message  |  string  |
|  session_id  |  string  |

# websocket(/match, /game)

## Request

**Header**
|  Header  |  Value  |
| ---- | ---- |
|  Authorization  |  string(session_id) |

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  request_type  |  string(get_board_data...etc)  |
|  pieces  |  list(int)  |

etcの一覧
- get_board_data
- submit_board_data
- request_finish_game



## Response

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  message  |  string  |
|  status_code  |  int  |
|  pieces  |  list(int)  |








