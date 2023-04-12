# Welcome

## Prerequisite

### Generate API KEY from MKTMesh website
http://122.8.148.106/main/stock/

1. Login with Facebook
2. Menu SETTING->API->GENERATE API KEY

### Prepare Python library.

```shell
# Realtime AMPQ client for Python
pip install pika

# Math and calculation library
pip install numpy
pip install pandas
pip install matplotlib
pip install mpl_finance
pip install backtrader
pip install backtrader[plotting]
pip install requests

# Scheduler
# ref https://github.com/ahawker/crython
pip install crython

```
## MKTMesh API

- [Historical Market Tick Data](api-data-tick.md)
- [Historical Market Candle stick Data](api-data-candlestick.md)
- [Place Order](api-placeorder.md)
- [Cancel Order](api-cancelorder.md)
- [Order Information](api-orderinfo.md)
- [Account Information](api-accountinfo.md)
- [Portfolio Information](api-portfolioinfo.md)
- [Bid/Offer](api-bidoffer.md)
- [Symbol Info](api-symbolinfo.md)
- [Realtime Market Data Example](https://github.com/erdtch/mktmesh-python-api/tree/main/realtime)

You can check out the example source code here.

Have fun!