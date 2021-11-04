<img src="https://user-images.githubusercontent.com/32453774/140315729-720154f7-e62c-4655-b980-69ba260cbed5.png" width="200px">
<br>
<img src="https://cryptotips.eu/wp-content/uploads/2020/07/kucoin-review.png" width="200px">

# Endpoints
Voor dit project gebruik de data van Kucoin en Wazirx. Deze partijen hebben een beide een REST api die je kan bereiken via een endpoint. Hierbij hoef je geen authenticator te gebruiken.

Voor Kucoin is dat: ``https://api.kucoin.com/api/v1/market/stats?symbol=MARKET-SYMBOL``

en voor Wazirxis dat: ``https://api.wazirx.com/api/v2/trades?market=MARKETSYMBOL``

zoals je kan zien is de parameter voor beide api vrijwel hetzelfde. Dat betekent dat ik de data van de apis kan combineren wanneer ik dezelfde market symbol opgeef. Om te zorgen dat ik voor beide api dezelfde market terug krijg heb ik een functie geschreven.

```js
const processSymbols = (symbol, pair) => {return symbol + '-' + pair}

const marketUndash = (market) => {return market.toLowerCase().replace("-", "")}
const marketCaps = (market) => {return market.toUpperCase()}

let kucoinMarket = marketCaps(processSymbols('btc', 'usdt'))
let wazirxMarket= marketUndash (processSymbols('btc', 'usdt'))

console.log('kucoin market param:' + kucoinMarket + ', wazirx market param:' + wazirxMarket)
//log: 'kucoin market param: BTC-USDT, wazirx market param: btcusdt'
```

# De data ophalen
Voor het ophalen van de data gebruik een eigen fetch functie waarbij de dynamisch word opgehaald door de endpoint en de market door te geven.

```js
let kucoinRes = await fetchApiDataset(kucoinEndpoint, kucoinMarket)
let wazirxRes = await fetchApiDataset(wazirxEndpoint, wazirxMarket)

const fetchApiDataset = async (endpoint, market) => {
    return new Promise((resolve, reject) => {
        request( endpoint + market, {json: true}, (error, result, response) => {
            !error && result.statusCode == 200 ? resolve(response) : reject(error)
        })
    }).catch(error => error)
}

console.log(kucoinRes) //log: {RAW_DATA_OBJECT}
console.log(wazirxRes ) //log: {RAW_DATA_OBJECT}
```

[Vanaf hier begin ik met data transforming](https://github.com/Mentalyzd/functional-programming/wiki/Data-transforming)

