# WebSocketでの情報受信
## URI
```
wss://lightning.bitflyer.jp/signalr/connect
```
## Query String Parameters
```
transport:webSockets
groupsToken:**********************************
messageId:s-0,16A60100D
clientProtocol:1.5
account_id:BF10-8592-9354-63
token:****************************
products:FX_BTC_JPY,heartbeat
connectionToken:************************
connectionData:[{"name":"bfexhub"}]
tid:8
```
## Request Headers
```
Accept-Encoding:gzip, deflate, br
Accept-Language:ja,en-US;q=0.9,en;q=0.8
Cache-Control:no-cache
Connection:Upgrade
Host:lightning.bitflyer.jp
Origin:https://lightning.bitflyer.jp
Pragma:no-cache
Sec-WebSocket-Extensions:permessage-deflate; client_max_window_bits
Sec-WebSocket-Key:***************==
Sec-WebSocket-Version:13
Upgrade:websocket
User-Agent:Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36
Cookie:
visid_incap_502904=****************************************************************;
ai_user=Z4XGe|2017-09-16T09:45:53.047Z;
visid_incap_471748=****************************************************************;
__cfduid=********************************;
visid_incap_259540=****************************************************************;
region=JP;
_ga=GA1.2.96876300.1505555153;
_ga=GA1.3.96876300.1505555153;
_tdim=******-****-****-****-**********;
important_notice_1=true;
visid_incap_466010=****************************************************************;
important_notice_2=true;
important_notice_3=true;
important_notice_4=true;
_gid=GA1.3.1863002037.1518422514;
_gid=GA1.2.1863002037.1518422514;
language=ja-JP;
__RequestVerificationToken=****************************************************************;
ASP.NET_SessionId=****************;
history_id=******-****-****-****-***********;
api_session=****************************;
ai_session=*****|**************|************.***
```

## Chart Message
```JSON
{
    "C": "s-0,16A5CAC95", 
    "M": [
        {
            "A": [
                "ち〇こいじり虫", 
                "SFD痛いｗｗｗ", 
                "", 
                13120433, 
                "MAIN_JP"
            ], 
            "H": "BFEXHub", 
            "M": "addNewMessageToPage"
        }
    ]
}
```
## Ticker Message
```JSON
{
    "C": "s-0,16A5CAB3D", 
    "M": [
        {
            "A": [
                [
                    {
                        "bd": {
                            "a": [
                                {
                                    "p": 1300872.0, 
                                    "s": 1.003
                                }, 
                                {
                                    "p": 1300000.0, 
                                    "s": 17.1845157
                                }
                            ], 
                            "b": [
                                {
                                    "p": 1196342.0, 
                                    "s": 0.02
                                }
                            ], 
                            "mp": 1299973.0
                        }, 
                        "pc": "FX_BTC_JPY", 
                        "ti": 9068969, 
                        "tk": {
                            "LTP": 1300000.0, 
                            "ba": 1300000.0, 
                            "bas": 17.1845157, 
                            "bb": 1299946.0, 
                            "bbs": 0.5, 
                            "he": "BUSY", 
                            "mav": 0.0, 
                            "mbv": 0.0, 
                            "tad": 6345.30355804, 
                            "tbd": 7469.13063669, 
                            "tis": "BUY", 
                            "ts": "OPEN", 
                            "tv": 0.1, 
                            "v": 226976.68268869
                        }, 
                        "ts": "2018-02-19T12:22:43.9467275Z", 
                        "tt": "UPDATE"
                    }, 
                    {
                        "bd": {
                            "a": [], 
                            "b": [
                                {
                                    "p": 1299113.0, 
                                    "s": 0.0
                                }
                            ], 
                            "mp": 1299973.0
                        }, 
                        "pc": "FX_BTC_JPY", 
                        "ti": 9068970, 
                        "tk": {
                            "LTP": 1300000.0, 
                            "ba": 1300000.0, 
                            "bas": 17.1845157, 
                            "bb": 1299946.0, 
                            "bbs": 0.5, 
                            "he": "BUSY", 
                            "mav": 0.0, 
                            "mbv": 0.0, 
                            "tad": 6345.30355804, 
                            "tbd": 7469.12063669, 
                            "tis": null, 
                            "ts": "OPEN", 
                            "tv": 0.0, 
                            "v": 226976.48268869
                        }, 
                        "ts": "2018-02-19T12:22:44.0872153Z", 
                        "tt": "UPDATE"
                    }
                ]
            ], 
            "H": "BFEXHub", 
            "M": "ReceiveTickers"
        }
    ]
}
```

## Order Update (MARKET)
```JSON
{
    "C": "s-0,16A6BA3DD", 
    "M": [
        {
            "A": [
                [
                    {
                        "order": {
                            "OrderStateForGUI": "COMPLETED", 
                            "account_id": "BF**-****-****-**", 
                            "average_price": 1298732.0, 
                            "cancel_size": 0.0, 
                            "executed_size": 0.00114514, 
                            "expire_date": "2018-03-21T13:06:23", 
                            "max_commission": 0.0, 
                            "order_date": "2018-02-19T13:06:23", 
                            "order_events": [
                                {
                                    "commission": 0.0, 
                                    "event_date": "2018-02-19T13:06:23", 
                                    "execution_id": null, 
                                    "order_event": "NEW", 
                                    "price": 0.0, 
                                    "reason": "", 
                                    "sfd": 0.0, 
                                    "size": 0.00114514
                                }, 
                                {
                                    "commission": 0.0, 
                                    "event_date": "2018-02-19T13:06:28.8881508Z", 
                                    "execution_id": null, 
                                    "order_event": "ACK", 
                                    "price": 0.0, 
                                    "reason": "", 
                                    "sfd": 0.0, 
                                    "size": 0.00114514
                                }, 
                                {
                                    "commission": 0.0, 
                                    "event_date": "2018-02-19T13:06:28.8881508Z", 
                                    "execution_id": "JEX20180219-130628-667804F", 
                                    "order_event": "EXECUTION", 
                                    "price": 1298732.0, 
                                    "reason": "", 
                                    "sfd": -8.0, 
                                    "size": 0.00114514
                                }
                            ], 
                            "order_id": "JFX20180219-130628-613625F", 
                            "order_ref_id": "JRF20180219-220623-596572", 
                            "order_state": "COMPLETED", 
                            "order_type": "MARKET", 
                            "outstanding_size": 0.0, 
                            "parent_order_id": "", 
                            "price": 0.0, 
                            "product_code": "FX_BTC_JPY", 
                            "reason": null, 
                            "side": "BUY", 
                            "size": 0.00114514, 
                            "time_in_force": "GTC", 
                            "total_commission": 0.0
                        }, 
                        "order_event_updates": [
                            {
                                "commission": 0.0, 
                                "event_date": "2018-02-19T13:06:28.8881508Z", 
                                "execution_id": null, 
                                "order_event": "ACK", 
                                "price": 0.0, 
                                "reason": "", 
                                "sfd": 0.0, 
                                "size": 0.00114514
                            }, 
                            {
                                "commission": 0.0, 
                                "event_date": "2018-02-19T13:06:28.8881508Z", 
                                "execution_id": "JEX20180219-130628-667804F", 
                                "order_event": "EXECUTION", 
                                "price": 1298732.0, 
                                "reason": "", 
                                "sfd": -8.0, 
                                "size": 0.00114514
                            }
                        ]
                    }
                ]
            ], 
            "H": "BFEXHub", 
            "M": "ReceiveOrderUpdates"
        }
    ]
}
```

## Order Update (LIMIT)
```JSON
{
    "C": "s-0,16A6DDBBD", 
    "M": [
        {
            "A": [
                [
                    {
                        "order": {
                            "OrderStateForGUI": "COMPLETED", 
                            "account_id": "BF**-****-****-**", 
                            "average_price": 1301099.0, 
                            "cancel_size": 0.0, 
                            "executed_size": 0.00724545, 
                            "expire_date": "2018-03-21T13:12:46", 
                            "max_commission": 0.0, 
                            "order_date": "2018-02-19T13:12:46", 
                            "order_events": [
                                {
                                    "commission": 0.0, 
                                    "event_date": "2018-02-19T13:12:46", 
                                    "execution_id": null, 
                                    "order_event": "NEW", 
                                    "price": 1314159.0, 
                                    "reason": "", 
                                    "sfd": 0.0, 
                                    "size": 0.00724545
                                }, 
                                {
                                    "commission": 0.0, 
                                    "event_date": "2018-02-19T13:12:46.6039124Z", 
                                    "execution_id": null, 
                                    "order_event": "ACK", 
                                    "price": 1314159.0, 
                                    "reason": "", 
                                    "sfd": 0.0, 
                                    "size": 0.00724545
                                }, 
                                {
                                    "commission": 0.0, 
                                    "event_date": "2018-02-19T13:12:46.6039124Z", 
                                    "execution_id": "JEX20180219-131246-703425F", 
                                    "order_event": "EXECUTION", 
                                    "price": 1301099.0, 
                                    "reason": "", 
                                    "sfd": -48.0, 
                                    "size": 0.00724545
                                }
                            ], 
                            "order_id": "JFX20180219-131246-681474F", 
                            "order_ref_id": "JRF20180219-221246-942785", 
                            "order_state": "COMPLETED", 
                            "order_type": "LIMIT", 
                            "outstanding_size": 0.0, 
                            "parent_order_id": "", 
                            "price": 1314159.0, 
                            "product_code": "FX_BTC_JPY", 
                            "reason": null, 
                            "side": "BUY", 
                            "size": 0.00724545, 
                            "time_in_force": "GTC", 
                            "total_commission": 0.0
                        }, 
                        "order_event_updates": [
                            {
                                "commission": 0.0, 
                                "event_date": "2018-02-19T13:12:46.6039124Z", 
                                "execution_id": null, 
                                "order_event": "ACK", 
                                "price": 1314159.0, 
                                "reason": "", 
                                "sfd": 0.0, 
                                "size": 0.00724545
                            }, 
                            {
                                "commission": 0.0, 
                                "event_date": "2018-02-19T13:12:46.6039124Z", 
                                "execution_id": "JEX20180219-131246-703425F", 
                                "order_event": "EXECUTION", 
                                "price": 1301099.0, 
                                "reason": "", 
                                "sfd": -48.0, 
                                "size": 0.00724545
                            }
                        ]
                    }
                ]
            ], 
            "H": "BFEXHub", 
            "M": "ReceiveOrderUpdates"
        }
    ]
}
```

## RESTでの情報送信
## URL(POST)
```
https://lightning.bitflyer.jp/api/trade/sendorder
```

## Request Headers
```JSON
accept:*/*
accept-encoding:gzip, deflate, br
accept-language:ja,en-US;q=0.9,en;q=0.8
content-length:245
content-type:application/json; charset=utf-8
origin:https://lightning.bitflyer.jp
referer:https://lightning.bitflyer.jp/trade
user-agent:Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36
x-requested-with:XMLHttpRequest
cookie:visid_incap_502904=***************************************;
ai_user=Z4XGe|2017-09-16T09:45:53.047Z;
visid_incap_471748=***************************************;
__cfduid=***************************************;
visid_incap_259540=***************************************;
region=JP;
_ga=GA1.2.96876300.1505555153;
_ga=GA1.3.96876300.1505555153;
_tdim=******-****-*****-******;
important_notice_1=true;
visid_incap_466010=***************************************;
important_notice_2=true;
important_notice_3=true;
important_notice_4=true;
_gid=GA1.3.1863002037.1518422514;
_gid=GA1.2.1863002037.1518422514;
language=ja-JP;
__RequestVerificationToken=***************************************;
ASP.NET_SessionId=******************;
history_id=*******-****-****-****-************;
api_session=***************************************;
ai_session=*****|***********|***********.***
```

## Request Payload (MARKET)
```JSON
{
    "account_id": "BF**-****-****-**", 
    "is_check": false, 
    "lang": "ja", 
    "minuteToExpire": 43200, 
    "ord_type": "MARKET", 
    "order_ref_id": "JRF20180219-220623-596572", 
    "price": 0, 
    "product_code": "FX_BTC_JPY", 
    "side": "BUY", 
    "size": 0.00114514, 
    "time_in_force": "GTC"
}
```
## Request Payload (LIMIT)
```JSON
{
    "account_id": "BF**-****-****-**",
    "is_check": false, 
    "lang": "ja", 
    "minuteToExpire": 43200, 
    "ord_type": "LIMIT", 
    "order_ref_id": "JRF20180219-221246-942785", 
    "price": 1314159, 
    "product_code": "FX_BTC_JPY", 
    "side": "BUY", 
    "size": 0.00724545, 
    "time_in_force": "GTC"
}
```