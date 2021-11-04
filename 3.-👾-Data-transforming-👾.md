# Wat is data transforming?
Data transforming is het gebruik van het om zetten van ruwe data in data die voor jou applicatie van toepassing is. Het heeft namelijk weinig zin om data te bewaren die je eigenlijk niet nodig hebt. Dit maakt de code en de data onoverzichtelijk. Daarom kan je het beste de data opschonen en veranderingen in de data doorvoeren.

# Kucoin data transformeren
Alleereerst wil ik uit het object alleen de data terug dat ik ga gebruiken. Hiervoor geef ik het object van de fetch door in deze functie. Deze functie maakt een nieuw object en zet alleen de data terug die in de array staat.

```js
const cleanKucoinObj = (RAW_KUCOIN_OBJ) => {
    let o = {}
    let order = ['last', 'changePrice', 'changeRate', 'buy',
    'sell', 'low', 'high', 'vol', 'volValue' , 'averagePrice']
    for (let i=0; i < order.length; i++) o[order[i]] = obj[order[i]]
    return o
}
```

Nu ik alleen de data terug heb die ik nodig heb, ga ik de values binnen het object aanpassen. Dit doe ik met verschillende functies die allemaal meerdere malen gebruikt kunnen worden. Bijvoorbeeld functie 'setDollar' gebruik ik meerdere malen. Er zitten ook functies tussen die iets specifieker is aan de data als 'changeRate' die de data omzet in een percentage.

```js
const cleanKucoinValues = (obj) => {
    obj.last = setDollar(obj.last)
    obj.changePrice = priceChange(obj.changePrice)
    obj.changeRate = changeRate(obj.changeRate)
    obj.buy = setDollar(obj.buy)
    obj.sell = setDollar(obj.sell)
    obj.low = setDollar(obj.low)
    obj.high = setDollar(obj.high)
    obj.vol = toThousand(obj.vol)
    obj.volValue = setDollar(setCommas(obj.volValue))
    obj.averagePrice = setDollar(obj.averagePrice)
    obj.color = getColor(obj.changeRate)
    return obj
}

//Zet dollar teken voor string
const setDollar = (n) => {
    return '$' + n.toString()
}

// Bekijkt of de value een '-' bevat zo niet voeg '+'  en verander value naar percentage
const changeRate = (n) => {
    return n.includes('-') == true ? (n * 100).toString().slice(0, 5) + '%' : '+' + (n * 100).toString().slice(0, 5)  + '%'
}

```

# Wazirx data transformeren
Hetzelfde als bij Kucoin wil ik alleen de data waarmee ik wat ga  doen. 

```js
//schoon Wazirx data op
const cleanWazirxObj = (arr, prices) => {

    //set welke data ik terug wil krijgen
    let order = ['price', 'volume', 'created_at']
    let ar = []

    //ga values in objecten in de array langs en geef alleen de data terug uit 'order'
    for (let i=0; i < arr.length; i++) {
        let o = {}
        for (let j=0; j < order.length; j++) {

            //schoon de datum/tijd data op
            if(order[j] == 'created_at') {
                o[order[j]] = cleanUpTimeData(arr[i][order[j]])

            //als order bij 'price' is bereken dan een nieuwe value aan de hand van functie
            } else if(order[j] == 'price') {
                o['pricePerc'] = calcPercentage(prices.maxprice, prices.minprice, arr[i][order[j]], 1.5, 0.99, 10)
                o[order[j]] = arr[i][order[j]]
            } else {
                o[order[j]] = arr[i][order[j]]
            }
        }

        //construeer de array opnieuw met de nieuwe objecten
        ar.push(o)
    }
    return ar.reverse()
}
```

Voor de data van Wazirx moest ik een aantal dingen berekenen zoals hoe hoog de stafen in een de chart moeten zijn.

```js
//berekent hoelang de staven in de staaf grafiek moeten zijn
const calcPercentage = (maxPrice, minPrice, currentPrice ,roof, cutOff, multi) => {

    //complexe wiskundige berekeningen :p
    let priceCutOff = currentPrice - (minPrice * cutOff)
    let pricePerc = priceCutOff / (maxPrice * roof) * 100
    return pricePerc * multi
  }

```

Hiervoor had ik data nodig van max min values. Deze kan ik ophalen van deze functie.

```js

//berekent max en min values uit een object
const getMaxMinValues = (obj, key) => {
    let array = []
    let o = {}
    
    //zet values om in een array
    for(var i=obj.length-1; i>=0; i--) array.push(obj[i][key])

    //maak weer object
    o['min' + key] = Math.min(...array)
    o['max' + key] = Math.max(...array)
    return o
  }
```