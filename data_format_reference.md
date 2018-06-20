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