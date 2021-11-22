# Как использовать

```js
const {GarXmlZip} = require ('ru-nalog-fias-gar')

const garXmlZip = new GarXmlZip ('~/gar_xml.zip')

const date = await garXmlZip.getDate () // 'YYYY-MM-DD'

const houseTypes = await getDataDictionary ('HOUSE_TYPES') //  Map {"1" => Map {"NAME" => "Владение", ...}, ...}

```