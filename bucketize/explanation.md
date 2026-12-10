Итак, мои рассуждения на примере вот такого массива:

```javascript
const imagineArray = [1, 4, 1, 1, 6, 4, 7, 1];
```

Что я делаю? Для начала мне бы создать массив, в который я буду класть эти числа - типа отправной точки. Этот массив представляет собой сборник маленьких массивов и `null`-ов для случаев, когда элементы не повторяются такое количество раз. Но окей, я пока создам просто массив пустых массивов, с `null` разберусь позже:

```javascript
// [[], [], [], []...]
```

Вот только надо бы разобраться, сколько там будет этих маленьких массивов. Вот в нашем случае у `imagineArray` 8 элементов. Но итоговый массив должен ещё по условию обязательно содержать элемент для индекса 0. Конечно, ни одно из чисел, которые есть в исходном массиве, не встречается ноль раз - как минимум один раз точно. Но такое условие:)

Поэтому, если в `imagineArray` 8 элементов, то в результирующем будет 8 + 1 = 9. Если 5, то 5 + 1 = 6.

Окей, значит, результирующий массив содержит `длина исходного массива + 1` элементов. Уже можно написать код для начального результирующего массива:

```javascript
function bucketize(arr) {
  /* arr = [1, 4, 1, 1, 6, 4, 7, 1]; -> Представляем, что решаем задачу именно для такого массива, будто именно он передан в функцию в качестве аргумента

  Далее создадим наш массив массивов, в котором будет столько же элементов, сколько и в arr, плюс 1 (в нашем случае 8 + 1 = 9)
  Это можно сделать несколькими способами. Например, вот так:

  const result = Array.from({ length: arr.length + 1 }, () => []); -> самый, я думаю, красивый способ

  const result = arr.map(() => []);
  result.push([]);  -> этот использовал я в своём изначальном решении: создаём новый массив на основе arr, где вместо каждого элемента будет отдельный [], и потом подпушиваем ещё один, чтоб не потерять единицу

  const result = [];

  for (let i = 0; i <= arr.length; i++) {
    result.push([]);
  } -> старая школа:)

  Используем первый вариант:
  */
  const result = Array.from({ length: arr.length + 1 }, () => []);
}
```

И имеем пока:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1];
  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]
}
```

Дальше нужно складывать наши числа из `arr` в маленькие массивы в зависимости от того, сколько раз это число повторилось. Сколько раз повторилось - такой и индекс маленького массива, в который число упадёт. Итак, нам бы разобраться, какие числа мы вообще будем считать, потому что в `arr` ([1, 4, 1, 1, 6, 4, 7, 1]) сейчас числа с повторами. А мне бы видеть конкретный список: 1, 4, 6, 7.

Давай сделаем такой список - это не что иное, как массив `arr`, в котором убраны дубликаты. Для удаления дубликатов можно использовать знакомые нам методы JS - `filter()` и `indexOf()`. Оставляем только те элементы, индекс которых совпадает с индексом их первого появления в массиве:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1];
  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7] -> то, что нужно
}
```

Список чисел есть. Что я делаю дальше? Я поочерёдно беру каждое число, начиная с первого, и считаю, сколько раз оно встретилось в `arr`. Здесь ключевое - ПООЧЕРЁДНО, то есть я буду производить вычисления НА КАЖДОМ числе. То есть это явно `.forEach()`. Я пока не знаю точно, что я буду там, в коллбэке форича, делать, но точно знаю, что именно он нужен. Записываем:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1];
  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach(() => {}); // -> пока внутри коллбэка ничего
}
```

Первая итерация `forEach` по нашему массиву чисел `numbersList`: берём 1. Как мне посчитать, сколько единиц в `arr`? Давай просто `arr` очистим от всех элементов, которые НЕ 1, а длина оставшегося массива - и есть число повторений:

- `[1, 4, 1, 1, 6, 4, 7, 1]` - исходный `arr`.
- `[1, 1, 1, 1]` - «очищенный» от лишнего массив `arr`.

Всё, видим, что единица в исходном массиве была 4 раза - длина нового массива после «очистки». Сам `arr` при этом не меняется.
Окей, вот так мы узнаём количество повторений числа. Теперь как нам это перенести на коллбэк `forEach()`?

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */
  });
}
```

Разберём предложение «Давай просто `arr` очистим от всех элементов, которые НЕ 1, а длина оставшегося массива - и есть число повторений» на составляющие.
«Давай просто `arr` очистим от всех элементов, которые НЕ 1» - иными словами, отфильтруем массив `arr` так, чтобы в нём остались только единицы:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */

    const arrayOfEls = arr.filter((numberInInitialArray) => numberInInitialArray === el); // -> вот он, наш массив единичек на первой итерации
  });
}
```

И теперь осталось узнать длину этого `arrayOfEls` - это и есть число повторений:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */

    const arrayOfEls = arr.filter((numberInInitialArray) => numberInInitialArray === el); // -> вот он, наш массив единичек на первой итерации -> [1, 1, 1, 1]
    const repetitions = arrayOfEls.length; // -> в нашем примере для первой итерации это 4
  });
}
```

Теперь мы знаем, сколько раз повторился `el` - это значение лежит в `repetitions`.

Посмотрим на наш массив массивов `result` - [[], [], [], [], [], [], [], [], []].

Теперь, когда мы знаем, что 1 повторяется ровно 4 раза, нужно в пятый подмассив (индексация с нуля, помним?) запихнуть (а это, вспоминаем, `.push()`) нашу единицу: `result[4].push(1)`.

Но количество повторений у нас уже записано в `repetitions`, а сам элемент, который нужно пушнуть, - это `el`.
Получаем:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */

    const arrayOfEls = arr.filter((numberInInitialArray) => numberInInitialArray === el); // -> вот он, наш массив единичек на первой итерации -> [1, 1, 1, 1]
    const repetitions = arrayOfEls.length; // -> в нашем примере для первой итерации это 4
    result[repetitions].push(el); // -> после первой итерации result будет [[], [], [], [], [1], [], [], [], []]
  });
}
```

И так дальше будет в `forEach()` с каждым элементом - 4, 6 и 7.
После выполнения `forEach` у нас получится вот такой `result`: [[], [6, 7], [4], [], [1], [], [], [], []].

Уберу комментарии, чтоб чуть компактнее видеть код:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */

    const arrayOfEls = arr.filter((numberInInitialArray) => numberInInitialArray === el);
    const repetitions = arrayOfEls.length;
    result[repetitions].push(el);
  });

  // result = [[], [6, 7], [4], [], [1], [], [], [], []] после окончания forEach()
}
```

Ну и осталось в `result` убрать каждый пустой массив и заменить его на `null`. Здесь ключевое - ЗАМЕНИТЬ. То есть нужно создать новый массив с таким же количеством элементов, но поменять значения в зависимости от условия. А условие такое - если массив пустой, то заменяем его на `null`, если нет - оставляем элемент как есть. Это явно `.map()`.

```javascript
const answer = result.map((element) => {
  if (element.length !== 0) {
    // <- помним, что element - это маленький массив, и нам нужно знать его длину
    return element;
  }
  return null; // <- если внутри if стоит return, то else можно не писать
});
```

Чуть сократим этот `map`. Длина массива при переводе в `boolean` - `true`, если она больше нуля, и `false`, если она равна нулю. Тогда можно сделать вот так:

```javascript
const answer = result.map((element) => {
  if (element.length) {
    return element;
  }
  return null;
});
```

Можно ещё сократить, используя тернарник:

```javascript
const answer = result.map((element) => {
  return element.length ? element : null;
});
```

И ещё раз, используя неявный `return` стрелочной функции:

```javascript
const answer = result.map((element) => (element.length ? element : null));
```

И теперь конкретно в задаче:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */

    const arrayOfEls = arr.filter((numberInInitialArray) => numberInInitialArray === el);
    const repetitions = arrayOfEls.length;
    result[repetitions].push(el);
  });

  // result = [[], [6, 7], [4], [], [1], [], [], [], []] после окончания forEach()

  const answer = result.map((element) => (element.length ? element : null));
  // answer = [null, [6, 7], [4], null, [1], null, null, null, null]

  return answer; // <- это и есть наш ответ
}
```

Внутри `forEach()` можно чуть сократить запись, потому что у нас сразу же после `filter()` у полученного массива берётся `length`. Сокращаем с:

```javascript
const arrayOfEls = arr.filter((numberInInitialArray) => numberInInitialArray === el);
const repetitions = arrayOfEls.length;
```

...до вот такой записи:

```javascript
const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
```

В итоге:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
  // numbersList = [1, 4, 6, 7]

  numbersList.forEach((el) => {
    /* el = 1 на первой итерации, arr - исходный массив, в котором нужно посчитать количество числа 1 */

    const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
    result[repetitions].push(el);
  });

  // result = [[], [6, 7], [4], [], [1], [], [], [], []] после окончания forEach()

  const answer = result.map((element) => (element.length ? element : null));
  // answer = [null, [6, 7], [4], null, [1], null, null, null, null]

  return answer; // <- ответ
}
```

Можно ещё короче. У нас на отфильтрованном массиве сразу же и вызывается `forEach()`:

```javascript
const numbersList = arr.filter((elem, index, array) => array.indexOf(elem) === index);
// numbersList = [1, 4, 6, 7]

numbersList.forEach((el) => {
  const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
  result[repetitions].push(el);
});
```

И получаем:

```javascript
arr
  .filter((elem, index, array) => array.indexOf(elem) === index)
  .forEach((el) => {
    const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
    result[repetitions].push(el);
  });
```

Итоговая версия:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  arr
    .filter((elem, index, array) => array.indexOf(elem) === index)
    .forEach((el) => {
      const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
      result[repetitions].push(el);
    });

  // result = [[], [6, 7], [4], [], [1], [], [], [], []] после окончания forEach()

  const answer = result.map((element) => (element.length ? element : null));
  // answer = [null, [6, 7], [4], null, [1], null, null, null, null]

  return answer; // <- ответ
}
```

И ещё нужно не забывать, что по условию в маленьких массивах числа обязательно должны быть отсортированы от малого к большому. Сейчас они отсортированы, но это просто нам повезло:) Поэтому, когда мы в мапе подменяем или на сам маленький массив, или на `null`, нужно убедиться, что сам маленький массив отсортирован:

```javascript
const answer = result.map((element) => (element.length ? element : null));
```

`element` - это наш маленький массив, который нужно отсортировать. Для этого уже есть `sort()`. Передаём ему `(a, b) => a - b`, чтобы числа сортировались именно по числовому значению, а не как строки:

```javascript
const answer = result.map((element) => (element.length ? element.sort((a, b) => a - b) : null));
```

И итог:

```javascript
function bucketize(arr) {
  // arr = [1, 4, 1, 1, 6, 4, 7, 1]; <- вот наш исходный массив!!!

  const result = Array.from({ length: arr.length + 1 }, () => []);
  // result = [[], [], [], [], [], [], [], [], []]

  arr
    .filter((elem, index, array) => array.indexOf(elem) === index)
    .forEach((el) => {
      const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
      result[repetitions].push(el);
    });

  // result = [[], [6, 7], [4], [], [1], [], [], [], []] после окончания forEach()

  const answer = result.map((element) => (element.length ? element.sort((a, b) => a - b) : null));
  // answer = [null, [6, 7], [4], null, [1], null, null, null, null]

  return answer; // <- ответ
}
```

Убираю комментарии. И результат `map()` необязательно помещать в `answer` - можно сразу вернуть его через `return`.
И финал:

```javascript
function bucketize(arr) {
  const result = Array.from({ length: arr.length + 1 }, () => []);

  arr
    .filter((elem, index, array) => array.indexOf(elem) === index)
    .forEach((el) => {
      const repetitions = arr.filter((numberInInitialArray) => numberInInitialArray === el).length;
      result[repetitions].push(el);
    });

  return result.map((element) => (element.length ? element.sort((a, b) => a - b) : null));
}
```

😊
