## REST API v1 Reference

### REST introduction

About Representational State Transfer, [Wikipedia](https://en.wikipedia.org/wiki/REST):
> **Representational State Transfer (REST)** is an architectural style that defines a set of constraints and properties based on HTTP. Web Services that conform to the REST architectural style, or RESTful web services, provide interoperability between computer systems on the Internet. REST-compliant web services allow the requesting systems to access and manipulate textual representations of web resources by using a uniform and predefined set of stateless operations. Other kinds of web services, such as SOAP web services, expose their own arbitrary sets of operations.

### Price Data

Query market price of specified trade pair  
URI: **/v1/ticker**  
Method: **GET**  
Param:

| Param | Type   | Description       | Required |
| :----- | :----- | :--------- | :------: |
| pair   | string | name of trade pair |    yes    |

Response fromat:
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

Query market data of specified or all trade paris  
URI: **/v1/market**  
Method: **GET**  
Param:

| Param         | Type        | Description  | Required |
| ------------- |:------------- | :-----| :-----:|
| pairs | string | name of trade pairs<br/> multiple pairs delimited by comma<br/>return all pairs without this param | no |

Response fromat:  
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

Query history data of specified trade pair  
URI: **/v1/history**  
Method: **GET**  
Param:

| Param | Type     | Description                         | Required |
| :----- | :------- | :--------------------------- | :------: |
| pair   | string   | name of trade pair                   |    yes    |
| period | string | market period, reference: [$Period][$Period] |    yes    |
| size | int | length of data set | yes |

Response fromat:  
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

### History data by time period

Query history data of specified trade pair by specified time period  
URI: **/v1/history/millis**  
Method: **GET**  
Param:

| Param         | Type        | Type  | Required |
| ------------- |:------------- | :-----| :-----:|
| pair | string | name of trade pair | yes |
| period | string | market period, reference: [$Period][$Period] | yes |
| begin | bigint | start time of query, in ms | yes |
| end | bigint | end time of query, in ms | yes |

Response fromat:  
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

Query transaction data of specified trade pair  
URI: **/v1/deal/list**  
Method: **GET**  
Param:

| Param | Type   | Description       | Required |
| ------ | ------ | ---------- | :------: |
| pair   | string | name of trade pair |    yes    |
| size   | int   | length of data set |    yes    |

Response fromat:  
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

Query handicap data of specified trade pair  
URI: **/v1/handicap**  
Method: **GET**  
Param:

| Param         | Type        | Description | Required |
| ------------- |:------------- | :-----| :-----:|
| pair | string | name of trade pair | yes |
| size | int | length of data set | yes |
| offset | int | float offset, reference: [$Offset][$Offset] | yes |
| accuracy | int | statistical accuracy, reference: [$Accuracy][$Accuracy] | yes |

Response fromat:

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

### Server time
  
URI: **/v1/time**  
Method: **GET**  
Param: null  
Response format, example:
``` javascript
{
    "iso": "2018-05-10T14:45:27.817+08:00",   // ISO8601 (yyyy-MM-ddTHH:mm:ss.SSSZZ) format timestamp
    "mills":1525934727817,                    // timestamp, in ms
    "epoch":1525934727                        // Unix time
}
```

[$Period]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#period-param
[$Accuracy]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#final-precision-of-floating-point-number
[$Offset]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#floating-point-offset
[$StatusCode]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#status-code