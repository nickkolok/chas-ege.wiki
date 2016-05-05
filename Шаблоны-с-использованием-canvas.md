Такие шаблоны можно создавать [в оболочке отладки](https://www.math.vsu.ru/chas-ege-testing/sh/otladka.html) на языке javascript.
Кнопка `Составить задание` находится под полем ввода, рекомендуется `Включить редактор АСЕ` для подсветки кода.

Примеры шаблонов с использованием `canvas`:

+ [zdn/mat2014/B10/11.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B10/11.js) (слегка прокомментирован)

+ [zdn/mat2014/B10/12.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B10/12.js)

+ [zdn/mat2014/B3/1.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B3/1.js) (приводится здесь исключительно для полноты картины, сейчас для графиков используется jqPlot)

+ [zdn/mat2014/B3/6.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B3/6.js) (почти ничем не отличается от предыдущего)

+ [zdn/mat2014/B5/3.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B5/3.js) (рисование на "клетчатой бумаге")

+ [zdn/mat2014/B5/4.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B5/4.js) (рисование на "клетчатой бумаге", похож на предыдущий)

+ [zdn/mat2014/B5/7.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B5/7.js) (рисование на "клетчатой бумаге", **очень рекомендуется к изучению**)

+ [zdn/mat2014/B8/1.js](https://github.com/nickkolok/chas-ege/blob/devel/zdn/mat2014/B8/1.js) (рисование на "клетчатой бумаге", **очень рекомендуется к изучению**)

Краткий смысл происходящего:

1. Генерируются - с применением библиотек тренажёра либо ручками - вопрос создаваемой задачи, ответ на неё и все данные, необходимые для отрисовки.

2. Создаётся функция (условно назовём её `paint`, хотя название может быть произвольным), которая принимает один параметр - контекст рисования `ct`.
Все пляски с бубном по добыче контекста берёт на себя движок.
В функции `paint` можно обращаться ко всем переменным, объявленным в родительском замыкании, т. е. выше неё.

3. Вызывается `chas2.task.setTask({})`.
Обязательные свойства объекта-параметра - очевидно, текст задания и правильный ответ.

4. Вызывается модификатор задания `chas2.task.modifiers.addCanvasIllustration({})`.
Единственное обязательное свойство объекта-параметра - `paint`, функция отрисовки.
У нас она так и называется.
Можно передать и размеры вставляемого `canvas` через свойства `width` и `height`.

Пример: 
```
chas2.task.modifiers.addCanvasIllustration({
    width: 480,
    height: 480,
    paint: paint,
});
```
