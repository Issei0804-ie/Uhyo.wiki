# HTTP_open
## Request

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  fixed_value  |  string  |

## Response

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  session_id  |  string  |

# websocket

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


## Response

**Body**
|  Key  |  Value  |
| ---- | ---- |
|  message  |  string  |
|  status_code  |  int  |
|  pieces  |  list(int)  |








