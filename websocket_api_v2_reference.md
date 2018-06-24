# WebSocket API v2 Reference

## WebSocket introduction

About WebSocket, [Wikipedia](https://en.wikipedia.org/wiki/WebSocket):
> **WebSocket** is a computer communications protocol, providing full-duplex communication channels over a single TCP connection. The WebSocket protocol was standardized by the IETF as RFC 6455 in 2011, and the WebSocket API in Web IDL is being standardized by the W3C.<br/>
  The WebSocket protocol enables interaction between a web client (such as a browser) and a web server with lower overheads, facilitating real-time data transfer from and to the server. This is made possible by providing a standardized way for the server to send content to the client without being first requested by the client, and allowing messages to be passed back and forth while keeping the connection open.

## Connect
On Beta environment, for example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit.com/v2/ticker/EOS_BTC");
```

Client side request:
``` text
GET wss://ws.thinkbit.com/v2/ticker/EOS_BTC HTTP/1.1
Host: ws.thinkbit.com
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/unknown");
```

Client side request:
``` text
GET wss://ws.thinkbit.com/v2/unknown HTTP/1.1
Host: ws.thinkbit.com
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/ticker/EOS");
```

Client side example:
``` text
GET wss://ws.thinkbit.com/v2/ticker/EOS HTTP/1.1
Host: ws.thinkbit.com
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/market/history/1d");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1529798400000,  // time, in millisecond
            "pair": "ETH_BTC",      // name of trade pair
            "values": [
                "0.076973",         // open price of period
                "0.076838",         // close price of period
                "0.07606",          // lowest price of period
                "0.077378",         // highest price of period
                "27.3411",          // trading volume
                "2.1000977805",     // turnover
                "0.076973",         // close price of last period
                "121",              // number of trades
                "0.205"             // trading volume of close price
            ]
        },
        {
            "time": 1529798400000,
            "pair": "EOS_ETH",
            "values": [
                "0.017866",
                "0.017433",
                "0.017178",
                "0.018546",
                "2013.0353",
                "35.5771107184",
                "0.017866",
                "123",
                "18.4377"
            ]
        },
        {
            "time": 1529798400000,
            "pair": "EOS_ETH",
            "values": [
                "0.001372",
                "0.00135",
                "0.001346",
                "0.001386",
                "2446.2574",
                "3.3256018155",
                "0.001372",
                "128",
                "20.1341"
            ]
        },
        {
            "time": 1529798400000,
            "pair": "EOS_USDT",
            "values": [
                "8.4371",
                "8.2357",
                "8.1938",
                "8.5026",
                "2681.5773",
                "22255.92854128",
                "8.4371",
                "126",
                "18.2521"
            ]
        },
        {
            "time": 1529798400000,
            "pair": "BTC_USDT",
            "values": [
                "6136.14",
                "6072.41",
                "5937.46",
                "6210.94",
                "3.7433",
                "22847.165608",
                "6136.14",
                "134",
                "0.0267"
            ]
        },
        {
            "time": 1529798400000,
            "pair": "ETH_USDT",
            "values": [
                "473.25",
                "465.78",
                "463.37",
                "475.6",
                "55.9782",
                "26252.350092",
                "473.25",
                "128",
                "0.4091"
            ]
        }
    ]
}
```

### Market ticker channel
URI：**/v2/market/ticker**  
Parameter: none  
Connect example：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit.com/v2/market/ticker");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1529807329418,          // time, in millisecond
            "pair": "ETH_BTC",              // name of trade pair
            "current": "0.076633",          // current price
            "volume_current": "0.2152",     / trading volume of current price
            "increment_24h": "0.000025",    // price change value in 24 hours
            "highest_24h": "0.077642",      // highest price in 24 hours
            "lowest_24h": "0.075476",       // lowest price in 24 hours
            "volume_24h": "257.1598",       // trading volume in 24 hours
            "highest_bid": "0.076441",      // highest bid
            "highest_bid_amount": "0.1",    // highest bid amount
            "lowest_ask": "0.076968",       // lowest ask
            "lowest_ask_amount": "0.1"      // lowest ask amount
        },
        {
            "time": 1529807329623,
            "pair": "EOS_ETH",
            "current": "0.017761",
            "volume_current": "17.8058",
            "increment_24h": "-0.00071",
            "highest_24h": "0.019542",
            "lowest_24h": "0.01707",
            "volume_24h": "18586.574699999997",
            "highest_bid": "0.017561",
            "highest_bid_amount": "7.75",
            "lowest_ask": "0.017704",
            "lowest_ask_amount": "7.68"
        },
        {
            "time": 1529807329504,
            "pair": "EOS_ETH",
            "current": "0.001353",
            "volume_current": "38.4417",
            "increment_24h": "-0.000072",
            "highest_24h": "0.001459",
            "lowest_24h": "0.001343",
            "volume_24h": "21542.515100000004",
            "highest_bid": "0.001346",
            "highest_bid_amount": "4.9",
            "lowest_ask": "0.001367",
            "lowest_ask_amount": "2.28"
        },
        {
            "time": 1529807329433,
            "pair": "EOS_USDT",
            "current": "8.2242",
            "volume_current": "18.0377",
            "increment_24h": "-0.5917",
            "highest_24h": "8.8159",
            "lowest_24h": "8.11",
            "volume_24h": "25004.455800000003",
            "highest_bid": "8.2006",
            "highest_bid_amount": "7.66",
            "lowest_ask": "8.2936",
            "lowest_ask_amount": "7.69"
        },
        {
            "time": 1529807329458,
            "pair": "BTC_USDT",
            "current": "6106.15",
            "volume_current": "0.0255",
            "increment_24h": "-10.59",
            "highest_24h": "6258.91",
            "lowest_24h": "5932.75",
            "volume_24h": "31.441700000000004",
            "highest_bid": "6028.13",
            "highest_bid_amount": "0.0518",
            "lowest_ask": "6137.7",
            "lowest_ask_amount": "0.2026"
        },
        {
            "time": 1529807329853,
            "pair": "ETH_USDT",
            "current": "467.83",
            "volume_current": "0.4279",
            "increment_24h": "-3.41",
            "highest_24h": "480.42",
            "lowest_24h": "449.2",
            "volume_24h": "511.4161000000001",
            "highest_bid": "465.94",
            "highest_bid_amount": "0.095",
            "lowest_ask": "469.14",
            "lowest_ask_amount": "0.098"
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/ticker/EOS_BTC");
```

Push example:
``` javascript
{
    "code": 0,
    "data": {
        "time": 1529808143623,                  // time, in millisecond
        "pair": "EOS_ETH",                      // name of trade pair
        "current": "0.017761",                  // current price
        "volume_current": "17.8058",            // trading volume of current price
        "increment_24h": "-0.00071",            // price change value in 24 hours
        "highest_24h": "0.019542",              // highest price in 24 hours
        "lowest_24h": "0.01707",                // lowest price in 24 hours
        "volume_24h": "18586.574699999997",     // trading volume in 24 hours
        "highest_bid": "0.017106",              // highest bid
        "highest_bid_amount": "28.83",          // highest bid amount
        "lowest_ask": "0.017692",               // lowest ask
        "lowest_ask_amount": "7.99"             // lowest ask amount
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/history/EOS_BTC/1m");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1529808300000,  // time, in millisecond
            "pair": "EOS_ETH",      // name of trade pair
            "values": [
                "0.017436",         // open price of period
                "0.017436",         // close price of period
                "0.017436",         // lowest price of period
                "0.017436",         // highest price of period
                "0",                // trading volume
                "0",                // turnover
                "0.017436",         // close price of last period
                "0",                // number of trades
                "17.5732"           // trading volume of close price
            ]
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/deal/EOS_ETH");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [        
        {
            "time": 1529811082258,  // time, in millisecond
            "side": "buy",          // deal direction
            "values": [
                "0.017262",         // deal price
                "16.1633"           // 成交量
            ]
        },
        {
            "time": 1529811012254,
            "side": "sell",
            "values": [
                "0.017277",
                "15.1537"
            ]
        }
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/handicap/EOS_ETH/0/1/5");
```

Push example:
``` javascript
{
    "code": 0,
    "data": {
        "asks": [
            {
                "values": [
                    "0.017409", // ask price
                    "7.96"      // ask amount
                ]
            },
            {
                "values": [
                    "0.017481",
                    "40"
                ]
            },
            {
                "values": [
                    "0.017535",
                    "23.39"
                ]
            },
            {
                "values": [
                    "0.017562",
                    "9.84"
                ]
            },
            {
                "values": [
                    "0.019102",
                    "17.74"
                ]
            }
        ],
        "bids": [
            {
                "values": [
                    "0.017021", // bid price
                    "6.81"      // bid amount
                ]
            },
            {
                "values": [
                    "0.0169",
                    "2.01"
                ]
            },
            {
                "values": [
                    "0.016827",
                    "71.92"
                ]
            },
            {
                "values": [
                    "0.01631",
                    "108.5"
                ]
            },
            {
                "values": [
                    "0.015604",
                    "62.15"
                ]
            }
        ]
    }
}
```
