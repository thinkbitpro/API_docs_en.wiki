# ThinkBit Pro API Reference

# Trade API Reference

## Summary
### 1. Protocol & Request
The API only supports **HTTPS** protocol and **POST** method, and request and response message body should all be in JSON format

### 2. Request time check
1. There must be a **nonce** field in the requested JSON data, and the value should be **Unix time**, in milliseconds
2. **nonce** should not be 15s earlier/later than current time, he minimum request interval is 100ms
3. **nonce** duplicate request will be rejected
4. **nonce** should increase progressively, otherwise the request will be rejected

### 3. Request frequency check
1.  The minimum request interval is **100ms**, higher frequency can be obtained through application
2. The number of requests per minute is limited to **60**

### 4. Request signature check
The request header should include parameters of **key** and **signature** for signature verification

#### Signature steps
1. Convert the requested JSON data to a string
2. Use the API **secret** as HMAC key, sign the JSON string by SHA512, and the HEX string is used as signature.
3. Add the API **key** and **signature** to the request header

#### Signature Example
Suppose API key is abcdef and API secret is 123456  
1\. Request message body:
``` javascript
{
    "pair": "ETH_BTC",
    "price": 0.1,
    "amount": 1.0,
    "nonce": 1519808456000
}
```

Python signature code, data is JSON string:
``` python
import hmac
from hashlib import sha512

class ThinkBitApiClient(object):
    def __init__(self, api_key=None, api_secret=None):
        self.api_key = api_key
        self.api_secret = api_secret

    # signature function
    def sign(self, data):
        sign = hmac.new(self.api_secret, data, sha512) 
        return sign.hexdigest()
```
Java signature code, body is JSON string:
``` java
import org.apache.commons.codec.digest.HmacAlgorithms;
import org.apache.commons.codec.digest.HmacUtils;

public class ThinkBitApiClient {

    private final String apiKey;
    private final String apiSecret;

    public ThinkBitApiClient(String apiKey, String apiSecret) {
        this.apiKey = apiKey;
        this.apiSecret = apiSecret;
    }

    // signature function
    public String sign(String body) {
        HmacUtils hmac = new HmacUtils(HmacAlgorithms.HMAC_SHA_512, this.apiSecret);
        return hmac.hmacHex(body);
    }
}
```

2\. Use 123456 to do HMAC SHA512 for message body to get HEX format signarue:
``` text
b70ef30c20c423dd5c63e210b17244a7dce750b7657f85fb67271cc60d5f875621434fa918caddca6469f3b460ba4e0980bd971d03ef62187028da5278a419bf
```

3\. Add abcdef and the signature string to the request header:
``` text
api_key: abcdef
signature: b70ef30c20c423dd5c63e210b17244a7dce750b7657f85fb67271cc60d5f875621434fa918caddca6469f3b460ba4e0980bd971d03ef62187028da5278a419bf
```

### 5. Error notification
If there is an error, then there will be an **error** field in the response message body as error description.

## Account API

### 1. Query balance

URI:
**/v1/account/balance**  
Request message body:

| Param         | Description          | Type  | Requied |
| ------------- |:------------- | :----:| :-----:|
| currency | currency, return all currencies with no zero balance without this param | string | not |

Response message body:

| Param | Description | Type  |
| --- |:------ | :----:|
| key | currency | string |
| value | balance | number |

Example:  
With **currency** param, the request message body:
``` javascript
{
  "currency": "BTC",
  "nonce": 1519808123123
}
```
Response message body:
``` javascript
{
  "BTC": 123.12345678
}
```

Without **currency** param, the request message body:
``` javascript
{
  "nonce": 1519808123124
}
```
Response message body:
``` javascript
{
  "BTC": 123.12345678,
  "ETH": 234.23456789
}
```

## Order API

### 1. Create order
URI:**/v1/order/create**  
Request message body:

| Param         | Description          | Type  | Required |
| ------------- |:------------- | :----:| :-----:|
| pair | name of trade pair | string | yes |
| type | order type，market or limit | string | yes |
| side | buy or sell | string | yes |
| price | price of order | float, don't use this param when type is market | depend on type |
| amount | amount of order | float | yes |
| make_only | MakeOnly order | true or false | no |

Response message body: 

| Param         | Description          | Type  |
| ------------- |:------------- | :----:|
| order_id | order number | string |

Example:  
Create market order, request message body:
``` javascript
{
    "pair": "ETH_BTC",string
    "type": "market",
    "side": "buy",
    "amount": 10,
    "nonce": 1519808124125
}
```

Create limit order, request message body:
``` javascript
{
    "pair": "ETH_BTC",
    "type": "limit",
    "side": "buy",
    "price": 0.15,        // limit order should include price param
    "amount": 10,
    "nonce": 1519808124125
}
```

Response message body:
``` javascript
{
    "order_id": "123456"
}
```

### 2 Query order
URI:**/v1/order/query**

Request message body:

| Param         | Description          | Type  | Required |
| ------------- |:------------- | :----:| :-----:|
| order_id | order number | string | yes |

Response message body:  

Order format:

| Param         | Description          | Type  |
| ------------- |:------------- | :----:|
| order_id | order number | string |
| pair | name of trade pair | string |
| type | market or limit | string |
| side | buy or sell | string |
| price | price of order, 0 for market order | float |
| amount | amount of order | float |
| unclosed | amount of unclosed deal | float |
| create_time | order time, in ms | int |
| remove_time | cancel time, in ms | int |
| transactions | record of deal | array |

Deal format:

| Param         | Description          | Type  |
| ------------- |:------------- | :----:|
| price | price of deal | float |
| amount | amount of deal | float |
| create_time | deal time, in ms | int |

Example:  
Request message body:
``` javascript
{
    "order_id": "12345678",
    "nonce": 1519808125126
}
```
Request message body:
``` javascript
{
    "order_id": "12345678",
    "pair": "ETH_BTC",
    "type": "limit",
    "side": "buy",
    "price": 0.123456,
    "amount": 123.45,
    "unclosed": 23.45,
    "create_time": 1520312755000,
    "remove_time": 1520312756000,
    "transactions":
    [
        {
            "price": 0.123455,
            "amount": 123.45,
            "create_time": 1520312755000
        }
    ]
}
```

### 3 Cancel Order(Only valid for limit order)
URI:**/v1/order/cancel**

Request message body:

| Param         | Description          | Type  | Required |
| ------------- |:------------- | :----:| :-----:|
| order_id | order number | string | yes |

Response message body:  
empty json object

Example:  
Request message body:
``` javascript
{
    "order_id": "12345678",
    "nonce": 1519808126126
}
```
Response message body:
``` javascript
{}
```

# Market API Reference

## REST API Reference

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

## WebSocket API Reference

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
    "pair": "ETH_BTC",      // name of trade pair
    "size": 10              // initial dataset size, depends on deal frequency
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

## Data Format Reference

### JSON introduction

About WebSocket, [Wikipedia](https://en.wikipedia.org/wiki/JSON):
> **JSON** (JavaScript Object Notation) s an open-standard file format that uses human-readable text to transmit data objects consisting of attribute–value pairs and array data types (or any other serializable value). It is a very common data format used for asynchronous browser–server communication, including as a replacement for XML in some AJAX-style systems.<br/>
  JSON is a language-independent data format. It was derived from JavaScript, but as of 2017 many programming languages include code to generate and parse JSON-format data. The official Internet media type for JSON is application/json. JSON filenames use the extension .json.


- All API request & response data should be in JSON format
- response data includes code & data field
- code field is status code, 0 means ok, reference: [Status Code][$StatusCode]; data field is data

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

### Keyword

#### Period param
Used for market data query and push, for short: **$Period**

|  Param  | Definition  |
| :---: | :---: |
|  1m   |  1 minute  |
|  5m   |  5 minutes  |
|  15m  | 15 minutes |
|  30m  | 30 minutes |
|  1h   |  1 hour  |
|  2h   |  2 hours  |
|  4h   |  4 hours  |
|  6h   |  6 hours  |
|  12h  | 12 hours |
|  1d   |    1 day    |
|  1w   |    1 week    |
|  1M   |    1 month    |


#### Statistical param

##### Final precision of floating point number
Used for handicap data query and push, use half_even mode, for short: **$Accuracy**

| Param |     Definition      |
| :--: | :-----------: |
|  1   |  precision is 1  |
|  2   | precision is 2.5 |
|  5   |  precision is 5  |


##### Floating point offset

Used for handicap data, use half_even mode, range: **0～10**

The max offset is 10. If trade pair precision < 10 then the max offset is the trade pair precision. For short: **$Offset**

[$StatusCode]: https://github.com/thinkbitpro/API_docs_en/wiki/data_format_reference#status-code

