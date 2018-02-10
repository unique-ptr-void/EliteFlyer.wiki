# エリートフライヤーの使い方

## ダウンロード
[ここ](https://note.mu/unique_ptr/n/n891e5e2677b2)で利用規約に同意した上でダウンロードしてください。

## 準備
1. "Microsoft .NET Framework 4.6.2.exe"をインストールしてください。 
2. "BitFlyerApi.txt"ファイルの1行目にbitFlyerのAPI-Key、2行目にAPI-Secretを入力してください。

## ロジック作成
Tradeタブでは取り引きをする処理を記入します。
```C#
public class TradeInfo
{
    public AssetRecord Asset { get; set; }
    public DateTime Date { get; set; }
    public List<Ticker> Tickers { get; set; }
    public BoardState BoardState { get; set; }
}
```
