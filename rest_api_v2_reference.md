# REST API v2 Reference

## REST introduction

About Representational State Transfer, [Wikipedia](https://en.wikipedia.org/wiki/REST):
> **Representational State Transfer (REST)** is an architectural style that defines a set of constraints and properties based on HTTP. Web Services that conform to the REST architectural style, or RESTful web services, provide interoperability between computer systems on the Internet. REST-compliant web services allow the requesting systems to access and manipulate textual representations of web resources by using a uniform and predefined set of stateless operations. Other kinds of web services, such as SOAP web services, expose their own arbitrary sets of operations.

## Response data format
- All API response data should be in JSON format
- response data includes code & data field
- code field is status code, 0 means ok, data field is data

Example:
``` javascript
{
    "code": 0,
    "data": ...
}
```

### Status code

#### 1001 param missing

Example:

``` javascript
{
    "code": 1001,     // status code
    "data": "pair"    // missed param
}
```

#### 1002 invalid param

Example:

``` javascript
{
    "code": 1002,     // status code
    "data": "pair"    // invalid param
}
```

#### 1003 Type param mismatch

Example:

``` javascript
{
    "code": 1003,     // status code
    "data": "pair"    // Type mismatch param
}
```

#### 1004 non-exist trade pair

Example:

``` javascript
{
    "code":1004,      // status code
    "data":"1111"     // non-exist trade pair
}
```

## Endpoint

### Market history period endpoint

Query market period data of specified period  
URI: **/v2/market/history**  
Method: **GET**  
Parameter:

| Name   | Type   | Description   | Required |
| :----- | :----- | :------------ | :------: |
| period | string | market period |    yes   |

Period:

|  Parameter  | Definition  |  Parameter  | Definition  |  Parameter  | Definition  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  1 minute  |  1h   |  1 hour  |  1d   |    1 day    |
|  5m   |  5 minutes |  2h   |  2 hours |  1w   |    1 week   |
|  15m  | 15 minutes |  4h   |  4 hours |  1M   |    1 month  |
|  30m  | 30 minutes |  6h   |  6 hours |
|       |            |  12h  | 12 hours |

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/market/history?period=1m
```

Response example:  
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

### Market ticker endpoint

Query market ticker data  
URI: **/v2/market/ticker**  
Method: **GET**  

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/market/ticker
```

Response example:  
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

### Ticker endpoint

Query ticker data of specified trade pair  
URI: **/v2/ticker/{pair}**  
Method: **GET**  
Parameter:

| Parameter | Type   | Description       | Required |
| :----- | :----- | :--------- | :------: |
| pair   | string | name of trade pair |    yes    |

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/ticker/EOS_BTC
```

Response example:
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

### History endpoint
Query history period data of specified trade pair

#### Query by result set size  
URI：**/v2/history/{pair}?period={period}&size={size}**  
Method: **GET**  
Parameter:

| Parameter | Type     | Description                         | Required |
| :----- | :------- | :--------------------------- | :------: |
| pair   | string   | name of trade pair                   |    yes    |
| period | string | market period |    yes    |
| size | int | length of data set | yes |

Period:

|  Parameter  | Definition  |  Parameter  | Definition  |  Parameter  | Definition  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  1 minute  |  1h   |  1 hour  |  1d   |    1 day    |
|  5m   |  5 minutes |  2h   |  2 hours |  1w   |    1 week   |
|  15m  | 15 minutes |  4h   |  4 hours |  1M   |    1 month  |
|  30m  | 30 minutes |  6h   |  6 hours |
|       |            |  12h  | 12 hours |

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/history/EOS_BTC?period=1m&size=2
```

Response example:  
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
        },
        {
            "time":1528988640000,
            "values":[
                "0.00195183",
                "0.00195183",
                "0.00195183",
                "0.00195183",
                "0",
                "0",
                "0.00195183",
                "0",
                "8.33"
            ],
            "pair":"EOS_BTC"
        }
    ]
}
```

#### Query by specified time scope
URI：**/v2/history/millis/{pair}?period={period}&begin={begin}&end={end}**  
Method: **GET**  
Parameter:

| Parameter         | Type        | Type  | Required |
| ------------- |:------------- | :-----| :-----:|
| pair | string | name of trade pair | yes |
| period | string | market period | yes |
| begin | bigint | start time of query, in millisecond | yes |
| end | bigint | end time of query, in millisecond | yes |

Period:

|  Parameter  | Definition  |  Parameter  | Definition  |  Parameter  | Definition  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  1 minute  |  1h   |  1 hour  |  1d   |    1 day    |
|  5m   |  5 minutes |  2h   |  2 hours |  1w   |    1 week   |
|  15m  | 15 minutes |  4h   |  4 hours |  1M   |    1 month  |
|  30m  | 30 minutes |  6h   |  6 hours |
|       |            |  12h  | 12 hours |

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/history/millis/EOS_BTC?period=1m&begin=1529337599000&end=1529423999000
```

Response example:  
``` javascript
{
    "code":0,
    "data":[
        {
            "time":1529337600000,   // time, in millisecond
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
            "time":1529337660000,
            "values":[
                "0.00195183",
                "0.00195183",
                "0.00195183",
                "0.00195183",
                "0",
                "0",
                "0.00195183",
                "0",
                "8.33"
            ],
            "pair":"EOS_BTC"
        },
        ...
        {
            "time":1529418300000,
            "values":[
                "0.00195183",
                "0.00195183",
                "0.00195183",
                "0.00195183",
                "0",
                "0",
                "0.00195183",
                "0",
                "8.33"
            ],
            "pair":"EOS_BTC"
        }
    ]
}
```

### Deal endpoint

Query transaction data of specified trade pair  
URI: **/v2/deal/{pair}**  
Method: **GET**  
Parameter:

| Parameter | Type   | Description       | Required |
| ------ | ------ | ---------- | :------: |
| pair   | string | name of trade pair |    yes    |
| size   | int   | length of data set |    yes    |

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/deal/EOS_BTC?size=2
```

Response example:  
``` javascript
{
    "code": 0,
    "data": [        
        {
            "time":1528702831487,   // time, in millisecond
            "values":[
                "0.00195183",       // deal price
                "8.33"              // deal amount
            ],
            "side":"sell"           // deal direction, sell or buy
        },
        {
            "time":1528696965362,
            "values":[
                "0.00194654",
                "2.41"
            ],
            "side":"sell"
        }
    ]
}
```

### Handicap endpoint

Query handicap data of specified trade pair  
URI：**/v2/handicap/{pair}?offset={offset}&accuracy={accuracy}&size={size}**  
Method: **GET**  
Parameter:

| Parameter         | Type        | Description | Required |
| ------------- |:------------- | :-----| :-----:|
| pair | string | name of trade pair | yes |
| size | int | length of data set | yes |
| offset | int | float point offset | yes |
| accuracy | int | statistical accuracy | yes |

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

Response example:

| Parameter    | Type  | Description |
| :----------- | :-----|:----------- |
| asks | array | sell side order set |
| bids | array | buy side order set  |

Request example:
``` text
curl https://api.thinkbit-beta.com/v2/handicap/EOS_BTC?offset=0&accuracy=1&size=5
```

Response example:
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

### Time endpoint
retrieve server time  

URI: **/v2/time**  
Method: **GET**  
Parameter: null  
Response example:
``` javascript
{
    "iso":"2018-06-19T16:28:22.755Z",   // ISO8601 (yyyy-MM-ddTHH:mm:ss.SSSZZ) format timestamp
    "mills":1529425702755,              // timestamp, in millisecond
    "epoch":1529425702                  // Unix time
}
```
