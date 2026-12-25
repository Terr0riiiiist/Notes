 **Rectangle**
--------------------------------
- width: double = 1
- height: double = 1
--------------------------------
+ Rectangle()
+ Rectangle(width: double, height: double)
+ getArea(): double
+ getPerimeter(): double


 **Stock
-------------------------------------
+ symbol: String
+ name: String
+ previousClosingPrice: double
+ currentPrice: double
-------------------------------------
+ Stock(symbol: String, name: String)
+ getChangePercent(): double



```
       Stopwatch
-------------------------
- startTime: long
- endTime: long
-------------------------
+ Stopwatch()
+ start(): void
+ stop(): void
+ getElapsedTime(): long
```



```
             RegularPolygon
--------------------------------------
- n: int
- side: double
- x: double
- y: double
--------------------------------------
+ RegularPolygon()
+ RegularPolygon(n, side)
+ RegularPolygon(n, side, x, y)
+ getN(): int
+ setN(n): void
+ getSide(): double
+ setSide(side): void
+ getX(): double
+ setX(x): void
+ getY(): double
+ setY(y): void
+ getPerimeter(): double
+ getArea(): double
```