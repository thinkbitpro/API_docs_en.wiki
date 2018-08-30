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
URI：**/v2/market/histories/{period}**  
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
var socket = new WebSocket("wss://ws.thinkbit.com/v2/market/histories/1d");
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
URI：**/v2/market/tickers**  
Parameter: none  
Connect example：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit.com/v2/market/tickers");
```

Push example:
``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1530862375429,                  // time, in millisecond
            "pair": "ETH_BTC",                      // name of trade pair
            "current": "0.070269",                  // current price
            "volume_current": "0.2399",             // trading volume of current price
            "increment_24h": "-0.001124",           // price change value in 24 hours
            "highest_24h": "0.072012",              // highest price in 24 hours
            "lowest_24h": "0.070082",               // lowest price in 24 hours
            "volume_24h": "222.45380000000003",     // trading volume in 24 hours
            "highest_bid": "0.069891",              // highest bid
            "highest_bid_amount": "0.1",            // highest bid amount
            "lowest_ask": "0.070642",               // lowest ask
            "lowest_ask_amount": "0.1",             // lowest ask amount
            "change_24h": "-1.5744"                 // price change percentage in 24 hours
        },
        {
            "time": 1530862374942,
            "pair": "EOS_ETH",
            "current": "0.018232",
            "volume_current": "29.6759",
            "increment_24h": "-0.000795",
            "highest_24h": "0.019975",
            "lowest_24h": "0.017696",
            "volume_24h": "27341.4681",
            "highest_bid": "0.017182",
            "highest_bid_amount": "9.33",
            "lowest_ask": "0.018661",
            "lowest_ask_amount": "30.15",
            "change_24h": "-4.1783"
        },
        {
            "time": 1530862375218,
            "pair": "EOS_BTC",
            "current": "0.001289",
            "volume_current": "17.0712",
            "increment_24h": "-0.000074",
            "highest_24h": "0.001379",
            "lowest_24h": "0.001284",
            "volume_24h": "20040.206399999995",
            "highest_bid": "0.001277",
            "highest_bid_amount": "4.85",
            "lowest_ask": "0.001305",
            "lowest_ask_amount": "4.89",
            "change_24h": "-5.4292"
        },
        {
            "time": 1530862375103,
            "pair": "EOS_USDT",
            "current": "8.3349",
            "volume_current": "43.1394",
            "increment_24h": "-0.633",
            "highest_24h": "9.1656",
            "lowest_24h": "8.3123",
            "volume_24h": "46383.8888",
            "highest_bid": "8.2472",
            "highest_bid_amount": "7.66",
            "lowest_ask": "8.4231",
            "lowest_ask_amount": "7.76",
            "change_24h": "-7.0585"
        },
        {
            "time": 1530862375228,
            "pair": "BTC_USDT",
            "current": "6460.67",
            "volume_current": "0.06",
            "increment_24h": "-176.13",
            "highest_24h": "6812.95",
            "lowest_24h": "5922.07",
            "volume_24h": "59.355399999999996",
            "highest_bid": "6425.71",
            "highest_bid_amount": "0.0985",
            "lowest_ask": "6492.45",
            "lowest_ask_amount": "0.0971",
            "change_24h": "-2.6538"
        },
        {
            "time": 1530862374902,
            "pair": "ETH_USDT",
            "current": "453.87",
            "volume_current": "0.9173",
            "increment_24h": "-16.49",
            "highest_24h": "478.88",
            "lowest_24h": "452",
            "volume_24h": "494.0506",
            "highest_bid": "451.62",
            "highest_bid_amount": "0.098",
            "lowest_ask": "456.42",
            "lowest_ask_amount": "0.097",
            "change_24h": "-3.5058"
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
        "time": 1530862637941,                  // time, in millisecond
        "pair": "EOS_ETH",                      // name of trade pair
        "current": "0.018365",                  // current price
        "volume_current": "0",                  // trading volume of current price
        "increment_24h": "-0.00066",            // price change value in 24 hours
        "highest_24h": "0.019975",              // highest price in 24 hours
        "lowest_24h": "0.017568",               // lowest price in 24 hours
        "volume_24h": "27323.188299999998",     // trading volume in 24 hours
        "highest_bid": "0.018019",              // highest bid
        "highest_bid_amount": "68.55",          // highest bid amount
        "lowest_ask": "0.018715",               // lowest ask
        "lowest_ask_amount": "52.99",           // lowest ask amount
        "change_24h": "-3.4691"                 // price change percentage in 24 hours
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

### Order book channel

URI：**/v2/orderbook/{pair}/{offset}/{accuracy}/{size}**  
Parameter:

| Param         | Type   | Description          | Required |
| ------------- |:------ | :------------------- | :-------:|
| pair          | string | name of trade pair   | yes      |
| size          | int    | length of data set   | yes      |
| offset        | int    | float offset         | yes      |
| accuracy      | int    | statistical accuracy | yes      |

#### statistical accuracy  
Used for order book data query and push, use half_even mode  

| Parameter |    Definition    |
| :-------: | :--------------: |
|  1        |  precision is 1  |
|  2        | precision is 2.5 |
|  5        |  precision is 5  |


#### Floating point offset

Used for order book data, use half_even mode, range: **0～10**

The max offset is 10. If trade pair precision < 10 then the max offset is the trade pair precision.

Response date format:

| Parameter    | Type  | Description |
| :----------- | :-----|:----------- |
| asks | array | sell side order set |
| bids | array | buy side order set  |

Connect example:
``` javascript
var socket = new WebSocket("wss://ws.thinkbit.com/v2/orderbook/EOS_ETH/0/1/5");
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
