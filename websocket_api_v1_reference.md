## WebSocket API v1 Reference

### WebSocket introduction

About WebSocket, [Wikipedia](https://en.wikipedia.org/wiki/WebSocket):
> **WebSocket** is a computer communications protocol, providing full-duplex communication channels over a single TCP connection. The WebSocket protocol was standardized by the IETF as RFC 6455 in 2011, and the WebSocket API in Web IDL is being standardized by the W3C.<br/>
  The WebSocket protocol enables interaction between a web client (such as a browser) and a web server with lower overheads, facilitating real-time data transfer from and to the server. This is made possible by providing a standardized way for the server to send content to the client without being first requested by the client, and allowing messages to be passed back and forth while keeping the connection open.


### Topic

#### Connection

Chrome console example:
``` javascript
var websocket = new WebSocket(“wss://ws.thinkbit.com/v1/ticker”);
websocket.send(...)；// request json
```

#### Subscribe

Send subscribe request after topic connected, market data example:

``` javascript
{
    "action": "subscribe",
    "pairs": ["LTC_BTC", "ETH_BTC"]
}
```

After the subscription is done, the server will push the current state immediately, and then push it when the market changes

#### Unsubscribe

When you need to unsubscribe, send unsubscribe request to the topic with subscription params, market data example:

``` javascript
{
    "action": "unsubscribe",
    "pairs": ["LTC_BTC", "ETH_BTC"]
}
```

After the unsubscrition is done, server will stop push immediately.

### Price data

Topic URI：**/v1/ticker**   
Subscription format:

| Param | Type   | Description       | Required |
| ------ | :----- | :--------- | :------: |
| pair   | string | name of trade pair |    yes    |

Example:

``` javascript
{
    "code":0,
    "data": {
        "time": 1525927809274,                  // time, in ms
        "pair": "EOS_BTC",                      // name of trade pair
        "current": "150.68411158",              // current price
        "volume_current": "65.47544137",        // current volume
        "increment_24h" :"0",                   // price change in 24 hours
        "highest_24h": "150.99986053",          // highest price in 24 hours
        "volume_24h": "636520.64962147",        // deal volume in 24 hours
        "lowest_24h": "150.0000316",            // lowest price in 24 hours
        "lowest_ask": "150.00053424",           // lowest ask
        "lowest_ask_amount": "79.17789682",     // lowest ask amount
        "highest_bid": "150.9998536",           // highest bid
        "highest_bid_amount": "37.09795197"     // highest bid amount
    }
}
```

### Market data

Topic URI：**/v1/market**  
Subscription format:

| Param         | Type        | Description | Required |
| ------------- |:------------- | :-----| :-----:|
| action | string | subscribe or unsubscribe<br/>default value is subscribe without this param | no |
| pairs | string | name of trade pairs<br/> multiple pairs delimited by comma<br/>return all pairs without this param | no |

Subscribe to specified trade pair, example:
``` javascript
{
    "action": "subscribe",
    "pairs": ["LTC_BTC", "ETH_BTC"]
}
```
Subscribe to all trade pairs, example:

``` javascript
{
    "action": "subscribe"
}
```

Push data format:  
Market data set, example:
``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1525881600000,      // time, in ms  
             "values":[
                "150.56736061",         // start price
                "150.68411158",         // end price
                "150.0000316",          // lowest price
                "150.99986053",         // highest price
                "636520.64962147",      // deal amount
                "95797659.63281007",    // deal volume
                "150.56736061",         // end price of last period
                "12791",                // deal numbers
                "65.47544137"           // current volume
            ],
            "pair": "EOS_BTC"           // name of trade pair
        },
        ...
        {"time":1525881600000,"values":["150.06453312","150.54050683","150.0052226","150.99869319","8069.04664474","1214571.6974991019910329","150.06453312","161","62.83798772"],"pair":"ETH_BTC"}]}
```

### History data

Topic URI：**/v1/history**  
Subscription format:

| Param         | Type        | Description | Required |
| ------------- |:------------- | :-----| :-----:|
| pair | string | name of trade pair | yes |
| period | string | market period, reference: [$Period][$Period] | yes |

Example:
``` javascript
{
    "action": "subscribe",
    "pair": "ETH_BTC",          // name of trade pair
    "period": "1m".             // market period, reference: $Period
}
```
Push data format:  
History data set, example:

``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1525929480000,  // time, in ms
            "values": [
                "150.68411158",     // start price
                "150.68411158",     // end price
                "150.68411158",     // lowest price
                "150.68411158",     // highest price
                "0",                // deal amount
                "0",                // deal volume
                "150.68411158",     // end price of last period
                "0",                // deal numbers
                "65.47544137"       // current volume
            ],
            "pair": "EOS_BTC"       // name of trade pair
        },
        ...
        {"time":1525930020000,"values":["150.68411158","150.68411158","150.68411158","150.68411158","0","0","150.68411158","0","65.47544137"],"pair":"EOS_BTC"}
    ]
}
```

### Deal data

Topic URI：**/v1/deal_list**  
Subscription format:

| Param         | Type  | Description          | Required |
| ------------- | :-----|:------------- | :-----:|
| pair | string | name of trade pair | yes |
| size | int | length of data set | yes |

Example:

``` javascript
{
    "action": "subscribe",
    "pair": "ETH_BTC",		// name of trade pair
    "size": 10            	// initial dataset size, depends on deal frequency
}
```
Push data format:  
Deal data set, example:

``` javascript
{
    "code": 0,
    "data": [
        {
            "time": 1525926414642,    // time, in ms
            "values": [
                "150.68411158",       // deal price
                "65.47544137"         // deal amount
            ],
            "side":"sell"             // sell or buy
        },
        ...
        {"time":1525926414344,"values":["150.52814459","86.9870959"],"side":"buy"},
        ...
        {"time":1525926414143,"values":["150.42221019","28.64832951"],"side":"sell"}
    ]
}
```

### Handicap data

Topic URI：**/v1/handicap**  
Subscription format:

| Param         | Type        | Description | Required |
| ------------- |:------------- | :-----| :-----:|
| pair | string | name of trade pair | yes |
| size | int | length of data set | yes |
| offset | int | float offset, reference: [$Offset][$Offset] | yes |
| accuracy | int | statistical accuracy, reference: [$Accuracy][$Accuracy] | yes |

Example:
``` javascript
{
    "action": "subscribe",
    "pair": "ETH_BTC",      // name of trade pair 
    "size": 10,             // max deal levels: 5、10、20, 10 by default
    "offset": 0,            // floating point offset, reference: $Offset
    "accuracy": 1           // statistical accuracy, reference: $Accuracy
}
```
Push data format:

| Param         | Type  | Description          |
| :------------ | :-----|:------------- |
| asks | array | sell side order set |
| bids | array | buy side order set |

Example:
``` javascript
{
    "code": 0,
    "data": {
        "asks": [
            {
                "values": [
                    "150.00053424",   // sell price
                    "79.17789682"     // sell amount
                ]
            },
            ...
            {"values":["150.00215146","35.46568449"]}
        ],
        "bids": [
            {
                "values": [
                    "150.9998536",    // buy price
                    "37.09795197"     // buy amount
                ]
            },
            ...
            {"values":["150.99885442","55.41426742"]}
        ]
    }
}
```

[$Period]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#period-param
[$Accuracy]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#final-precision-of-floating-point-number
[$Offset]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#floating-point-offset
[$StatusCode]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#status-code