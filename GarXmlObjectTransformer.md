```js
const ox = new GarXmlObjectTransformer ({
  filter: r => r.get ('ISACTUAL') === '1',
     map: r => {r.set ('ADDRESS', ...) ...; return r},
})

inputStream.pipe (new XMLLexer ()).pipe (ox)
```

Опции:
|Имя|Тип||Описание|
|-|-|-|
|filter|Map => Boolean||Если эта функция определена, она вызывается для каждой записи и на выход поступают только те из них, для которых функция вернёт значение, [приводимое](https://262.ecma-international.org/12.0/#sec-toboolean) к `true`|
|map|Map => any|Если эта функция определена, то каждая исходная запись заменяется на результат её вызова|