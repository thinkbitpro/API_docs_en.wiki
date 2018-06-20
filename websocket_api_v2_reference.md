# WebSocket API v2 Reference

## WebSocket introduction

About WebSocket, [Wikipedia](https://en.wikipedia.org/wiki/WebSocket):
> **WebSocket** is a computer communications protocol, providing full-duplex communication channels over a single TCP connection. The WebSocket protocol was standardized by the IETF as RFC 6455 in 2011, and the WebSocket API in Web IDL is being standardized by the W3C.<br/>
  The WebSocket protocol enables interaction between a web client (such as a browser) and a web server with lower overheads, facilitating real-time data transfer from and to the server. This is made possible by providing a standardized way for the server to send content to the client without being first requested by the client, and allowing messages to be passed back and forth while keeping the connection open.

## Connect
On Beta environment, for example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/ticker/EOS_BTC");
```

Client side request:
``` text
GET wss://ws.thinkbit-beta.com/v2/ticker/EOS_BTC HTTP/1.1
Host: ws.thinkbit-beta.com
Connection: Upgrade
Pragma: no-cache
Cache-Control: no-cache
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: zVu/qw6mod9ivrbSex2GBw==
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

Server side response:
``` text
HTTP/1.1 101 Switching Protocols
Date: Thu, 14 Jun 2018 11:49:21 GMT
Connection: upgrade
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Cache-Control: no-cache, no-store, must-revalidate
Upgrade: WebSocket
Sec-WebSocket-Accept: ip3WBDpEnyzPMRPngEgDZgM+6lU=
```

If you connect a non-existing channel, the server responds with an HTTP 404 status code, for example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/unknown");
```

Client side request:
``` text
GET wss://ws.thinkbit-beta.com/v2/unknown HTTP/1.1
Host: ws.thinkbit-beta.com
Connection: Upgrade
Pragma: no-cache
Cache-Control: no-cache
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: BP2dOFyaJFIIb2+E77/7fA==
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

Server side response:
``` text
HTTP/1.1 404 Not Found
Date: Thu, 14 Jun 2018 11:51:47 GMT
Content-Type: text/html
Transfer-Encoding: chunked
Connection: keep-alive
Server: nginx
Content-Encoding: gzip
```

If the connected channel exists but the parameters are incorrect, the server will actively disconnect after responding. For example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/ticker/EOS");
```

Client side example:
``` text
GET wss://ws.thinkbit-beta.com/v2/ticker/EOS HTTP/1.1
Host: ws.thinkbit-beta.com
Connection: Upgrade
Pragma: no-cache
Cache-Control: no-cache
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: /ulaHe5O/DCNxbF30evMWQ==
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

Server side response:
``` text
HTTP/1.1 101 Switching Protocols
Date: Thu, 14 Jun 2018 11:54:49 GMT
Connection: upgrade
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Cache-Control: no-cache, no-store, must-revalidate
Upgrade: WebSocket
Sec-WebSocket-Accept: 4RdyPxpw7+pNAG6bpU5l/gwSIEY=
```

## Push stream data format
+ All API response data should be in JSON format
+ response data includes code & data field
+ code field is currently unused

## Public channel

### Market history channel
URI：**/v2/market/history/{period}**  
Parameter:

| Parameter | Type   | Description       | Required |
| --------- | :----- | :--------- | :------: |
| pair      | string | name of trade pair |    yes    |

Period:

|  Parameter  | Definition  |  Parameter  | Definition  |  Parameter  | Definition  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  1 minute  |  1h   |  1 hour  |  1d   |    1 day    |
|  5m   |  5 minutes |  2h   |  2 hours |  1w   |    1 week   |
|  15m  | 15 minutes |  4h   |  4 hours |  1M   |    1 month  |
|  30m  | 30 minutes |  6h   |  6 hours |
|       |            |  12h  | 12 hours |

Connect example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/market/history/1m");
```

Push example:
``` javascript
{
    "code":0,
    "data":[
        {
            "time":1528986000000,   // time, in millisecond
            "values":[
                "0.00195183",       // open price of period
                "0.00195183",       // close price of period
                "0.00195183",       // lowest price of period
                "0.00195183",       // highest price of period
                "0",                // trading volume
                "0",                // turnover
                "0.00195183",       // close price of last period
                "0",                // number of trades
                "8.33"              // trading volume of close price
            ],
            "pair":"EOS_BTC"        // name of trade pair
        },
        {
            "time":1528986000000,
            "values":[
                "0.08019",
                "0.08019",
                "0.08019",
                "0.08019",
                "0",
                "0",
                "0.08019",
                "0",
                "111.3"
            ],
            "pair":"TB_USDT"
        }
    ]
}
```

### Market ticker channel
URI：**/v2/market/ticker**  
Parameter: none  
Connect example：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/market/ticker");
```

Push example:
``` javascript
{
    "code":0,
    "data":[
        {
            "time":1528986763185,           // time, in millisecond
            "volume_current":"8.33",        // trading volume of current price
            "volume_24h":"0",               // trading volume in 24 hours
            "increment_24h":"0",            // price change value in 24 hours
            "highest_24h":"0.00195183",     // highest price in 24 hours
            "lowest_24h":"0.00195183",      // lowest price in 24 hours
            "lowest_ask":"0.00238328",      // lowest ask
            "lowest_ask_amount":"0.1",      // lowest ask amount
            "highest_bid":"0.00195608",     // highest bid
            "highest_bid_amount":"17.86",   // highest bid amount
            "current":"0.00195183",         // current price
            "pair":"EOS_BTC"                // name of trade pair
        },
        {
            "time":1528986763995,
            "volume_current":"111.3",
            "volume_24h":"0",
            "increment_24h":"0",
            "highest_24h":"0.08019",
            "lowest_24h":"0.08019",
            "lowest_ask":"0",
            "lowest_ask_amount":"0",
            "highest_bid":"0",
            "highest_bid_amount":"0",
            "current":"0.08019",
            "pair":"TB_USDT"
        }
    ]
}
```

### Ticker channel
URI：**/v2/ticker/{pair}**   
Parameter:

| Parameter | Type   | Description        | Required |
| :-------- | :----- | :----------------- | :------: |
| pair      | string | name of trade pair |    yes   |

Connect example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/ticker/EOS_BTC");
```

Push example:
``` javascript
{
    "code":0,
    "data":{
        "time":1528984385184,           // time, in millisecond
        "volume_current":"8.33",        // trading volume of current price
        "volume_24h":"0",               // trading volume in 24 hours
        "increment_24h":"0",            // price change value in 24 hours
        "highest_24h":"0.00195183",     // highest price in 24 hours
        "lowest_24h":"0.00195183",      // lowest price in 24 hours
        "current":"0.00195183",         // current price
        "highest_bid":"0.00195564",     // highest bid
        "highest_bid_amount":"12.39",   // highest bid amount
        "lowest_ask":"0.00238328",      // lowest ask
        "lowest_ask_amount":"0.1",      // lowest ask amount
        "pair":"EOS_BTC"                // name of trade pair
    }
}
```

### History channel
URI：**/v2/history/{pair}/{period}**  
Parameter:

| Parameter | Type     | Description          | Required |
| :-------- | :------- | :------------------- | :------: |
| pair      | string   | name of trade pair   |    yes   |
| period    | string   | market period        |    yes   |

Period:

|  Parameter  | Definition  |  Parameter  | Definition  |  Parameter  | Definition  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  1 minute  |  1h   |  1 hour  |  1d   |    1 day    |
|  5m   |  5 minutes |  2h   |  2 hours |  1w   |    1 week   |
|  15m  | 15 minutes |  4h   |  4 hours |  1M   |    1 month  |
|  30m  | 30 minutes |  6h   |  6 hours |
|       |            |  12h  | 12 hours |

Connect example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/history/EOS_BTC/1m");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [
        {
            "time":1528988700000,   // time, in millisecond
            "values":[
                "0.00195183",       // open price of period
                "0.00195183",       // close price of period
                "0.00195183",       // lowest price of period
                "0.00195183",       // highest price of period
                "0",                // trading volume
                "0",                // turnover
                "0.00195183",       // close price of last period
                "0",                // number of trades
                "8.33"              // trading volume of close price
            ],
            "pair":"EOS_BTC"        // name of trade pair
        }
    ]
}
```

### Deal channel
URI：**/v2/deal/{pair}**  
Parameter:

| Parameter | Type     | Description          | Required |
| :-------- | :------- | :------------------- | :------: |
| pair      | string   | name of trade pair   |    yes   |

Connect example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/deal/EOS_BTC");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [        
        {
            "time":1528702831487,   // 时间，单位毫秒
            "values":[
                "0.00195183",       // 成交价
                "8.33"              // 成交量
            ],
            "side":"sell"           // 成交方向
        },
        {"time":1528696965362,"values":["0.00194654","2.41"],"side":"sell"}
    ]
}
```

### Handicap channel

URI：**/v2/handicap/{pair}/{offset}/{accuracy}/{size}**  
Parameter:

| Param         | Type   | Description          | Required |
| ------------- |:------ | :------------------- | :-------:|
| pair          | string | name of trade pair   | yes      |
| size          | int    | length of data set   | yes      |
| offset        | int    | float offset         | yes      |
| accuracy      | int    | statistical accuracy | yes      |

#### statistical accuracy  
Used for handicap data query and push, use half_even mode  

| Parameter |    Definition    |
| :-------: | :--------------: |
|  1        |  precision is 1  |
|  2        | precision is 2.5 |
|  5        |  precision is 5  |


#### Floating point offset

Used for handicap data, use half_even mode, range: **0～10**

The max offset is 10. If trade pair precision < 10 then the max offset is the trade pair precision.

Response date format:

| Parameter    | Type  | Description |
| :----------- | :-----|:----------- |
| asks | array | sell side order set |
| bids | array | buy side order set  |

Connect example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/handicap/EOS_BTC/0/1/5");
```

Push example:
``` javascript
{
    "code":0,
    "data":{
        "asks":[
            {
                "values":[
                    "0.00241296",   // ask price
                    "0.1"           // ask amount
                ]
            },
            {"values":["0.00241235","0.2"]},
            {"values":["0.00241082","0.1"]},
            {"values":["0.00241067","0.11"]},
            {"values":["0.00241052","0.1"]}
        ],
        "bids":[
            {
                "values":[
                    "0.00073762",   // bid price
                    "0.1"           // bid amount
                ]
            },
            {"values":["0.00073767","0.1"]},
            {"values":["0.00073818","0.1"]},
            {"values":["0.00073889","0.1"]},
            {"values":["0.00073912","0.1"]}
        ]
    }
}
```
