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
