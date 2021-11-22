# Как использовать

```js
const {GarXmlZip} = require ('ru-nalog-fias-gar')

const garXmlZip = new GarXmlZip ('~/gar_xml.zip')

const date = await garXmlZip.getDate () // 'YYYY-MM-DD'

const houseTypes = await garXmlZip.getDataDictionary ('HOUSE_TYPES') //  Map {"1" => Map {"NAME" => "Владение", ...}, ...}

const houses = await garXmlZip.createReadStream ('HOUSES', {
  region: 77,
})

// и дальше

for await (const house of houses) if (house.get ('ISACTUAL') === '1') {
  // обработать `house`
}

// либо

houses.pipe (new Transformer (...)).pipe (destination)
```