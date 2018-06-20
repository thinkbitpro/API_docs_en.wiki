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
Response message body:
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

### 3 Query active order
URI:**/v1/order/active**

Request message body:

| Param         | Description          | Type  | Required |
| ------------- |:------------- | :----:| :-----:|
| pair | name of trade pair | string | yes |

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
    "pair": "EOS_ETH",
    "nonce": 1519808125126
}
```
Response message body:
``` javascript
[
    {
        "order_id": "12345678",
        "pair": "EOS_ETH",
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
]
```

### 4 Cancel Order(Only valid for limit order)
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