##cell
Предлагаю такую форму определения зависимостей одних данных от других
```es6
import {cell, formula} from 'cell';

let object = {
  speed: cell(0),
  direction: cell(null)
};

object.coordinates = formula([
  object.sped,
  object.direction], 
  (speed, dir) => { /* вычисляем новые координаты в зависимости от speed и direction  */   },
  {x: 0, y: 0}); /* в конце - дефолтные координаты */

```

Что дает возможность писать декларативно:

```es6
let allowedMoves = coordinates.filter( (x, y) => { /* Чистая функция жи есть  */  } )
```


## Реактивный Иисус (Дат)

```js
var x = cell(0);
var y = cell(0);

var sum = formula([x, y], function(xVal, yVal){
   return xVal + yVal;
});

x.value; // -> 0
y.value; // -> 0
sum.value; // -> 0

x.value = 20;
y.value = 30;
sum.value; // -> 50 Ничоси! Оно само обновилося!
```

Плюс можно использовать методы массивов типа `map, filter, reduce`;

```js
var x = cell().filter(function(value){ 
  return value > 20; 
});

x.value; // -> undefined
x.value = 10; // попытка задать 10 (оно не проходит по фильтру)
x.value; // -> undefined (не обновилось)
x.value = 30;
x.value; // -> 30 (обновилось)
```