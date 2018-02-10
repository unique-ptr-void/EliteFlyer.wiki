# エリートフライヤーの使い方

## ダウンロード
[ここ](https://note.mu/unique_ptr/n/n891e5e2677b2)で利用規約に同意した上でダウンロードしてください。

## 準備
1. "Microsoft .NET Framework 4.6.2.exe"をインストールしてください。 
2. "BitFlyerApi.txt"ファイルの1行目にbitFlyerのAPI-Key、2行目にAPI-Secretを入力してください。

## ロジック作成
クラスはそれぞれ以下のように定義されています。
```C#
lass TradeInfo
{
    public AssetRecord Asset;
    public DateTime;
    public List<Ticker> Tickers;
    public BoardState BoardState;
}

struct AssetRecord
{
    public DateTime Timestamp;
    public double Position;
    public double Profit;
    public double TotalBuySize;
    public double TotalSellSize;
    public double TotalBuyPrice;
    public double TotalSellPrice;
}

class BoardState
{
    public string Health;
    public string State;
}

class Ticker
{
    public DateTime Timestamp;
    public int Id;
    public double Price;
    public double Size;
    public string BuyOrderAcceptanceId;
    public string SellOrderAcceptanceId;
    public bool SideBool;
}

class ChartData
{
    public void AddArea(double Height);
    public void AddPointSeries(string Title, Color Color, Shape Shape, int YAxisIndex, MarkerType? Type);
    public void AddLineSeries(string Title, Color Color, int YAxisIndex, LineType? Type);
    public void AddLineValue(string SeriesTitle, DateTime Date, double Value);
    public void AddPointValue(string SeriesTitle, DateTime Date, double Value);
}
```

```

### Initialize
Initializeタブでは、初期化処理を記入します。
以下の変数が使用できます
```C#
ChartData Chart;
```

### Trade
Tradeタブでは取り引きをする処理を記入します。
以下の変数が使用できます。
```C#
TradeInfo Info;
ChartData Chart;
```