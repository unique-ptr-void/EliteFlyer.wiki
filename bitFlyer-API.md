# 概要
bitFlyer Lightningのブラウザでの通信内容をChromeで解析しました。URLとリクエストに対するレスポンスをそれぞれまとめています。ほぼ全ての列挙できていると思います。まあ、リバースエンジニアリングといえばそうだし、裏API掘ってるといえばそうだけど、もともとブラウザで鬼のようにアクセスしているものなので、別に公開したからといって何も問題はないでしょう。そもそも、裏API叩いて大量取引するような人は既にこれくらい分析しているはずですし。では、みんなの遊び場bitFlyer Lightningが、裏でどのような通信をしているかをエンターテイメントとしてお楽しみください。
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
account_id:BF**-****-****-**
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
成行の注文の状況です。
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
指値の注文の状況です。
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

# RESTでの情報送信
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

## Request (MARKET)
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
## Request (LIMIT)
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

# RESTでの情報受信

## Lightning上の各通貨の価格
```
https://lightning.bitflyer.jp/api/trade/ticker/all?v=1
```

```JSON
[
    {
        "board": null, 
        "price_disparity": 0.10701191489361703, 
        "product_code": "BTC_JPY", 
        "sfd_range": 0.005, 
        "tick_id": 397877, 
        "ticker": {
            "LTP": 1175000.0, 
            "best_ask": 1175000.0, 
            "best_ask_size": 3.004, 
            "best_bid": 1174646.0, 
            "best_bid_size": 0.2, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 2532.420632, 
            "total_bid_depth": 2983.04312085, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 21565.35313232
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:47.087"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "FX_BTC_JPY", 
        "sfd_range": 0.0, 
        "tick_id": 9188280, 
        "ticker": {
            "LTP": 1300739.0, 
            "best_ask": 1300813.0, 
            "best_ask_size": 0.35368352, 
            "best_bid": 1300726.0, 
            "best_bid_size": 0.18, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 6779.20191954, 
            "total_bid_depth": 7468.04731322, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 218308.82866411
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:47.12"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "ETH_BTC", 
        "sfd_range": 0.0, 
        "tick_id": 42490, 
        "ticker": {
            "LTP": 0.0867, 
            "best_ask": 0.08698, 
            "best_ask_size": 1.757, 
            "best_bid": 0.0867, 
            "best_bid_size": 0.175, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 2460.7836955, 
            "total_bid_depth": 1862.2621117, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 3215.9233125
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:45.993"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "BCH_BTC", 
        "sfd_range": 0.0, 
        "tick_id": 22655, 
        "ticker": {
            "LTP": 0.1395, 
            "best_ask": 0.13946, 
            "best_ask_size": 0.3, 
            "best_bid": 0.13867, 
            "best_bid_size": 0.08509886, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 511.71000199, 
            "total_bid_depth": 566.07477449, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 261.98112544
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:45.477"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "BTC_USD", 
        "sfd_range": 0.0, 
        "tick_id": 18513, 
        "ticker": {
            "LTP": 10885.9, 
            "best_ask": 10890.1, 
            "best_ask_size": 0.01, 
            "best_bid": 10886.93, 
            "best_bid_size": 0.01, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 141.78327932, 
            "total_bid_depth": 121.44059467, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 288.3632458
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:44.41"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "BTC_EUR", 
        "sfd_range": 0.0, 
        "tick_id": 27372, 
        "ticker": {
            "LTP": 8800.0, 
            "best_ask": 8868.3, 
            "best_ask_size": 0.182, 
            "best_bid": 8710.03, 
            "best_bid_size": 0.150751, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 6.27462158, 
            "total_bid_depth": 5.4175135, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 5.9903463
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:44.223"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "BTCJPY23FEB2018", 
        "sfd_range": 0.0, 
        "tick_id": 192329, 
        "ticker": {
            "LTP": 1176040.0, 
            "best_ask": 1176040.0, 
            "best_ask_size": 0.008, 
            "best_bid": 1173000.0, 
            "best_bid_size": 0.098, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 283.685, 
            "total_bid_depth": 198.84, 
            "trade_initiated_side": null, 
            "traded_vol": 0.002, 
            "trading_state": "OPEN", 
            "volume": 226.86385613
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:44.62"
    }, 
    {
        "board": null, 
        "price_disparity": 0.0, 
        "product_code": "BTCJPY02MAR2018", 
        "sfd_range": 0.0, 
        "tick_id": 173769, 
        "ticker": {
            "LTP": 1173000.0, 
            "best_ask": 1175500.0, 
            "best_ask_size": 0.1, 
            "best_bid": 1173000.0, 
            "best_bid_size": 0.0947, 
            "health": null, 
            "market_ask_volume": 0.0, 
            "market_bid_volume": 0.0, 
            "total_ask_depth": 176.405, 
            "total_bid_depth": 89.6667, 
            "trade_initiated_side": null, 
            "traded_vol": 0.0, 
            "trading_state": "OPEN", 
            "volume": 351.09562106
        }, 
        "ticker_type": "UPDATE", 
        "timestamp": "2018-02-19T13:32:43.54"
    }
]
```

## サーキットブレイカー
```
https://lightning.bitflyer.jp/api/trade/getCircuitBreakInfo?productCode=FX_BTC_JPY&v=1
```
```JSON
{
    "data": {
        "lower_limit": 1040400.0, 
        "upper_limit": 1560600.0
    }, 
    "error_message": null, 
    "status": 0
}
```
## 各通貨の価格
```
https://lightning.bitflyer.jp/api/trade/getTickerLivePriceList?account_id=BF**-****-****-**&lang=ja&v=1
```
```JSON
{
    "data": [
        {
            "price": 1175090.0, 
            "price24Ago": 1158330.0, 
            "product_code": "BTC_JPY"
        }, 
        {
            "price": 1302600.0, 
            "price24Ago": 1310002.0, 
            "product_code": "FX_BTC_JPY"
        }, 
        {
            "price": 104517.0, 
            "price24Ago": 103942.0, 
            "product_code": "ETH_JPY"
        }, 
        {
            "price": 3878.0, 
            "price24Ago": 3568.0, 
            "product_code": "ETC_JPY"
        }, 
        {
            "price": 24835.0, 
            "price24Ago": 24366.0, 
            "product_code": "LTC_JPY"
        }, 
        {
            "price": 170333.0, 
            "price24Ago": 170366.0, 
            "product_code": "BCH_JPY"
        }, 
        {
            "price": 679.0, 
            "price24Ago": 662.0, 
            "product_code": "MONA_JPY"
        }, 
        {
            "price": 3395.0, 
            "price24Ago": 3562.0, 
            "product_code": "LSK_JPY"
        }
    ], 
    "error_message": null, 
    "status": 0
}
```
## BTC-FXの状況
```
https://lightning.bitflyer.jp/api/trade/derivativeinfo?product_code=FX_BTC_JPY&account_id=BF**-****-****-**&lang=ja&v=1
```
```JSON
{
    "data": {
        "close_time": "9999-12-31T00:00:00", 
        "maturity_time": "9999-12-31T00:00:00", 
        "product_code": "FX_BTC_JPY", 
        "sq_calculated": false, 
        "sq_text": "SQを待っています"
    }, 
    "error_message": null, 
    "status": 0
}
```

## 先物の状況
```
https://lightning.bitflyer.jp/api/trade/derivativeproducts?includeClosed=false&account_id=BF**-****-****-**&lang=ja&v=1
```
```JSON
[
    {
        "display_product_code": "BTC/JPY-23FEB2018", 
        "ltp": 1173000.0, 
        "maturity_date": "2018-02-23T02:00:00", 
        "product_code": "BTCJPY23FEB2018", 
        "yesterdayClose": 1156500.0
    }, 
    {
        "display_product_code": "BTC/JPY-02MAR2018", 
        "ltp": 1175000.0, 
        "maturity_date": "2018-03-02T02:00:00", 
        "product_code": "BTCJPY02MAR2018", 
        "yesterdayClose": 1155580.0
    }
]
```

## チャットのいいねの情報
```
https://lightning.bitflyer.jp/api/trade/getchatreactions?count=25&v=1
```

```JSON
[
    {
        "id": 12777345, 
        "reactions": {
            "like": 1
        }
    }, 
    {
        "id": 12777298, 
        "reactions": {
            "like": 1
        }
    }, 
    {
        "id": 12777292, 
        "reactions": {
            "like": 1
        }
    }
]
```

## ティッカー情報
```
https://lightning.bitflyer.jp/api/trade/ticker?product_code=FX_BTC_JPY&offset_seconds=300&v=1
```
```JSON
{
    "board": null, 
    "price_disparity": 0.0, 
    "product_code": "FX_BTC_JPY", 
    "sfd_range": 0.0, 
    "tick_id": 9191093, 
    "ticker": {
        "LTP": 1300503.0, 
        "best_ask": 1300503.0, 
        "best_ask_size": 0.269, 
        "best_bid": 1300300.0, 
        "best_bid_size": 2.5, 
        "health": null, 
        "market_ask_volume": 0.0, 
        "market_bid_volume": 0.0, 
        "total_ask_depth": 7189.15069458, 
        "total_bid_depth": 7676.85224735, 
        "trade_initiated_side": null, 
        "traded_vol": 0.0, 
        "trading_state": "OPEN", 
        "volume": 218089.43501179
    }, 
    "ticker_type": "UPDATE", 
    "timestamp": "2018-02-19T13:34:33.727"
}
```
## 各通貨の価格
```
https://lightning.bitflyer.jp/api/market/prices?account_id=BF**-****-****-**&lang=ja&v=1
```
```JSON
{
    "data": [
        {
            "main_currency": "BTC", 
            "product_code": "BTC_JPY", 
            "rate": 1175239.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "BTC", 
            "product_code": "FX_BTC_JPY", 
            "rate": 1304028.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "ETH", 
            "product_code": "ETH_BTC", 
            "rate": 0.08635, 
            "sub_currency": "BTC"
        }, 
        {
            "main_currency": "BCH", 
            "product_code": "BCH_BTC", 
            "rate": 0.1395, 
            "sub_currency": "BTC"
        }, 
        {
            "main_currency": "BTC", 
            "product_code": "BTC_USD", 
            "rate": 10915.2, 
            "sub_currency": "USD"
        }, 
        {
            "main_currency": "BTC", 
            "product_code": "BTC_EUR", 
            "rate": 8886.34, 
            "sub_currency": "EUR"
        }, 
        {
            "main_currency": "BTC", 
            "product_code": "BTCJPY23FEB2018", 
            "rate": 1176730.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "BTC", 
            "product_code": "BTCJPY02MAR2018", 
            "rate": 1173000.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "ETH", 
            "product_code": "ETH_JPY", 
            "rate": 101481.88765, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "ETC", 
            "product_code": "ETC_JPY", 
            "rate": 3851.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "LTC", 
            "product_code": "LTC_JPY", 
            "rate": 24919.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "BCH", 
            "product_code": "BCH_JPY", 
            "rate": 170387.0, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "MONA", 
            "product_code": "MONA_JPY", 
            "rate": 677.341, 
            "sub_currency": "JPY"
        }, 
        {
            "main_currency": "LSK", 
            "product_code": "LSK_JPY", 
            "rate": 3419.0, 
            "sub_currency": "JPY"
        }
    ], 
    "error_message": null, 
    "status": 0
}
```

## 自分の指値
```
https://lightning.bitflyer.jp/api/trade/getMyBoardOrders
```
```JSON
[
    {
        "OrderStateForGUI": null, 
        "account_id": "BF**-****-****-**", 
        "average_price": 0.0, 
        "cancel_size": 0.0, 
        "executed_size": 0.0, 
        "expire_date": "0001-01-01T00:00:00", 
        "max_commission": 0.0, 
        "order_date": "2018-02-19T13:41:29", 
        "order_events": null, 
        "order_id": "JFX20180219-134129-978608F", 
        "order_ref_id": "JRF20180219-224128-872177", 
        "order_state": null, 
        "order_type": "LIMIT", 
        "outstanding_size": 0.002, 
        "parent_order_id": "", 
        "price": 1454545.0, 
        "product_code": "FX_BTC_JPY", 
        "reason": null, 
        "side": "SELL", 
        "size": 0.002, 
        "time_in_force": null, 
        "total_commission": 0.0
    }
]
```
### Request
```JSON
{
    "account_id": "BF**-****-****-**", 
    "lang": "ja", 
    "product_code": "FX_BTC_JPY"
}
```

## 自分の証拠金の状況
```
https://lightning.bitflyer.jp/api/trade/getmyCollateral
```
```JSON
{
    "data": {
        "average_price": 1300534.0, 
        "collateral": 19491.0, 
        "collaterals": [
            {
                "amount": 19491.0, 
                "currency_code": "JPY", 
                "rate": 1.0
            }, 
            {
                "amount": 0.0, 
                "currency_code": "BTC", 
                "rate": 938474.4
            }
        ], 
        "eval_collateral": 19476.678, 
        "filter_product_code": "FX_BTC_JPY", 
        "keep_rate": 112.31931268232896, 
        "lc_price": -8401614.866666667, 
        "leverage": 15.0, 
        "losscut_rate": 0.5, 
        "margin_call_rate": 0.8, 
        "margin_status": {
            "CollateralEvaluationJpy": 19476.678, 
            "CollateralJpy": 19491.0, 
            "Collaterals": [
                {
                    "amount": 19491.0, 
                    "currency_code": "JPY", 
                    "rate": 1.0
                }, 
                {
                    "amount": 0.0, 
                    "currency_code": "BTC", 
                    "rate": 938474.4
                }
            ], 
            "Details": {
                "BTCJPY02MAR2018": {
                    "LTP": 1173000.0, 
                    "OpenPositionPnl": 0.0, 
                    "OpenSFD": 0.0, 
                    "PositionAmount": 0.0, 
                    "RequiredCollateralJpyForOrders": 0.0, 
                    "RequiredCollateralJpyForPositions": 0.0
                }, 
                "BTCJPY23FEB2018": {
                    "LTP": 1170100.0, 
                    "OpenPositionPnl": 0.0, 
                    "OpenSFD": 0.0, 
                    "PositionAmount": 0.0, 
                    "RequiredCollateralJpyForOrders": 0.0, 
                    "RequiredCollateralJpyForPositions": 0.0
                }, 
                "FX_BTC_JPY": {
                    "LTP": 1300373.0, 
                    "OpenPositionPnl": -14.322, 
                    "OpenSFD": -14.0, 
                    "PositionAmount": 0.002, 
                    "RequiredCollateralJpyForOrders": 0.0, 
                    "RequiredCollateralJpyForPositions": 173.40453333333335
                }
            }, 
            "MarginRatio": 112.31931268232896, 
            "OpenPositionPnl": -14.322, 
            "RequiredCollateralJpy": 173.40453333333335, 
            "RequiredCollateralJpyForOrders": 0.0, 
            "RequiredCollateralJpyForPositions": 173.40453333333335
        }, 
        "mc_price": -8375604.1866666665, 
        "open_position_pnl": -14.322, 
        "position_amount": 0.002, 
        "position_side": "BUY", 
        "positions": [
            {
                "commission": 0.0, 
                "fx_position_id": "FXP20180219-133758-718199", 
                "leverage": 15.0, 
                "ltp": 1300373.0, 
                "net_proceeds": 1300.618, 
                "open_date": "2018-02-19T13:37:58.98", 
                "pnl": -7.245, 
                "price": 1300618.0, 
                "product_code": "FX_BTC_JPY", 
                "require_collateral": 86.70786666666666, 
                "sfd": -0.005, 
                "side": "BUY", 
                "size": 0.001, 
                "swap_point_accumulate": 0.0
            }, 
            {
                "commission": 0.0, 
                "fx_position_id": "FXP20180219-133800-718331", 
                "leverage": 15.0, 
                "ltp": 1300373.0, 
                "net_proceeds": 1300.45, 
                "open_date": "2018-02-19T13:38:00.263", 
                "pnl": -7.077, 
                "price": 1300450.0, 
                "product_code": "FX_BTC_JPY", 
                "require_collateral": 86.69666666666667, 
                "sfd": -0.005, 
                "side": "BUY", 
                "size": 0.001, 
                "swap_point_accumulate": 0.0
            }
        ], 
        "require_collateral": 173.40453333333335, 
        "require_collateral_for_executed": 173.40453333333335, 
        "require_collateral_for_order": 0.0, 
        "total_fee": 0.0, 
        "total_sfd": -14.0, 
        "total_swap": 0.0, 
        "withdrawable_collateral": 19303.273466666666
    }, 
    "error_message": null, 
    "status": 0
}
```
### Request
```JSON
{
    "account_id": "BF**-****-****-**", 
    "lang": "ja", 
    "product_code": "FX_BTC_JPY"
}
```

## 自分の資産
```
https://lightning.bitflyer.jp/api/trade/inventories
```

```JSON
{
    "data": {
        "BCH": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "BTC": {
            "amount": 8.09e-06, 
            "available": 8.09e-06, 
            "reserved": 0.0
        }, 
        "ETC": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "ETH": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "EUR": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "JPY": {
            "amount": 200.0, 
            "available": 200.0, 
            "reserved": 0.0
        }, 
        "LSK": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "LTC": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "MONA": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }, 
        "USD": {
            "amount": 0.0, 
            "available": 0.0, 
            "reserved": 0.0
        }
    }, 
    "error_message": null, 
    "status": 0
}
```
### Request
```JSON
{
    "account_id": "BF**-****-****-**", 
    "lang": "ja"
}
```

## 自分の手数料
```
https://lightning.bitflyer.jp/api/trade/getMyCommission
```

```
{
    "data": {
        "commission_base": 0.0, 
        "commission_rate": 0.0, 
        "type": "FREE"
    }, 
    "error_message": null, 
    "status": 0
}
```
### Request
```
{
    "account_id": "BF**-****-****-**", 
    "lang": "ja", 
    "product_code": "FX_BTC_JPY"
}
```


## Ping(?)
```
https://lightning.bitflyer.jp/signalr/ping?account_id=BF**-****-****-**&token=*******************&products=FX_BTC_JPY%2Cheartbeat&_=1519045562330
```

## エラー追跡(?)
```
https://dc.services.visualstudio.com/v2/track
```

## ニュース(?)
```
https://lightning.bitflyer.jp/api/trade/getnews
```