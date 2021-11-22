Этот вспомогательный объект используется в реализации [`GarXmlZip.createReadStream`](https://github.com/do-/node-ru-nalog-fias-gar/wiki#createreadstream).

Он представляет из себя [преобразователь](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform), у которого:
* на входе поток строк, соответствующих отдельным тегам XML;
  * эти строки формирует [XMLLexer](https://github.com/do-/node-xml-toolkit/wiki/XMLLexer);
* на выходе - объекты типа [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map), соответствующие наборам атрибутов самозакрытых элементов;
  * удовлетворяющие условию `filter`;
  * преобразованные функцией, переданной в виде опции `map`.

```js
const ox = new GarXmlObjectTransformer ({
  filter: r => r.get ('ISACTUAL') === '1',
     map: r => {r.set ('ADDRESS', ...) ...; return r},
})

inputStream.pipe (new XMLLexer ()).pipe (ox)
```

Опции:
|Имя|Тип|Описание|
|-|-|-|
|filter|Map => Boolean||Если эта функция определена, она вызывается для каждой записи и на выход поступают только те из них, для которых функция вернёт значение, [приводимое](https://262.ecma-international.org/12.0/#sec-toboolean) к `true`|
|map|Map => any|Если эта функция определена, то каждая исходная запись заменяется на результат её вызова|