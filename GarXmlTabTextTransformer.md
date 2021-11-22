Этот вспомогательный объект используется в реализации [`GarXmlZip.createReadStream`](https://github.com/do-/node-ru-nalog-fias-gar/wiki#createreadstream).

Он представляет из себя [преобразователь](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform), у которого:
* на входе объектный поток записей, извлечённых из XML;
  * в виде объектов типа [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
* на выходе - поток текста, состоящего из строк с разделитетем `\t`, оканчивающихся на `\n`.

```js
const tx = new GarXmlTabTextTransformer ({
  join: ['OBJECTGUID', 'ADDRESS'],
})

objectModeSream.pipe (tx)
```

Опции:
|Имя|Тип|Описание|
|-|-|-|
|join|Array|Массив имён полей, из которых требуется формировать текстовую таблицу|