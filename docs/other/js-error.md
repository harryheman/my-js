---
sidebar_position: 1.1
title: Ваш JavaScript Error вас обманывает
description: Ваш JavaScript Error вас обманывает
---

# Ваш JavaScript Error вас обманывает

> [Источник](https://blog.gaborkoos.com/posts/2026-11-12-Your-JS-Error-Is-Lying-to-You/)

__TLDR__

- Вызов `JSON.stringify(err)` возвращает `{}`, поскольку `message` и `cause` являются неперечислимыми (non-enumerable) свойствами. `Object.keys`, раскрытие (spread), `Object.assign` также пропускают их. И то, что попадает в блок `catch`, далеко не всегда является объектом `Error`.
- Трассировка стека (stack trace) не является частью спецификации JavaScript. В движке V8 записывается место создания ошибки, а не место ее выброса (throw); по умолчанию, запись останавливается на 10 кадрах (frames), и любой код может его перезаписать.
- Если обернуть ошибку без передачи `{ cause }`, оригинальная ошибка будет потеряна. При ее передаче все равно нужно идти по цепочке (chain), и цепочка может быть цикличной (cyclic).
- `AggregateError` и `SuppressedError` могут содержать несколько ошибок, поэтому ошибка может быть деревом (tree), а не одной цепочкой.
- Node.js, Deno, Bun, Chrome, Firefox и WebKit реализуют спецификацию одинаково. Они различаются форматом и глубиной стека, дополнительными свойствами и сообщениями об ошибках.
- `structuredClone`, `postMessage`, потоки работников (worker threads) и дочерние процессы (child processes) IPC сохраняют разные части ошибок. Ни один из них не сохраняет оригинальный объект.
- Вашим клиентам HTTP не нужны трассировки стеков. Отправляйте им небольшие сообщения о проблеме, как определено в RFC 9457, а подробности записывайте в свои журналы (logs).
- В Pino и Winston отчет (log) зависит он используемого ключа и способа передачи ошибки. Если это сделать неправильно, сообщение и стек будут потеряны. Winston может даже возвращать только `{"level":"error"}`.
- Что делать: всегда передавайте `cause` при оборачивании ошибки, принимайте решения о повторах (retry) и восстановлении (restore) на основе кода ошибки, формируйте записи журналов с помощью функций, которыми вы управляете. Они должны переходить по каждой ссылке между ошибками, записывать только указанные поля и останавливаться на определенной глубине.

__Содержание__

- [Ошибка, которую вы видите, - это не ошибка, которая возникла](#ошибка-которую-вы-видите---это-не-ошибка-которая-возникла)
  - [Свойства, которые существуют, но не перечислимы](#свойства-которые-существуют-но-не-перечислимы)
  - [Выбрасываемые значения не всегда являются ошибками](#выбрасываемые-значения-не-всегда-являются-ошибками)
  - [Кастомный класс ошибки](#кастомный-класс-ошибки)
- [Трассировка стека - это не вся история](#трассировка-стека---это-не-вся-история)
  - [Начало стека](#начало-стека)
  - [Спецификация не определяет стек](#спецификация-не-определяет-стек)
  - [Асинхронные кадры восстанавливаются](#асинхронные-кадры-восстанавливаются)
  - [Стек может меняться](#стек-может-меняться)
- [Оригинальная ошибка хранится в причине (cause)](#оригинальная-ошибка-хранится-в-причине-cause)
  - [Оборачивание приводит к потере информации](#оборачивание-приводит-к-потере-информации)
  - [Сохранение оригинальной ошибки](#сохранение-оригинальной-ошибки)
  - [Чтение всей цепочки](#чтение-всей-цепочки)
  - [Цепочка может быть вредоносной](#цепочка-может-быть-вредоносной)
- [Одна ошибка на самом деле может быть группой ошибок](#одна-ошибка-на-самом-деле-может-быть-группой-ошибок)
  - [Группы могут содержать группы](#группы-могут-содержать-группы)
  - [Провалы очисток](#провалы-очисток)
  - [Структура ошибки - это граф](#структура-ошибки---это-граф)
- [Одна ошибка, разные среды выполнения](#одна-ошибка-разные-среды-выполнения)
  - [Матрица тестирования](#матрица-тестирования)
  - [Скрипт](#скрипт)
  - [Анатомия одной и той же ошибки](#анатомия-одной-и-той-же-ошибки)
  - [Трассировка стека](#трассировка-стека)
  - [Проверка](#проверка)
  - [Ошибки, генерируемые хостом](#ошибки-генерируемые-хостом)
  - [Результаты сравнения](#результаты-сравнения)
- [Сериализация меняет доказательства](#сериализация-меняет-доказательства)
  - [JSON не понимает ошибок](#json-не-понимает-ошибок)
  - [Копирование объекта дает обычный объект](#копирование-объекта-дает-обычный-объект)
  - [Структурированное клонирование сохраняет больше, но не все](#структурированное-клонирование-сохраняет-больше-но-не-все)
  - [`toJSON` меняет контракт](#tojson-меняет-контракт)
  - [Явная сериализация требует принятия архитектурных решений](#явная-сериализация-требует-принятия-архитектурных-решений)
- [Изменение ошибок при пересечении границ](#изменение-ошибок-при-пересечении-границ)
  - [Что означает пересечение границ](#что-означает-пересечение-границ)
  - [Веб-воркеры](#веб-воркеры)
  - [Рабочие потоки Node.js](#рабочие-потоки-nodejs)
  - [Дочерние процессы и IPC](#дочерние-процессы-и-ipc)
  - [Границы HTTP](#границы-http)
  - [Восстановление ошибки - это не ее исправление](#восстановление-ошибки---это-не-ее-исправление)
- [Логгер может скрывать ошибки](#логгер-может-скрывать-ошибки)
  - [Ошибка и объект, содержащий ошибку, печатаются по-разному](#ошибка-и-объект-содержащий-ошибку-печатаются-по-разному)
  - [Структурированное логирование следует собственным правилам](#структурированное-логирование-следует-собственным-правилам)
  - [Форма ошибки влияет на вывод](#форма-ошибки-влияет-на-вывод)
  - [Структурированные отчеты могут быть плохими](#структурированные-отчеты-могут-быть-плохими)
  - [Больше информации не всегда лучше](#больше-информации-не-всегда-лучше)
- [Сохранение ошибки, а не только сообщения](#сохранение-ошибки-а-не-только-сообщения)
  - [Сохранение ошибки в `cause`](#сохранение-ошибки-в-cause)
  - [Отделение обработки от диагностики](#отделение-обработки-от-диагностики)
  - [Определение минимального диагностического представления](#определение-минимального-диагностического-представления)
  - [Ограничения должны быть явными](#ограничения-должны-быть-явными)
  - [Возвращение к начальному примеру](#возвращение-к-начальному-примеру)
- [Главный вывод](#главный-вывод)

После сбоя первое, что большинство из нас делает, - это открывает логи и ищет запрос, который провалился. Строка там есть, с правильным уровнем детализации, понятным сообщением и полем `err` которое должно объяснить, что произошло. Поле содержит `{}`:

```javascripton
{"level":"error","msg":"request failed","err":{}}
```

Код, в котором была сформирована эта строка, перехватил реальную ошибку, содержащую сообщение и обернутую причину (cause), и передал ее в логгер в качестве поля `err`:

```javascript
const err = new Error('Connection failed', {
  cause: new Error('ECONNREFUSED')
})

console.log(JSON.stringify({ level: 'error', msg: 'request failed', err }))
```

`JSON.stringify` записывает перечислимые (enumerable) собственные (own) свойства объекта, а в ошибке их нет. `Object.keys(err)` возвращает `[]` по той же причине. ["Ваш JSON вас обманывает"](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#json-erases-types) показывает такой же пустой результат для `Map`, `Set`, `RegExp` и `Error`. Информация в объекте есть, что показывает `Object.getOwnPropertyNames`, поскольку этот метод возвращает список имен неперечислимых (non-enumerable) свойств:

```javascript
console.log(Object.getOwnPropertyNames(err))
// [ 'stack', 'message', 'cause' ]  (V8)
// [ 'fileName', 'lineNumber', 'columnNumber', 'message', 'cause' ]  (Firefox)
```

`message` и `cause` - собственные свойства, которые являются неперечислимыми, поэтому любой код, работающий только с перечислимыми свойствами, пропускает их. `name` отсутствует в обоих списках, поскольку оно наследуется от `Error.prototype`. `stack` - это свойство, которое вообще не определяется ECMAScript, поэтому V8 выводит его как собственное свойство, а Firefox выводит вместо него `fileName`, `lineNumber` и `columnNumber`. Один и тот же код возвращает разные результаты, поскольку все, что содержит ошибка, кроме `message` и `cause`, зависит от движка.

Функция, обрабатывающая ошибку, считывает те свойства, для проверки которых она была написана. `console.log(err)` в Node.js выводит сообщение, стек и вложенную причину, поскольку ее форматтер ищет все эти свойства. `JSON.stringify` ищет перечислимые свойства и ничего не находит.

Ошибка редко остается там, где была создана. Она обрабатывается вышестоящими уровнями, копируется, отправляется в другой поток, возвращается в ответе и, наконец, записывается в журнал, причем, на каждом из этих этапов считываются одни свойства и отбрасываются другие. В этой статье рассматривается одна ошибка на пяти этапах. Она начинается с того, что содержит исходный объект `Error`, затем анализируется, что могут рассказать ее стек и цепочка причин, как движки и среды выполнения меняют картину, что сохраняется после сериализации и пересечения границ выполнения (execution boundaries), и, наконец, что записывает логгер.

## Ошибка, которую вы видите, - это не ошибка, которая возникла

В приведенном в начале статьи примере пустой JSON сводится к одному атрибуту с двумя свойствами, но объект ошибки содержит гораздо больше информации, и хранимое значение не всегда совпадает с ожидаемым.

### Свойства, которые существуют, но не перечислимы

В примере показаны свойства, принадлежащие ошибке. Их описания показывают, почему некоторые из них остаются невидимы другому коду:

```javascript
const err = new Error('Connection failed', {
  cause: new Error('ECONNREFUSED')
})

Object.getOwnPropertyDescriptor(err, 'message')
// { value: 'Connection failed', writable: true, enumerable: false, configurable: true }

Object.getOwnPropertyDescriptor(err, 'cause')
// { value: Error: ECONNREFUSED, writable: true, enumerable: false, configurable: true }

Object.getOwnPropertyDescriptor(err, 'stack')
// { get: [Function], set: [Function], enumerable: false, configurable: true }  (Node.js 24.2.0)
```

`enumerable: false` в `message` и `cause` - то, что приводит к пустому JSON. `Error` добавляет оба свойства к новому объекту как неперечислимые при их передаче. Если не передать сообщение, ошибка не будет содержать `message`:

```javascript
const bare = new Error()

Object.hasOwn(bare, 'message') // false
bare.message                   // '' (унаследовано от `Error.prototype`)
```

`stack` - это аксессор с геттером и сеттером, а не простое значение. Спецификация не определяет его, его форма (shape) определяется V8 в Node.js 24.2.0, другие среды выполнения показывают другие свойства для той же ошибки.

### Выбрасываемые значения не всегда являются ошибками

JavaScript позволяет выбрасывать (throw) любое значение, и блок `catch` получает ровно то, что выброшено:

```javascript
for (const value of [new Error('failed'), 'failed', null, { message: 'failed', code: 'E_FAIL' }]) {
  try {
    throw value
  } catch (caught) {
    console.log(typeof caught, caught instanceof Error, caught?.message)
  }
}
// object true failed
// string false undefined
// object false undefined
// object false failed
```

Последний случай особенно странный. Обычный объект содержит свойство `message` и читается как ошибка, но `instanceof Error` отклоняет его. Для `null` обращение к `caught.message` выбросит `TypeError` в обработчике. Поэтому TypeScript типизирует перехваченную переменную как `unknown` при значении `strict` в настройке `useUnknownInCatchVariables`, поэтому `err.message` требует проверки перед использованием.

`instanceof Error` имеет еще одну слабость. В каждом пространстве (realm) JS есть свой собственный конструктор `Error`, и ошибка из другого пространства наследуется от прототипа этого пространства:

```javascript
import vm from 'node:vm'

const foreign = vm.runInNewContext('new Error("x")')

console.log(foreign instanceof Error)                      // false
console.log(Object.prototype.toString.call(foreign))       // [object Error]
console.log(Error.isError(foreign))                        // true
```

iframe также создает отдельное пространство. `Error.isError` доступен в Node 24.2.0 и распознает чужие ошибки, а `instanceof` - нет.

### Кастомный класс ошибки

Подкласс добавляет собственные свойства поверх встроенных:

```javascript
class DatabaseError extends Error {
  constructor(query, cause) {
    super('Database query failed', { cause })
    this.name = 'DatabaseError'
    this.query = query
    this.code = 'DB_FAILED'
  }
}

const dbErr = new DatabaseError('SELECT 1', new Error('ECONNREFUSED'))

Object.keys(dbErr)
// [ 'name', 'query', 'code' ]

Object.getOwnPropertyNames(dbErr)
// [ 'stack', 'message', 'cause', 'name', 'query', 'code' ]

JSON.stringify(dbErr)
// {"name":"DatabaseError","query":"SELECT 1","code":"DB_FAILED"}
```

Присвоение (assigning) в конструкторе создает обычные перечислимые свойства, поэтому JSON теперь содержит `name`, `query` и `code`, но по-прежнему пропускает `message` и `cause`. ["Ваш JSON вас обманывает"](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#some-objects-simply-cannot-make-the-trip) описывает такое же разделение для экземпляров класса: присвоенные в конструкторе поля "переживают" сериализацию, а методы прототипа и закрытые (private) поля - нет. Запись содержит поля, добавленные автором, и не содержит полей, описывающих саму ошибку. `name`, которое присваивается таким образом, также является собственным свойством, а базовый `Error` берет его из прототипа.

Класс, строка `name` и `code` - отдельные значения, которые могут не совпадать. Без присвоения в конструкторе, подкласс сохраняет унаследованное название:

```javascript
class PoolError extends Error {}

const poolErr = new PoolError('Pool exhausted')

poolErr.constructor.name // 'PoolError'
poolErr.name             // 'Error'
```

`instanceof` проверяет цепочку прототипов: код, читающий `name`, получает строку, которую любой может присвоить, а `code` существует, только если автор его добавил.

Таким образом, объект ошибки содержит больше информации, чем показывают его перечислимые свойства, и значение, попавшее в блок `catch`, далеко не всегда является `Error`. Если проверка ошибки уже зависит от того, кто ее проверяет, то трассировка стека заслуживает такого же тщательного анализа, поскольку это та часть, которой большинство разработчиков доверяют без проверки.

## Трассировка стека - это не вся история

Трассировка стека выглядит как часть ошибки, больше всего заслуживающая доверия, поскольку содержит названия функций, файлов и номера строк. Это снимок (snapshot), который движок делает в определенный момент и форматирует способом, который спецификация оставляет открытым. В этом разделе рассматривается, когда делается снимок, что говорит об этом спецификация, как в нем отображается асинхронный код и как легко его изменить.

### Начало стека

Создадим ошибку в одной функции и выбросим в другой:

```javascript
function createError() {
  return new Error('Something failed')
}

function throwLater(err) {
  throw err
}

const err = createError()

try {
  throwLater(err)
} catch (caught) {
  console.log(caught === err) // true
  console.log(caught.stack)
}
// Error: Something failed
//     at createError (file:///app.mjs:2:10)
//     at file:///app.mjs:9:13
//     ...
```

Стек показывает `createError` и вызвавшую ее строку. `throwLater` отсутствует, хотя именно там выбрасывается ошибка. V8 [формирует трассировку стека при создании ошибки](https://v8.dev/docs/stack-trace-api#basic-stack-traces), а `throw` лишь перемещает объект вверх по цепочке вызовов. Повторный выброс того же объекта ничего не меняет, поэтому ошибка, созданная во вспомогательной или фабричной функции или во время загрузки модуля, показывает это место, независимо от кода, который ее выбрасывает.

### Спецификация не определяет стек

ECMAScript определяет `message`, `name` и `cause` в разделе [объекты Error](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-error-objects) через [конструктор Error](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-error-constructor) и [InstallErrorCause](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-installerrorcause). В этом разделе не упоминается свойство `stack`. V8 описывает его как [нестандартное свойство](https://v8.dev/docs/stack-trace-api), поэтому его формат, длина (глубина) и инструменты для его изменения зависят от движка. Node.js и Chrome используют V8, поэтому примеры в этом разделе показывают поведение V8.

V8 по умолчанию сохраняет только 10 последних кадров (frames), как указано в [документации API трассировки стека](https://v8.dev/docs/stack-trace-api#basic-stack-traces). Лимит применяется при создании ошибки, кадры за его пределами никогда не записываются:

```javascript
function recurse(n) {
  return n === 0 ? new Error('deep') : recurse(n - 1)
}

console.log(recurse(30).stack.split('\n').length) // 11

Error.stackTraceLimit = 3

console.log(recurse(30).stack.split('\n').length) // 4
```

11 строк - это заголовок (header) и 10 кадров, 4 строки - заголовок и 3 кадра. `Error.stackTraceLimit` - это настройка V8, в спецификации нет ни слова о глубине стека.

`Error.captureStackTrace(target, fn)` записывает данные в стек для любого объекта, исключая `fn` и все, что она вызывает. Вот как библиотека может скрыть свое внутреннее устройство от выводимой трассировки:

```javascript
function fail() {
  const target = {}
  Error.captureStackTrace(target, fail)
  return target
}

function outer() {
  return fail()
}

console.log(outer().stack)
```

Стек `target` начинается с `outer`, вызывающей `fail`, первая строка - `Error`, поскольку обычный объект не содержит сообщения для отображения.

`Error.prepareStackTrace` идет на шаг дальше. V8 вызывает эту функцию с ошибкой и массивом структурированных мест вызова (call sites), и все, что она возвращает, становится значением `stack`:

```javascript
Error.prepareStackTrace = (error, frames) => `${frames.length} frames`

console.log(new Error('p').stack) // строка, состоящая из того, что возвращает хук
```

Любой код, устанавливающий хук, меняет формат каждой создаваемой после этого ошибки, а структурированные места вызова доступны только потому, что их предоставляет V8. Карты исходного кода (source maps) следуют тому же шаблону. Node.js возвращает позиции в сгенерированном JS до тех пор, пока не запускается с `--enable-source-maps`, чтобы стек вызовов из скомпилированного TypeScript указывал на результат сборки. Устаревшая или несоответствующая (mismatched) карта также может указывать на неправильную строку в стеке, что описывается в ["Ваш console.log вас обманывает"](https://blog.gaborkoos.com/posts/2026-06-28-Your-Console-Is-Lying-to_You/#the-line-number-can-lie-too) для трассировки стека в консоли браузера.

Ни одна из этих возможностей не является частью языка. Они работают в Node.js и Chrome, а переносимый код не может от них зависеть.

### Асинхронные кадры восстанавливаются

Вызываем цепочку `async` функций, где самая глубокая падает после `await`:

```javascript
async function loadConfig() {
  await null
  throw new Error('Config missing')
}

async function startServer() {
  await loadConfig()
}

async function main() {
  await startServer()
}

try {
  await main()
} catch (e) {
  console.log(e.stack)
}
// Error: Config missing
//     at loadConfig (file:///app.mjs:20:9)
//     at async startServer (file:///app.mjs:24:3)
//     at async main (file:///app.mjs:28:3)
//     at async file:///app.mjs:32:3
```

После `await` функция `loadConfig` возобновляется (resume) из очереди микрозадач (microtask queue), поэтому `startServer` и `main` отсутствуют в стеке вызовов. V8 восстанавливает эти кадры, следуя по цепочке промисов, ожидающих друг друга, и помечает их с помощью `async`. История восстанавливается из цепочки промисов, а не читается из стека.

Функция обратного вызова, планируемая с помощью таймера, такой цепочки не имеет:

```javascript
function loadConfigLater() {
  setTimeout(() => {
    try { parseConfig() } catch (e) { console.log(e.stack) }
  }, 0)
}

function parseConfig() {
  throw new Error('Config missing')
}

loadConfigLater()
// Error: Config missing
//     at parseConfig (file:///app.mjs:44:9)
//     at Timeout._onTimeout (file:///app.mjs:39:11)
//     at listOnTimeout (node:internal/timers:608:17)
//     at process.processTimers (node:internal/timers:543:7)
```

`loadConfigLater` планирует коллбек, но ничто не связывает эти два события, поэтому трассировка заканчивается в механизме таймера. Сохранится ли источник (origin) операции, зависит от того, как она была запланирована.

### Стек может меняться

Свойство `stack` доступно для записи. Node.js 24.2.0 формирует строку при первом чтении, поэтому строка заголовка показывает сообщение, которое имелось в этот момент:

```javascript
const a = new Error('x')

console.log(a.stack.split('\n')[0]) // Error: x

a.message = 'changed'

console.log(a.stack.split('\n')[0]) // Error: x

a.stack = 'custom'

console.log(a.stack) // custom
```

В Node.js изменение `message` перед первым чтением меняет заголовок, после первого чтения изменение `message` ни на что не влияет. Присвоение `stack` заменяет целую строку, это может сделать любой код, обрабатывающий ошибку. Кадры (frames) - это запись того, как была создана ошибка, а текст вокруг них зависит от того, когда читался стек и кто его менял после этого.

Трассировка стека - это строка диагностики, которую производит один движок в определенный момент, она заканчивается, когда движок перестает отслеживать историю. Она может сообщить вам, где была создана ошибка, но не всегда - почему она произошла. Сохранение оригинальной ошибки - задача цепочки ошибок.

## Оригинальная ошибка хранится в причине (cause)

В верхней части трассировки стека указывается код, вызвавший ошибку. В многоуровневом приложении этот код обычно представляет собой обертку, а сама ошибка возникает на несколько уровней ниже. В этом разделе рассматривается, как обертка скрывает ошибку, как параметр `cause` сохраняет ее и что необходимо сделать для восстановления цепочки причин.

### Оборачивание приводит к потере информации

Рассмотрим приложение с драйвером базы данных, репозиторием, сервисом и обработчиком HTTP. Драйвер выбрасывает ошибку, код которой сообщает, почему подключение провалилось:

```javascript
class DriverError extends Error {
  constructor(message, code) {
    super(message)
    this.name = 'DriverError'
    this.code = code
  }
}

function runQuery() {
  throw new DriverError('connect ECONNREFUSED 10.0.0.5:5432', 'ECONNREFUSED')
}
```

Репозиторий хочет, чтобы вызывающий видел сообщение на его уровне, поэтому он перехватывает ошибку драйвера и выбрасывает новую:

```javascript
function loadCustomer(id) {
  try {
    return runQuery(id)
  } catch (err) {
    throw new Error('Unable to load customer')
  }
}
```

Все, что находится над репозиторием, теперь получает следующее:

```javascript
try {
  loadCustomer(7)
} catch (err) {
  console.log(err.message)                        // Unable to load customer
  console.log(err.cause)                          // undefined
  console.log(err.stack.includes('runQuery'))     // false
  console.log(err.stack.includes('ECONNREFUSED')) // false
}
```

Сервис и обработчик HTTP получают сообщение, которое ничего не говорит о причине и стеке, который начинается в репозитории. Ошибка драйвера существует только внутри блока `catch`, и ничто не ссылается на нее после выброса новой ошибки.

### Сохранение оригинальной ошибки

Конструктор `Error` принимает объект с настройками в качестве второго параметра, и его `cause` сохраняется в новой ошибке:

```javascript
function loadCustomer(id) {
  try {
    return runQuery(id)
  } catch (err) {
    throw new Error('Unable to load customer', { cause: err })
  }
}
```

Согласно [InstallErrorCause](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-installerrorcause) в спецификации, причина может быть любым значением, и это свойство создается при наличии ключа `cause` в объекте, даже если ее его значением является `undefined`:

```javascript
for (const cause of ['str', 42, null, undefined, { a: 1 }]) {
  const err = new Error('x', { cause })
  console.log(Object.hasOwn(err, 'cause'), err.cause)
}
// `true` для каждого значения, включая `undefined`
```

Это свойство является неперечислимым, как `message`, поэтому `JSON.stringify` возвращает `{}` для обернутой ошибки. Node.js распознает ее, и `console.log(err)` выводит причину с ее стеком и полями:

```
Error: Unable to load customer
    at loadCustomer (file:///app.mjs:25:11)
    ... {
  [cause]: DriverError: connect ECONNREFUSED 10.0.0.5:5432
      at runQuery (file:///app.mjs:10:9)
      ... {
    code: 'ECONNREFUSED'
  }
}
```

Причина содержит стек с того места, где его создал драйвер. Стек внешней ошибки содержит только кадры из репозитория, поэтому два стека описывают разные моменты.

### Чтение всей цепочки

Добавляем слой `service` поверх `repository`, с оберткой перехваченной ошибки на каждом слое:

```javascript
function repository() {
  try {
    runQuery()
  } catch (cause) {
    throw new Error('Repository failed', { cause })
  }
}

function service() {
  try {
    repository()
  } catch (cause) {
    throw new Error('Unable to load customer', { cause })
  }
}

try {
  service()
} catch (err) {
  for (let current = err; current; current = current.cause) {
    console.log(current.message)
  }
}
// Unable to load customer
// Repository failed
// connect ECONNREFUSED 10.0.0.5:5432
```

Каждое сообщение отвечает на определенный вопрос. Внешнее "говорит", что делало приложение, и только последнее - что произошло. Код, читающий внешнее сообщение, получает контекст без сбоя, и тоже самое содержит внешний стек, который был захвачен при создании внешней ошибки. Цепочка является полной только для читателя, который проходит по ней либо с помощью форматтера, как в Node.js, либо с помощью цикла, как в приведенном примере.

### Цепочка может быть вредоносной

Цикл выше останавливается, поскольку цепочка в примере кончается. Ничто в языке не гарантирует этого:

```javascript
const a = new Error('a')
const b = new Error('b', { cause: a })

a.cause = b

for (let current = a; current; current = current.cause) {
  // Бесконечный цикл
}
```

Присвоение (assigning) создает перечислимое свойство, в отличие от неперечислимого свойства, создаваемого конструктором, и цепочка теперь указывает на свое начало. Node.js определяет цикличность (cycle) при выводе сообщения об ошибке и помечает его как `[Circular *1]`, но цикл (loop) не имеет такой защиты. Причина также может быть строкой или числом, не содержащим `cause`, и цепочка, сформированная библиотекой, может быть произвольной длины. Обходу (traversal), на который полагается другой код, требуется отслеживать посещенные объекты и останавливаться на определенной глубине:

```javascript
function* causeChain(err, limit = 10) {
  const seen = new Set()
  let current = err

  while (!seen.has(current) && seen.size < limit) {
    seen.add(current)
    yield current

    if (current === null || typeof current !== 'object' || !('cause' in current)) return
    current = current.cause
  }
}
```

С этой функцией цикл выше выводит `a` и `b` и останавливается, ошибка, являющаяся собственной причиной, выводится один раз, а цепочка из 20 ошибок отображается в виде списка из 10 последних ошибок. Причина, являющаяся обычной строкой, выводится как последний элемент.

Оборачивание сохраняет контекст, когда оригинальная ошибка передается в виде `cause`, и только код, проходящий по цепочке, может ее восстановить. Цепочка предполагает, что каждая обертка содержит оригинальную ошибку, а конкурентные операции нарушают это предположение.

## Одна ошибка на самом деле может быть группой ошибок

Устройте соревнование (race) между тремя источниками одних данных, и пусть каждый из них вернет ошибку с разными значениями:

```javascript
try {
  await Promise.any([
    Promise.reject(new Error('primary down')),
    Promise.reject('replica timed out'),
    Promise.reject(404)
  ])
} catch (err) {
  console.log(err.name, err.message)
  // AggregateError All promises were rejected

  console.log(Object.keys(err))
  // []

  console.log(Object.getOwnPropertyNames(err))
  // [ 'stack', 'message', 'errors' ]

  console.log(err.errors)
  // [ Error: primary down, 'replica timed out', 404 ]  (стек первой опущен)

  console.log(JSON.stringify(err))
  // {}
}
```

[Promise.any](https://tc39.es/ecma262/multipage/control-abstraction-objects.html#sec-promise.any) отклоняется с `AggregateError` при отклонении всех промисов. [Конструктор AggregateError](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-aggregate-error-constructor) сохраняет причины отклонений (reject reasons) в `errors` и определяет это свойство как неперечислимое, что делает ошибки невидимыми для `Object.keys` и `JSON.stringify` по той же причине, что `message` и `cause`. Причины сохраняют тип, с которым они были отклонены, поэтому сущность (entry) может быть ошибкой, строкой или числом.

`AggregateError` также не имеет собственного стека. В нашем случае она содержит только строку заголовка, без кадров, поэтому ничего не говорит о том, где произошли отдельные ошибки. Каждая ошибка в `errors` имеет собственный стек, а строка или число не имеют.

### Группы могут содержать группы

Членом группы (aggregate) могут быть любые ошибки, включая ошибки с причинами и другие группы:

```javascript
const primary = new Error('Primary unavailable', {
  cause: new Error('ECONNREFUSED')
})

const replica = new Error('Replica timed out', {
  cause: new Error('ETIMEDOUT')
})

const fallbacks = new AggregateError(
  [new Error('Region A unavailable'), new Error('Region B unavailable')],
  'Fallbacks failed'
)

const all = new AggregateError([primary, replica, fallbacks], 'All attempts failed')
```

Структура `all` - это дерево:

<img src="https://habrastorage.org/webt/55/7f/37/557f377337bbb485a84c4e211c1c668d.png" />
<br />

Обход, который следует только по `.cause` обнаружит только ошибки второго уровня двух первых членов и никогда не достигнет Fallbacks. Обход, который следует только по `.errors` обнаружит всех членов, но пропустит `ECONNREFUSED` и `ETIMEDOUT`. Печать (printing) ошибки также имеет ограничения. `console.log(all)` в Node.js останавливается на дефолтной глубине, и внутрення группа представляется в виде `[errors]: [Array]`. Передача `{ depth: null }` в `util.inspect` печатает все дерево целиком.

### Провалы очисток

Ошибка также может возникнуть при освобождении (release) ресурса после другой ошибки. Явное управление ресурсами (explicit resource management) делает это видимым. Когда значение, объявленное с помощью `using`, освобождается, и его метод `[Symbol.dispose]()` выбрасывает исключение, когда уже имеется другая ошибка, язык создает `SuppressedError`:

```javascript
class Connection {
  [Symbol.dispose]() {
    throw new Error('close failed')
  }
}

try {
  using connection = new Connection()
  throw new Error('query failed')
} catch (err) {
  console.log(err.name)               // SuppressedError
  console.log(err.error.message)      // close failed
  console.log(err.suppressed.message) // query failed
  console.log(err.message)            // An error was suppressed during disposal
}
```

[Конструктор SuppressedError](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-suppressederror-constructor) берет значения `error` и `suppressed` и сохраняет оба как неперечислимые свойства. Названия следуют порядку событий: ошибка освобождения заменяет ошибку запроса в качестве выброшенной ошибки, поэтому она находится в `error`, а ошибка запроса, которую она заменяет, находится в `suppressed`. Потребитель, который читает только `error`, видит ошибку очистки и теряет оригинальную ошибку. Этот пример запускался в Node.js 24.2.0 без флагов, другие среды выполнения и транспиляторы требуют отдельных проверок.

### Структура ошибки - это граф

Три связи имеют разные значения. `cause` ведет от ошибки к ошибке, которая ее вызвала. `errors` содержит отдельные провалы, собранные в группу. `error` и `suppressed` содержат ошибку, выброшенную во время очистки, и ошибку, которую она заменила. Сохранение одного явления под именем другого меняет выводы читателя, например, путем объединения нескольких несвязанных причин в `cause` в виде массива, что создает впечатление единой цепочки причин.

Диагностическое представление должно соответствовать всем трем критериям и сохранять название связи с каждой ветвью. Функция `causeChain` из предыдущего раздела соответствует только одному из них, а ограничения на циклы и глубину применяются ко всему графу.

Диагностическая информация об ошибке может разветвляться в нескольких направлениях, и все полученные до сих пор результаты были получены с помощью Node.js 24.2.0. Следующий вопрос заключается в том, предоставляют ли другие среды выполнения ту же информацию аналогичным образом.

## Одна ошибка, разные среды выполнения

В этом разделе один скрипт запускается в шести окружениях (environments), каждое из которых выводит подробности одинаковых ошибок. Полный скрипт указан ниже. Цель - разделить три слоя, которые могут легко сбить с толку: что гарантирует язык, что добавляет движок и что предоставляет окружение.

### Матрица тестирования

| Окружение | Версия        | Движок         |
|-----------|---------------|----------------|
| Node.js   | 24.2.0        | V8             |
| Deno      | 2.9.6         | V8 15.0.245.2  |
| Bun       | 1.4.4         | JavaScriptCore |
| Chrome    | 157.0.8103.51 | V8             |
| Firefox   | 159.0         | SpiderMonkey   |
| WebKit    | 27.2          | JavaScriptCore |

Все запускается в Windows. Chrome запускается безголовым (headless), Firefox и Webkit - сборки, предоставляемые Playwright.

### Скрипт

Скрипт представляет собой одну функцию, `probe`, которая возвращает все, что почитала, в виде простого объекта. Она создает ошибку с сообщением, причину и кастомное поле, читает их свойства и стек, запускает набор ошибок уровня языка и хоста и записывает, как они выглядят. Она запускается без изменений во всех шести окружениях, единственная специфичная для хоста часть - функция, читающая отсутствующий файл, которую передает вызывающий:

<details>
<summary>probe.mjs</summary>

```javascript
// probe.mjs
export async function probe(readMissingFile) {
  const out = {}
  const kind = (o, k) => {
    const d = Object.getOwnPropertyDescriptor(o, k)
    if (!d) return 'absent'
    return ('get' in d || 'set' in d ? 'accessor' : 'data') + (d.enumerable ? ' enumerable' : ' non-enumerable')
  }
  const describe = (e) => {
    if (!(e instanceof Error) && !(e && typeof e === 'object' && 'name' in e)) return { thrown: String(e), type: typeof e }
    return {
      ctor: e.constructor && e.constructor.name,
      name: e.name,
      message: e.message,
      code: e.code,
      isError: e instanceof Error,
      cause: e.cause === undefined ? undefined : (e.cause && e.cause.name ? e.cause.name + ': ' + e.cause.message : String(e.cause)),
      ownNames: Object.getOwnPropertyNames(e)
    }
  }

  // Собственные свойства и дескрипторы
  const err = new Error('Connection failed', { cause: new Error('ECONNREFUSED') })
  err.code = 'E_CONN'
  out.ownNames = Object.getOwnPropertyNames(err)
  out.keys = Object.keys(err)
  out.json = JSON.stringify(err)
  out.kinds = Object.fromEntries(out.ownNames.map((k) => [k, kind(err, k)]))
  out.stackOnErrorPrototype = kind(Error.prototype, 'stack')
  out.stackInErr = 'stack' in err
  out.stackType = typeof err.stack
  out.errorPrototypeNames = Object.getOwnPropertyNames(Error.prototype)
  out.errorStatics = Object.getOwnPropertyNames(Error)
  out.apis = {
    captureStackTrace: typeof Error.captureStackTrace,
    stackTraceLimit: Error.stackTraceLimit,
    prepareStackTrace: typeof Error.prepareStackTrace,
    isError: typeof Error.isError
  }
  const agg = new AggregateError([new Error('a')], 'agg')
  out.aggregateOwnNames = Object.getOwnPropertyNames(agg)

  // Стеки
  function a() { const r = b(); return r }
  function b() { const r = c(); return r }
  function c() { return new Error('boom') }
  const s = a().stack
  out.stackLines = s.split('\n').slice(0, 5)
  out.stackHasMessage = s.includes('boom')
  out.stackStable = err.stack === err.stack
  const anon = (() => new Error('anon'))()
  out.anonymousLine = anon.stack.split('\n')[0] + ' || ' + (anon.stack.split('\n')[1] || '')
  function rec(n) { if (n === 0) return new Error('deep'); const r = rec(n - 1); return r }
  out.depthFrames = rec(200).stack.split('\n').filter((l) => l.trim()).length
  function tail(n) { return n === 0 ? new Error('tail') : tail(n - 1) }
  out.depthFramesTailCall = tail(200).stack.split('\n').filter((l) => l.trim()).length
  const m1 = new Error('x'); void m1.stack; m1.message = 'changed'
  const m2 = new Error('x'); m2.message = 'changed'
  out.headerAfterReadThenChange = m1.stack.split('\n')[0]
  out.headerAfterChangeThenRead = m2.stack.split('\n')[0]
  async function f3() { await null; throw new Error('async fail') }
  async function f2() { await f3() }
  async function f1() { await f2() }
  try { await f1() } catch (e) { out.asyncStack = e.stack.split('\n').slice(0, 5) }

  // Сообщения об ошибках, определенных спецификацией
  const lang = {}
  const tryIt = (label, fn) => { try { fn() } catch (e) { lang[label] = describe(e) } }
  tryIt('nullProperty', () => null.x)
  tryIt('notAFunction', () => { const o = {}; o.f() })
  tryIt('badJson', () => JSON.parse('{'))
  tryIt('negativeArray', () => new Array(-1))
  tryIt('badUri', () => decodeURIComponent('%'))
  tryIt('cloneFunction', () => structuredClone(() => {}))
  out.language = lang

  // Ошибки хоста
  const host = {}
  const tryAsync = async (label, fn) => { try { await fn(); host[label] = 'no error' } catch (e) { host[label] = describe(e) } }
  if (readMissingFile) await tryAsync('fileNotFound', readMissingFile)
  await tryAsync('connectionRefused', () => fetch('http://127.0.0.1:59999/'))
  await tryAsync('dnsFailure', () => fetch('http://nonexistent.invalid/'))
  await tryAsync('abortedFetch', () => fetch('http://127.0.0.1:59999/', { signal: AbortSignal.abort() }))
  const reason = AbortSignal.abort().reason
  host.abortReason = describe(reason)
  out.host = host
  return out
}
```

</details>

Node.js, Deno и Bun запускают его через небольшой раннер (runner), который выбирает функцию чтения файла для хоста, выводит результат в формате JSON, а затем выводит ошибку с помощью `console.log` с результатами проверки, приведенными ниже. Запуск осуществляется с помощью команд `node run.mjs`, `deno run -A run.mjs` и `bun run.mjs`:

<details>
<summary>run.mjs</summary>

```javascript
// run.mjs
import { probe } from './probe.mjs'

const host = typeof Deno !== 'undefined' ? 'deno' : typeof Bun !== 'undefined' ? 'bun' : 'node'
const readMissingFile = host === 'deno'
  ? () => Deno.readTextFile('missing.txt')
  : async () => (await import('node:fs/promises')).readFile('missing.txt')

const out = await probe(readMissingFile)
out.runtime = host
out.version = host === 'deno' ? Deno.version : host === 'bun' ? Bun.version : process.versions.node
console.log(JSON.stringify(out, null, 2))

console.log('=====INSPECT')
const err = new Error('Connection failed', { cause: new Error('ECONNREFUSED') })
err.code = 'E_CONN'
console.log(err)
console.log('---- {err}')
console.log({ err })
```

</details>

Браузер загружает ту же функцию как модуль ES с локального сервера HTTP, через страницу ниже. Playwright открывает страницу, ждет `window.__result` и собирает сообщения в консоли, поэтому локации в стеке браузера - реальные URL:

<details>
<summary>page.html</summary>

```html
<!-- page.html -->
<!doctype html>
<meta charset="utf-8">
<script type="module">
import { probe } from './probe.mjs'
const out = await probe()
function createError() { return new Error('Something failed') }
function throwLater(e) { throw e }
const e21 = createError()
try { throwLater(e21) } catch (c) { out.article21 = c.stack }
const err = new Error('Connection failed', { cause: new Error('ECONNREFUSED') })
err.code = 'E_CONN'
console.log(err)
console.log({ err })
console.error(err)
window.__result = out
</script>

```

</details>

Браузер вызывает `probe()` без аргумента, поэтому ошибка отсутствующего файла возникает только в трех серверных средах выполнения.

### Анатомия одной и той же ошибки

Каждое окружение выполняет `new Error('Connection failed', { cause })` и затем присваивает `err.code = 'E_CONN'`:

| Окружение             | Собственные свойства                                                                                 | Где живет стек                | `Error.stackTraceLimit` |
|-----------------------|------------------------------------------------------------------------------------------------------|-------------------------------|-------------------------|
| Node.js, Deno, Chrome | `stack`, `message`, `cause`, `code`                                                                  | Собственный аксессор          | 10                      |
| Bun                   | `message`, `cause`, `code`, `originalLine`, `originalColumn`, `line`, `column`, `sourceURL`, `stack` | Собственное свойство данных   | 10                      |
| Firefox               | `fileName`, `lineNumber`, `columnNumber`, `message`, `cause`, `code`                                 | Аксессор на `Error.prototype` | 128                     |
| WebKit                | `message`, `cause`, `code`, `line`, `column`, `sourceURL`, `stack`                                   | Собственное свойство данных   | 100                     |

Некоторые результаты везде одинаковые. `message` и `cause` являются неперечислимыми свойствами, а `code` - перечислимым во всех шести окружениях, поэтому `JSON.stringify(err)` возвращает `{"code":"E_CONN"}` в каждом из них. `Error.isError` и `Error.captureStackTrace` существуют во всех шести. Все остальное в таблице различается между семействами движков. Движки добавляют собственные свойства, и они не согласны относительно того, принадлежит ли `stack` экземпляру, прототипу или является обычным значением. `Error.prepareStackTrace` - это функция в Node.js и Bun и `undefined` в остальных четырех средах.

### Трассировка стека

Одна и та же цепочка вызовов из трех функций создает три разных формата кадров (frames):

```
V8 (Node.js, Deno, Chrome)
Error: boom
    at c (http://127.0.0.1:8765/probe.mjs:45:25)

SpiderMonkey (Firefox)
c@http://127.0.0.1:8765/probe.mjs:45:25

JavaScriptCore (WebKit)
c@http://127.0.0.1:8765/probe.mjs:45:34
```

Firefox и WebKit не помещают сообщение в строку стека, и номер столбца для одного и того же вызова равен 25 в V8 и Firefox и 34 в WebKit. Ограничения по глубине также различаются. Рекурсия на 200 вызовов в глубину стека приводит к 11 строкам в Node.js, Deno и Chrome (заголовок (header) и 10 кадров), 128 строкам в Firefox и 100 в WebKit. Асинхронные фреймы помечаются как `async f2` в V8 и WebKit и `async*f2` в Firefox.

Два результата касаются момента формирования стека. После изменения `message` и до первого чтения стека заголовок "говорит" `Error: changed` в Node.js, Deno и Bun и `Error: x` в Chrome. WebKit также отличается в том, как он обрабатывает вызовы в хвостовой позиции (tail position). Функция, которая только возвращает `tail(n - 1)`, создает стек из 3 строк в WebKit, тогда как та же рекурсия, написанная без хвостового вызова, создает 100 строк. ES2015 определил правильные хвостовые вызовы, и из шести сред только WebKit демонстрирует этот эффект. Bun создает 3 строки для обеих версий, поэтому его результат нельзя отнести к хвостовым вызовам, как показано в следующем абзаце.

Bun 1.4.4 выдал результат, которого не дали другие. Запустите первый пример из раздела о стеке рядом с функцией, которая сама создает и генерирует ошибку:

```javascript
// article21.mjs
function createError() { return new Error('Something failed') }
function throwLater(err) { throw err }
const err = createError()
try { throwLater(err) } catch (caught) { console.log(caught.stack) }
function thrower() { const e = new Error('direct'); throw e }
function outer() { try { thrower() } catch (e) { return e } }
console.log(outer().stack)
```

Bun печатает (print) следующее (пути сокращены):

```
Error: Something failed
    at article21.mjs:3:13
Error: direct
    at thrower (article21.mjs:5:36)
    at outer (article21.mjs:6:26)
    at article21.mjs:7:13
```

В первом стеке указан вызывающий, но отсутствует `createError`, вызвавшая ошибку. Во втором стеке указана `thrower`. Node.js и Deno выводят `createError` как первый кадр первого стека. Этот запуск не показывает, почему Bun работает по-другому, и это означает, что место создания не всегда является первым кадром стека во всех средах выполнения.

### Проверка

`console.log(err)` - фича хоста, поэтому ее формат различается. Node.js печатает сообщение, стек, кастомное поле и вложенную причину как `[cause]`. Deno печатает такую же структуру с двойными кавычками и без внутренних кадров. Bun выводит фрагмент исходного кода вокруг строки, вызвавшей ошибку, затем `error: Connection failed` с полем `code` и причину как второй блок.

В браузерах при запуске программы текст сообщений в консоли фиксировался через Playwright, что представляет собой сериализацию, предоставляемую протоколом, а не то, что отображают инструменты разработчика. В Chrome этот текст содержал информацию о стеке вызовов для `console.log(err)` и не содержал ни `code`, ни `cause`. В WebKit это была одна строка - `Error: Connection failed`, а в Firefox протокол предоставил только `Error` и причину `JSHandle@object`. Интерактивные представления инструментов разработчика не сравнивались, поэтому то, что они показывают для `code` и `cause`, остается открытым.

### Ошибки, генерируемые хостом

Некоторые ошибки связаны с языком, их типы совпадают, а сообщения - нет:

| Ошибка            | V8                                                                      | SpiderMonkey                                                                              | JavaScriptCore                                            |
|-------------------|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| `null.x`          | Cannot read properties of null (reading 'x')                            | Can't access property "x" of null                                                         | Null is not an object (evaluating 'null.x')               |
| `new Array(-1)`   | Invalid array length                                                    | Invalid array length                                                                      | Array length must be a positive integer of safe magnitude |
| `JSON.parse('{')` | Expected property name or `'}'` in JSON at position 1 (line 1 column 2) | JSON.parse: end of data while reading object contents at line 1 column 2 of the JSON data | JSON Parse error: Expected                                |

Все три генерируют `TypeError`, `RangeError` и `SyntaxError`, соответственно, поэтому `name` можно сравнивать между движками, а `message` - нет.

Ошибки хостов различаются по типам, кодам и причинам. `fetch` к порту без обработчика приводит к следующему:

| Окружение | Ошибка                                                                                                         |
|-----------|----------------------------------------------------------------------------------------------------------------|
| Node.js   | TypeError: fetch failed, with a cause Error: connect ECONNREFUSED 127.0.0.1:59999                              |
| Deno      | TypeError: fetch failed, with a cause that ends in (os error 10061)                                            |
| Bun       | TypeError: ECONNREFUSED: Unable to connect. Is the computer able to access the url?, with code: 'ECONNREFUSED' |
| Chrome    | TypeError: Failed to fetch                                                                                     |
| Firefox   | TypeError: NetworkError when attempting to fetch resource.                                                     |
| WebKit    | TypeError: Load failed                                                                                         |

Три серверные среды выполнения раскрывают причину через `cause` или `code`. Браузеры показывают одно и то же сообщение как для отклоненного соединения, так и для имени, которое не разрешается, поэтому код, перехватывающий ошибку, не может различить эти два случая. Отсутствие файла приводит к ошибке `Error` с `code: 'ENOENT'` плюс `errno`, `syscall` и `path` в Node.js и Bun, а также к ошибке класса `NotFound`, которая также содержит `code: 'ENOENT'` в Deno. Прерванная операция `fetch` отклоняется с `DOMException` под названием `AbortError` и `code: 20` во всех шести случаях, с пятью различными сообщениями: "This operation was aborted" в Node.js, "The signal has been aborted" в Deno, "The operation was aborted." в Bun и WebKit, "signal is aborted without reason" в Chrome и "The operation was aborted. " (с пробелом в конце) в Firefox.

### Результаты сравнения

Результаты можно разделить на три группы. Гарантии языка соблюдаются везде: типы ошибок и их значения `name`, `message` и `cause` являются неперечислимыми собственными свойствами, пустой JSON, `Error.isError` и `errors` в `AggregateError`. Поведение движка охватывает дополнительные собственные свойства, формат и глубину стека, наличие заголовка, способ маркировки асинхронных кадров, хвостовые вызовы и текст сообщений на уровне языка. Поведение хоста охватывает вид сбоев `fetch`, коды ошибок файлов и сети, сообщения `AbortError` и способ вывода ошибок в консоль.

Node.js, Deno и Chrome используют одно и то же семейство движков, но не одну и ту же его версию, и в ходе тестирования версия V8 была зафиксирована только для Deno. Различия между ними, например, `Error.prepareStackTrace` или место фиксации заголовка, могут быть обусловлены хостом или версией, и данное тестирование не выявило различий между ними.

Один и тот же JS, вызывающий ошибки, может предоставлять различную информацию в зависимости от движка и хоста, и переносимый код не может рассматривать каждое наблюдаемое свойство как стандартное. Эти различия наиболее важны, когда ошибка преобразуется в другое представление, о чем мы поговорим в следующем разделе.

## Сериализация меняет доказательства

Сериализатор (serializer) решает, какие свойства читать, а ошибка хранит самые полезные свойства в тех местах, куда сериализаторы не смотрят. В этом разделе рассматривается преобразование ошибки при прохождении через JSON, копирование объекта, структурированное клонирование и кастомные методы сериализации и заканчивается тем, какие решения нужно принять при ручной сериализации.

### JSON не понимает ошибок

Возьмем ошибку из начала статьи, теперь с причиной и кастомным полем, и сериализуем ее тремя способами:

```javascript
const err = new Error('Connection failed', {
  cause: new Error('ECONNREFUSED')
})
err.code = 'E_CONN'

JSON.stringify(err)
// {"code":"E_CONN"}

JSON.stringify({ error: err })
// {"error":{"code":"E_CONN"}}

JSON.stringify({ message: err.message, stack: err.stack, cause: err.cause })
// {"message":"Connection failed","stack":"Error: Connection failed\n    at ...","cause":{}}
```

[JSON.stringify](https://tc39.es/ecma262/multipage/structured-data.html#sec-serializejsonobject) читает перечислимые собственные свойства объекта, поэтому только `code` "выживает" при сериализации ошибки. Третий вызов извлекает поля вручную, поэтому `message` и `stack` становятся строками, но `cause` - это снова ошибка и сериализуется как `{}`. Выбор свойства не сериализует то, что это свойство содержит. ["Ваш JSON обманывает вас"](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#some-objects-simply-cannot-make-the-trip) рассказывает о других пропускаемых свойствах, таких как наследуемые свойства и свойства с символьными ключами (symbol-keyed).

Эти три результата идентичны в Node.js, Deno, Bun, Chrome, Firefox и WebKit.

### Копирование объекта дает обычный объект

Копирование объекта обычными инструментами имеет те же ограничения, поскольку они читают те же свойства. Синтаксис раскрытия (spread), [Object.assign](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.assign) и `Object.fromEntries(Object.entries(...))` учитывают только перечислимые собственные свойства, как описано в [CopyDataProperties](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-copydataproperties) и [Object.entries](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.entries). Возьмем `DatabaseError` из раздела о кастомных классах:

```javascript
const dbErr = new DatabaseError('SELECT 1', new Error('ECONNREFUSED'))
const copy = { ...dbErr }

console.log(copy instanceof Error)     // false
console.log(copy.constructor.name)     // Object
console.log(Object.keys(copy))         // [ 'name', 'query', 'code' ]
```

Копия содержит поля, присвоенные конструктором, и ни одного встроенного. Ее прототипом является `Object.prototype`, поэтому это не `Error`, и `instanceof` не распознает ее в качестве таковой. `Object.assign` и `Object.fromEntries` дают такой же результат во всех шести окружениях.

### Структурированное клонирование сохраняет больше, но не все

`JSON.stringify` и инструменты копирования читают перечислимые свойства, а `structuredClone` следует другим правилам для ошибок. Он запускает алгоритм структурной сериализации HTML, для которого существует отдельная ветка, а [алгоритм структурированного клонирования](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/) описывает остальные его правила:

```javascript
const clone = structuredClone(dbErr)

console.log(clone instanceof Error)   // true
console.log(clone.constructor.name)   // Error
console.log(clone.name)               // Error
console.log(clone.message)            // Database query failed
console.log(clone.cause)              // Error: ECONNREFUSED
console.log(clone.code)               // undefined
console.log(clone.query)              // undefined
```

Результатом является реальный `Error`, сохранивший сообщение и причину, но потерявший все, что было добавлено подклассом, как описано в разделе "Классы теряют свою идентичность" для типов, определенных приложением. [Спецификация](https://html.spec.whatwg.org/multipage/structured-data.html#structuredserializeinternal) определяет 3 вещи для ошибки: ее `name`, ограниченное `Error`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError` и `URIError`, все другие названия заменяются `Error`, ее `message`, когда оно является собственным свойством данных, и строку для стека, определяемую реализацией. В ней также указывается, что пользовательские агенты должны прикреплять любые другие важные данные, и это предложение - все, что говорится в спецификации о причинах, пользовательских полях и агрегированных ошибках. Среды выполнения обрабатывают их по-разному, как отмечается в разделе "Ошибки сохраняют запись, определенную движком" для `cause`:

| Причина                            | Node.js, Deno, Chrome              | Firefox                     | Bun                                | WebKit                                            |
|------------------------------------|------------------------------------|-----------------------------|------------------------------------|---------------------------------------------------|
| TypeError                          | TypeError                          | TypeError                   | TypeError                          | TypeError                                         |
| Подкласс с `name`, `code`, `query` | обычная `Error`, поля потеряны     | аналогично                  | аналогично                         | аналогично                                        |
| `cause`, которая является `Error`  | сохраняется как `Error`            | сохраняется как `Error`     | отброшено                          | преобразовано в строку `Error: inner`             |
| `cause`, которая является функцией | выброс `DataCloneError`            | выброс `DataCloneError`     | нет ошибки, `cause` отброшена      | нет ошибки, `cause` становится строкой `() => {}` |
| `AggregateError`                   | обычная `Error`, `errors` потеряны | `AggregateError` с `errors` | обычная `Error`, `errors` потеряны | обычная `Error`, `errors` потеряны                |

Таким образом, клонирование может потерять причину полностью или превратить ее в текст, в зависимости от среды выполнения, и только Firefox сохраняет членов группы. Снимок (snapshot) ошибки, сделанный `structuredClone`, сохраняет сообщение и, в некоторых средах, причину, но теряет кастомные поля. Случай с функцией показывает, чего стоит правило для причин: та же настройка `cause`, которая принимает любое значение в конструкторе, может заставить `structuredClone` [выбросить исключение](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/#unsupported-values-stop-the-whole-operation), как он делает для любой функции в графе.

### `toJSON` меняет контракт

Класс может взять контроль над `JSON.stringify` путем определения метода `toJSON`. [SerializeJSONProperty](https://tc39.es/ecma262/multipage/structured-data.html#sec-serializejsonproperty) ищет этот метод и вызывает его перед сериализацией значения. ["Ваш JSON обманывает вас"](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#serialization-executes-code) рассматривает `toJSON`, геттеры и заменители (replacers) в подробностях:

```javascript
class ToJsonError extends Error {
  constructor(message) {
    super(message)
    this.name = 'ToJsonError'
    this.code = 'TJ'
  }

  toJSON() {
    return { kind: 'ToJsonError', message: this.message }
  }
}

const tj = new ToJsonError('custom json')

console.log(JSON.stringify(tj))
// {"kind":"ToJsonError","message":"custom json"}

const clone = structuredClone(tj)

console.log(typeof clone.toJSON)     // undefined
console.log(clone.constructor.name)  // Error
```

Структурированное клонирование - это отдельный алгоритм, который [не имеет хука сериализации](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/#there-is-no-custom-serialization-hook) и никогда не вызывает `toJSON`, клон - это обычный `Error` без этого метода. Это также означает, что два типа ошибки могут возвращать разный JSON, хотя оба наследуют от `Error`. Рассмотренная ранее `DatabaseError` сериализуется как `{"name":"DatabaseError","query":"SELECT 1","code":"DB_FAILED"}`, а `ToJsonError` - как `{"kind":"ToJsonError","message":"custom json"}`. Потребитель JSON не может полагаться на любое общее (shared) поле, пока приложение явно не определило его.

### Явная сериализация требует принятия архитектурных решений

Когда встроенные механизмы теряют информацию, оставшийся вариант - реализовать его самостоятельно, но каждая версия - это выбор. Маленькая сохраняет стабильную идентичность и безопасное сообщение:

```javascript
{
  name: 'DatabaseError',
  message: 'Query failed',
  code: 'DB_FAILED'
}
```

Большая сохраняет все, что требуется разработчику для отладки:

```javascript
{
  name: 'DatabaseError',
  message: 'Query failed',
  code: 'DB_FAILED',
  stack: 'DatabaseError: Query failed\n    at ...',
  cause: { name: 'Error', message: 'ECONNREFUSED', stack: 'Error: ECONNREFUSED\n    at ...' },
  meta: { query: 'SELECT 1' }
}
```

Большая запись более полезна, но она также больше, и длинная цепочка причин со стеком на каждом уровне еще увеличивает ее размер. Ее формирование означает чтение свойств объекта, которые могут ничего не содержать. [BigInt в кастомном поле](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#the-number-may-be-wrong-before-json-sees-it) заставляет `JSON.stringify` выбрасывать `TypeError`, [цикличная ссылка](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#some-objects-simply-cannot-make-the-trip) также приводит к этому, а сообщения различаются в зависимости от среды выполнения: "Do not know how to serialize a BigInt" в Node.js, "JSON.stringify cannot serialize BigInt." в Bun и "BigInt value can't be serialized in JSON" в Firefox. [Геттер на перечислимом свойстве](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#serialization-executes-code) запускается в процессе сериализации во всех шести средах, поэтому код, обходящий (traverse) ошибку, может выполнить принадлежащий ей код. Причина может быть любым значением, поэтому код извлечения не может полагаться на то, что она содержит `message`.

Каждое поле, которое копируется в запись, - это данные, покидающие процесс. Кастомное поле, содержащее запрос (request) URL с токеном, или запрос (query) с персональными данными попадают в результат до тех пор, пока код явно не [перечисляет допустимые поля](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#define-the-wire-shape). Должна ли получающая сторона восстанавливать `Error` из записи - отдельный вопрос. [Кодирование кастомных типов за пределами алгоритма](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/#encode-custom-types-outside-the-algorithm) показывает шаблон для типов приложения: тег и функцию декодирования, которая сначала проверяет поля, а затем возвращает ответ, когда ошибки выходят за рамки (boundaries) процесса и сети.

Ни один встроенный механизм не сохраняет полное состояние ошибки. JSON читает перечислимые свойства, копирование дает обычные объекты, структурированное клонирование сохраняет то, что выбирает среда выполнения, а `toJSON` заменяет вывод тем, что написал автор класса. Каждый из них - это преобразование с собственными правилами, и один из них применяется при пересечении ошибкой границ выполнения.

## Изменение ошибок при пересечении границ

Сериализация остается абстрактной до тех пор, пока ошибка фактически не дойдет до получателя. Этот раздел описывает передачу ошибки между воркером (worker) и предком, между двумя процессами, а также между сервером и клиентом, а также то, что другая сторона получает в каждом случае.

### Что означает пересечение границ

На практике имеет место 3 вида границ. Воркер или iframe запускает JS в отдельном пространстве (realm) от кода, создавшего ошибку. Дочерний процесс - это отдельная программа, которая может лишь обмениваться сообщениями с родителем. Сетевой протокол передает ошибку клиенту, которая может совсем не записываться в JS.

Ни в одном из этих случаях получатель не имеет дело с оригинальным объектом, поскольку он "живет" в памяти отправителя. Воркеры, например, [выделяют отдельные кучи (heaps)](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/#what-the-structured-clone-algorithm-actually-does), поэтому ничто не может передать обычную ссылку между потоками. Ошибка должна быть клонирована, сериализована или описана, а получатель работает только с результатом.

### Веб-воркеры

Создадим `DatabaseError` внутри воркера и отправим ее странице:

```javascript
// worker.mjs
class DatabaseError extends Error {
  constructor(query, cause) {
    super('Database query failed', { cause })
    this.name = 'DatabaseError'
    this.query = query
    this.code = 'DB_FAILED'
  }
}

self.onmessage = () => {
  const err = new DatabaseError('SELECT 1', new Error('ECONNREFUSED'))
  self.postMessage({ err })
}
```

```javascript
// main.mjs
const worker = new Worker('./worker.mjs', { type: 'module' })

worker.onmessage = ({ data }) => {
  const { err } = data

  console.log(err instanceof Error)       // true
  console.log(err.constructor.name)       // Error
  console.log(err.name)                   // Error
  console.log(err.message)                // Database query failed
  console.log(err.cause)                  // Error: ECONNREFUSED
  console.log(err.code)                   // undefined
  console.log(err.stack.split('\n')[0])   // DatabaseError: Database query failed
}

worker.postMessage('go')
```

Страница получает `Error`, созданный в ее собственной среде (realm), поэтому `instanceof Error` работает, как описано в ["Значение принадлежит принимающей среде"](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/#values-belong-to-the-receiving-realm), хотя класс существует только в воркере. `name` откатывается к `Error`, а `code` и `query` отсутствуют, как в результатах структурированного клонирования в предыдущем разделе. Стек все еще начинается с `DatabaseError`, поэтому полученный объект не соответствует своему собственному стеку относительно того, что он собой представляет. Стек был преобразован в строку движком воркера при передаче, а `name` было сброшено клонированием.

Три браузера различаются в деталях:

|                                                 | Chrome                                 | Firefox                                                      | WebKit                                            |
|-------------------------------------------------|----------------------------------------|--------------------------------------------------------------|---------------------------------------------------|
| `err.name`                                      | Error                                  | Error                                                        | Error                                             |
| `err.code`, `err.query`                         | undefined                              | undefined                                                    | undefined                                         |
| `err.cause`                                     | Error                                  | Error                                                        | не Error                                          |
| Первая строка `err.stack`                       | `DatabaseError: Database query failed` | `DatabaseError@http://127.0.0.1:8765/worker-browser.mjs:3:5` | `@http://127.0.0.1:8765/worker-browser.mjs:10:32` |
| `AggregateError`, отправленная таким же образом | обычный `Error`                        | `AggregateError` с `errors`                                  | обычный `Error`                                   |

`cause` в WebKit совпадает с таблицей структурированного клонирования, где тот же движок преобразовывал причину в строку. В каждом браузере стек принадлежит воркеру, с локациями в файле воркера, и описывает место создания ошибки, а не место ее доставки.

Воркер, выбрасывающий исключение, вместо отправки сообщения, дает другой результат. Страница получает `ErrorEvent`, а `event.error` имеет значение `null` во всех трех браузерах:

```javascript
worker.onerror = (event) => {
  console.log(event.error)   // null
  console.log(event.message)
}
```

Единственная доставляемая информация - строка сообщения, содержание которого зависит от браузера. Для той же `DatabaseError` свойство `event.message` имеет значение `Uncaught DatabaseError: Database query failed` в Chrome, `Error: Database query failed` в Firefox и `DatabaseError: Database query failed` в WebKit. Выброс строки `'plain string'` дает `Uncaught plain string, uncaught exception: plain string` и `plain string`. Нет ни объекта ошибки, ни причины, обработчик, читающий `event.error`, ничего не находит.

Та же граница применяется в другом направлении и к любому другому сообщению. ["Сообщения сериализуются перед доставкой"](https://blog.gaborkoos.com/posts/2026-08-22-The-Structured-Clone-Algorithm-What-JavaScript-Can-and-Cannot-Move-Between-Boundaries/#messages-are-serialized-before-delivery) рассказывает о моменте, когда это происходит, а именно о том, что `postMessage` клонирует значение во время вызова.

### Рабочие потоки Node.js

Повторим эксперимент с помощью `worker_threads`:

```javascript
// main.mjs
import { Worker } from 'node:worker_threads'

const worker = new Worker(new URL('./worker.mjs', import.meta.url))

worker.once('message', ({ err }) => {
  console.log(err instanceof Error)  // true
  console.log(err.name)              // Error
  console.log(err.code)              // undefined
  console.log(err.cause.message)     // ECONNREFUSED
})
```

Файл воркера - это тот же пример из браузера с `parentPort.postMessage({ err })` вместо `self.postMessage`. Node.js 24.2.0 дает такой же результат, что и Chrome: `Error` с сообщением и причиной, сбросом `name`, потерей `code` и `query` и стеком, начинающимся с `DatabaseError`. `AggregateError` прибывает как обычный `Error`.

Необработанный (unhandled) случай здесь отличается. Когда воркер выбрасывает исключение, предок получает ошибку через событие `'error'`, и Node.js сохраняет большую его часть:

```javascript
worker.on('error', (err) => {
  console.log(err instanceof Error)   // true
  console.log(err.constructor.name)   // Error
  console.log(err.name)               // DatabaseError
  console.log(err.code)               // DB_FAILED
  console.log(err.query)              // SELECT 1
  console.log(err.cause.message)      // ECONNREFUSED
})
```

Прототип потерян, поскольку `constructor.name` - это `Error`, но собственные свойства выживают, включая `name`, `code` и `query`. Таким образом, тот же воркер доставляет ту же ошибку двумя способами с двумя разными результатами, в зависимости от того, была ошибка отправлена или выброшена. Выброшенная строка или объект с `code` прибывают без изменений, как строка и обычный объект. Код, обрабатывающий сбои воркеров в Node.js и в браузере, должен ожидать как объект ошибки с пользовательскими полями, так и строку сообщения, не содержащую ничего дополнительного.

### Дочерние процессы и IPC

Форкнутый (forked) дочерний процесс взаимодействует со своим родительским процессом через канал с собственными настройками сериализации. Отправляем три ошибки из дочернего процесса:

```javascript
// child.mjs
const err = new DatabaseError('SELECT 1', new Error('ECONNREFUSED'))

const plain = new Error('plain')
plain.code = 'E_PLAIN'

const agg = new AggregateError([new Error('a'), 'b'], 'agg')

process.send({ err, plain, agg })
```

```javascript
// parent.mjs
import { fork } from 'node:child_process'

for (const serialization of ['json', 'advanced']) {
  const child = fork(new URL('./child.mjs', import.meta.url), { serialization })

  child.once('message', ({ err, plain, agg }) => {
    // Анализируем `err`, `plain` и `agg`
  })
}
```

Дефолтный режим, `'json'`, применяет правила, упомянутые в разделе о сериализации. Предок получает обычные объекты только с перечислимыми свойствами:

| Отправлено          | Получено с сериализацией: `json`                                                     | Получено с сериализацией: `advanced`                                                      |
|---------------------|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **DatabaseError**   | Обычный объект `{"name": "DatabaseError", "query": "SELECT 1", "code": "DB_FAILED"}` | `Error` с `message`, `code` и `stack`; `name` - это `Error`; `code` и `query` отсутствуют |
| **Error with code** | Обычный объект `{"code": "E_PLAIN"}`                                                 | `Error` с `message`; `code` отсутствует                                                   |
| **AggregateError**  | `{}`                                                                                 | `Error` с `message`; `errors` отсутствует                                                 |

В режиме JSON `err instanceof Error` возвращает `false`, а `message` и `cause` отсутствуют. Продвинутый (advanced) режим возвращает реальные ошибки, он очень похож на структурированное клонирование. [Документация Node.js](https://nodejs.org/api/child_process.html#advanced-serialization) говорит, что он основан на API сериализации V8 и алгоритме структурированного клонирования, поддерживает `Error` и что свойства, заданные для объектов встроенных типов, не передаются. Результаты соответствуют этому описанию и показывают, что расширенная сериализация не является способом передачи ошибок без потерь. Вместо одних полей, мы теряем другие.

### Границы HTTP

Ответ (response) пересекает границу в коде, который сервер не контролирует. Рассмотрим сервер, который перехватывает вложенную ошибку из раздела о причине и отвечает кодом 503:

```javascript
const server = http.createServer((req, res) => {
  try {
    loadCustomer(7)
  } catch (err) {
    res.statusCode = 503

    if (req.url === '/dump') {
      res.end(JSON.stringify(err))
    } else if (req.url === '/message-and-stack') {
      res.end(JSON.stringify({ message: err.message, stack: err.stack }))
    } else {
      res.setHeader('content-type', 'application/problem+json')
      res.end(JSON.stringify({
        type: 'https://example.com/problems/customer-unavailable',
        title: 'Customer data is temporarily unavailable',
        status: 503,
        detail: 'The customer record could not be loaded. Try again in a few seconds.',
        instance: '/customers/7'
      }))
    }
  }
})
```

Клиент, запросивший все три пути, получает следующее (пути сокращены):

```
/dump
{}

/message-and-stack
{"message":"Unable to load customer","stack":"Error: Unable to load customer\n    at loadCustomer (file:///app/http.mjs:16:11)\n    at Server.<anonymous> (file:///app/http.mjs:22:5)\n    at Server.emit (node:events:507:28)\n    ..."}

/problem
{"type":"https://example.com/problems/customer-unavailable","title":"Customer data is temporarily unavailable","status":503,"detail":"The customer record could not be loaded. Try again in a few seconds.","instance":"/customers/7"}
```

Первый ответ - пустой объект, как в примере в начале статьи. Второй добавляет поля, к которым разработчики обычно обращаются в дальнейшем, и помещает абсолютный путь к исходному файлу сервера и внутренним кадрам (frames) в тело публичного ответа. Ни один из ответов не предоставляет клиенту ничего, с чем бы он мог работать.

Ответ HTTP имеет другую цель, чем внутренняя диагностическая запись. Клиенту нужен стабильный способ понять проблему и достаточно текста для реагирования, он не должен получать стек сервера, его пути файлов или хост БД. [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html#section-3) определяет формат для этого. Его медиа-тип - `application/problem+json`, его члены включают `type` - основной идентификатор проблемы, URI, `title`, `status`, `detail` и `instance`, плюс любые дополнительные поля, которые определены типом проблемы. RFC говорит, что свойство `detail` предназначено для оказания помощи клиенту в устранении проблемы, а не в предоставлении отладочной информации, и следует помнить, что [детали проблемы не являются инструментом отладки](https://www.rfc-editor.org/rfc/rfc9457.html#section-4) базовой реализации. С точки зрения [безопасности](https://www.rfc-editor.org/rfc/rfc9457.html#section-5), не рекомендуется раскрывать дампы (dumps) стека через HTTP-интерфейс.

Серверу по-прежнему необходима полная информация об ошибке, и она должна храниться в его собственном журнале. Ответ содержит лишь небольшую ее проекцию, и значение `instance` может связать их воедино. ["Определение структуры передачи"](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/#define-the-wire-shape) описывает ту же идею для любой границы JSON, а именно: как построить предаваемый объект из полей, необходимых получателю.

### Восстановление ошибки - это не ее исправление

Клиент или потребитель отчета иногда получают представление ошибки, такое как большая запись из раздела о сериализации, и хотят восстановить `Error`. Вот эта запись:

```javascript
const record = {
  name: 'DatabaseError',
  message: 'Database query failed',
  code: 'DB_FAILED',
  stack: 'DatabaseError: Database query failed\n    at runQuery (file:///srv/api/db.mjs:10:9)\n    at loadCustomer (file:///srv/api/repository.mjs:25:11)',
  cause: {
    name: 'Error',
    message: 'connect ECONNREFUSED 10.0.0.5:5432',
    stack: 'Error: connect ECONNREFUSED 10.0.0.5:5432\n    at connect (file:///srv/api/db.mjs:4:9)'
  }
}

function rebuild(rec) {
  const err = new Error(rec.message, rec.cause ? { cause: rebuild(rec.cause) } : undefined)
  err.name = rec.name
  if (rec.code) err.code = rec.code
  return err
}
```

Новая ошибка содержит `message`, `name`, `code` и `cause`. Ее стек был воссоздан с помощью `rebuild`, поэтому первый кадр указывает на код, который его воссоздал. Пути сокращены:

```javascript
const plain = rebuild(record)

console.log(plain.stack.split('\n').slice(0, 3).join('\n'))
// DatabaseError: Database query failed
//     at rebuild (file:///app/rebuild.mjs:19:15)
//     at file:///app/rebuild.mjs:25:15
```

Присвоение записанной строки стека заменяет текст:

```javascript
const withStack = rebuild(record)
withStack.stack = record.stack

console.log(withStack.stack)
// DatabaseError: Database query failed
//     at runQuery (file:///srv/api/db.mjs:10:9)
//     at loadCustomer (file:///srv/api/repository.mjs:25:11)

console.log(withStack instanceof Error)                           // true
console.log(withStack instanceof DatabaseError)                   // false
console.log(Object.getPrototypeOf(withStack) === Error.prototype) // true
console.log(withStack.constructor.name)                           // Error
```

Теперь строка сообщает, где была создана ошибка, а объект по-прежнему является новым `Error`, созданным в этом процессе. Его прототип - `Error.prototype`, ничто не делает его экземпляром `DatabaseError`. Удаленные (remote) кадры - это текст, движок не рассматривает их кадры любого вызова, происходящего здесь. `console.log(withStack)` в Node.js печатает (print) `Error [DatabaseError]` в качестве заголовка, поскольку название конструктора и свойство `name` не совпадают. Он также печатает причину с локальными кадрами из `rebuild`, поскольку стек присваивается только верхнеуровневым (top-level) ошибкам:

```
Error [DatabaseError]: Database query failed
    at runQuery (file:///srv/api/db.mjs:10:9)
    at loadCustomer (file:///srv/api/repository.mjs:25:11) {
  code: 'DB_FAILED',
  [cause]: Error: connect ECONNREFUSED 10.0.0.5:5432
      at rebuild (file:///app/rebuild.mjs:19:15)
      ...
}
```

Теперь одна-единственная напечатанная ошибка смешивает удаленные и локальные данные. Сохранение данных об удаленной ошибке и восстановление исходного объекта - это две разные цели. Данные можно хранить точно как информацию, при этом удаленный стек хранится в виде строки рядом с полями, и его следует читать как данные. Восстановленная ошибка - это новый объект, содержащий копии некоторых данных, и его идентификатор, прототип и место создания принадлежат получателю.

Таким образом, пересечение границы приводит к отображению представления ошибки, а не к передаче исходной ошибки. Что сохранится, зависит от способа передачи и от соглашения между сторонами. Однако большинство разработчиков не проверяют ошибку на каждой границе. Они читают журналы, а логгер применяет еще одно преобразование.

## Логгер может скрывать ошибки

Строка отчета (log), содержащая ошибку, доказывает, что что-то было записано, но мало говорит о том, что произошло. В этом разделе рассматривается консоль, форматирующая ошибки несколькими способами, затем - два структурированных логгера, [Pino](https://github.com/pinojs/pino) 10.4.0 и [Winston](https://github.com/winstonjs/winston) 3.19.0, чтобы увидеть, какие части ошибок каждый из них сохраняет по умолчанию, а какие требуют дополнительной настройки.

### Ошибка и объект, содержащий ошибку, печатаются по-разному

Напечатаем `DatabaseError`, рассмотренную ранее, теперь с ошибкой драйвера в качестве причины, содержащей собственное `code`, четырьмя способами:

```javascript
console.error(err)
console.error({ err })
console.error('Request failed:', err)
console.error(JSON.stringify(err))
```

Node.js 24.2.0 печатает следующее для первого вызова (кадры сокращены):

```
DatabaseError: Database query failed
    at file:///app/console.mjs:11:13
    ... {
  query: 'SELECT 1',
  code: 'DB_FAILED',
  [cause]: Error: connect ECONNREFUSED 10.0.0.5:5432
      at file:///app/console.mjs:9:16
      ... {
    code: 'ECONNREFUSED'
  }
}
```

Второй вызов печатает тоже самое, вложенное в `err:`. Третий - `Request failed:` напротив того же текста. Четвертый - одну строку:

```
{"name":"DatabaseError","query":"SELECT 1","code":"DB_FAILED"}
```

Первые три вызова используют функцию проверки (inspection) консоли, которая знает о стеке, дополнительных полях и причине. Четвертый использует сериализацию JSON, которая применяет правила, рассмотренные в соответствующем разделе, и ничего не показывает. Разница зависит от операции, в первых трех случаях ошибка лишь перемещается в другой контейнер.

В Chrome 157 для первого вызова был выведен стек в тексте, который захватил Playwright, и ни `query`, ни `code`, ни `cause` в этом тексте не было. Для второго вызова текст был `{err: DatabaseError: Database query failed`, за которым следовал стек, а вызов `JSON.stringify` вывел ту же строку, что и Node.js. Текст, захваченный WebKit для первого вызова, содержал только строку заголовка `DatabaseError: Database query failed`. Этот текст представляет собой сериализацию протокола, а не представление инструментов разработчика, как в разделе о проверке (inspection), поэтому он показывает, что получит пересыльщик (forwarder) логов, и оставляет открытым то, что видит пользователь после раскрытия (expand) записи.

### Структурированное логирование следует собственным правилам

Структурированный логер превращает каждый вызов в запись JSON, поэтому вопрос сводится к тому, какие части ошибки в нем сохраняются. Эти тесты передают каждому логеру поток для записи (writable stream) и читают записи:

```javascript
import pino from 'pino'
import winston from 'winston'

const pinoLogger = pino({ base: undefined, timestamp: false }, stream)

const winstonLogger = winston.createLogger({
  format: winston.format.json(),
  transports: [new winston.transports.Stream({ stream })]
})
```

Ошибками были `DatabaseError`, ее обертка с сообщением `Unable to load customer` и `AggregateError`. Записи ниже показывают названия полей и значения, стеки сокращены.

__Pino с настройками по умолчанию.__ Согласно [настройке сериализации](https://github.com/pinojs/pino/blob/main/docs/api.md#opt-serializers), Pino применяет сериализатор ошибок к ключу `err`, а также к ошибке, переданной первым аргументом. Другие ключи не сериализуются:

| Вызов                                                                        | Содержание записи                                                                                                                                                                                    |
|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `logger.error(dbErr)` или `logger.error({ err: dbErr }, 'request failed')`   | `err` с `type`, `message`, `stack`, `name`, `query` и `code`; `message` - `Database query failed: connect ECONNREFUSED 10.0.0.5:5432`, поскольку сообщение причины добавляется к основному сообщению |
| `logger.error({ error: dbErr }, 'request failed')` или `{ failure: dbErr }`  | `{"name": "DatabaseError", "query": "SELECT 1", "code": "DB_FAILED"}` под этим ключом, без `message` и `stack`                                                                                       |
| `logger.error({ err: wrapped }, 'request failed')`                           | Только `type`, `message` и `stack`; `message` - `Unable to load customer: Database query failed: connect ECONNREFUSED 10.0.0.5:5432`; `DB_FAILED` и `query` не отображаются                          |
| `logger.error({ err: agg }, 'request failed')`                               | `type`, `message`, `stack` и массив `aggregateErrors` с сериализованными элементами                                                                                                                  |
| `logger.error({ err: { message: 'obj', code: 'E_OBJ' } }, 'request failed')` | `type: "Object"`, `message`, пустой `stack` и `code`                                                                                                                                                 |

Вторая строка - проблема пустого , упомянутая в начале статьи. Переименуйте ключ и сообщение и стек ошибки исчезнут из записи, хотя вызовы выглядят одинаковыми.

__Winston с дефолтным форматом `json`.__ Winston расценивает аргумент ошибки по-разному, в зависимости от его позиции:

| Вызов                                              | Содержание записи                                                                                                    |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `logger.error(dbErr)`                              | `{"code":"DB_FAILED","level":"error","name":"DatabaseError","query":"SELECT 1"}`, `message` и `stack` отсутствуют    |
| `logger.error(wrapped)` или `logger.error(agg)`    | `{"level":"error"}`                                                                                                  |
| `logger.error('request failed', dbErr)`            | `message:"request failed Database query failed"`, `stack`, `name`, `query`, `code` и `cause:{"code":"ECONNREFUSED"}` |
| `logger.error('request failed', { err: dbErr })`   | `err: {"code":"DB_FAILED","name":"DatabaseError","query":"SELECT 1"}`, `message` и `stack` отсутствуют               |
| `logger.error('request failed', { err: wrapped })` | `err: {}`                                                                                                            |

Передача только ошибки приводит к созданию записи без какого-либо сообщения для обертки и агрегата. У Winston также есть побочный эффект, которого нет при вызовах Pino. После `logger.error(err)` сам объект ошибки получает перечислимое свойство `level`, которого у него раньше не было, что соответствует [документации logform](https://github.com/winstonjs/logform#info-objects), утверждающей, что объект `info` является изменяемым. Более поздний вызов `JSON.stringify` на этой ошибке включает в себя `level`.

__Изменение конфигурации влияет на результат.__ Pino поставляется со вторым сериализатором, `pino.stdSerializers.errWithCause` и настройка `serializers` позволяет указывать ключи, к которым он применяется:

```javascript
const logger = pino({
  serializers: {
    err: pino.stdSerializers.errWithCause,
    error: pino.stdSerializers.errWithCause
  }
})
```

С этой настройкой ранее упомянутая обертка становится вложенной записью, каждый уровень которой содержит `type`, `message`, `stack` и поля, включая `code: "ECONNREFUSED"` на самой вложенной причине, а также `query` и `code` на `DatabaseError`. `AggregateError` сохраняет своих членов в `aggregateErrors`, а каждый член сохраняет собственное `cause`.

Формат `errors` из logform частично охватывает ту же тему. С `format.errors({ stack: true })` ошибка, переданная в качестве аргумента, содержит `message` и `stack`, а `AggregateError` содержит сообщение и стек, но не членов. Добавление `cause: true` добавляет в запись `cause`, которая согласно правилам JSON затем рендерится в `{"code":"DB_FAILED","name":"DatabaseError","query":"SELECT 1"}`: `cause` сохраняет перечислимые свойства и теряет `message` и `stack`, ее собственная `cause` также не включается. Формат не меняет случай `{ err }`, который остается прежним.

### Форма ошибки влияет на вывод

Один и тот же вызов логера дает разные записи в зависимости от того, чем является ошибка. Дефолтный сериализатор Pino дает `type`, `message` и `stack` для обычной ошибки, добавляет перечислимые поля для подкласса, добавляет `aggregateErrors` для группы и выводит `type: "Object"` с пустым `stack` для обычного объекта, который был передан вместо ошибки. Winston с `errors({ stack: true })` дает `message` и `stack` для обычной ошибки и группы и добавляет перечислимые поля для подкласса, а члены группы в записи отсутствуют.

Самая большая разница - в цепочке причин. Вот дефолтная запись Pino для обертки (кадры сокращены):

```javascript
{
  "level": 50,
  "err": {
    "type": "Error",
    "message": "Unable to load customer: Database query failed: connect ECONNREFUSED 10.0.0.5:5432",
    "stack": "Error: Unable to load customer\n    at ...\ncaused by: DatabaseError: Database query failed\n    at ...\ncaused by: Error: connect ECONNREFUSED 10.0.0.5:5432\n    at ..."
  },
  "msg": "request failed"
}
```

Вот запись с `errWithCause`:

```javascript
{
  "level": 50,
  "err": {
    "type": "Error",
    "message": "Unable to load customer",
    "stack": "...",
    "cause": {
      "type": "DatabaseError",
      "message": "Database query failed",
      "stack": "...",
      "cause": {
        "type": "Error",
        "message": "connect ECONNREFUSED 10.0.0.5:5432",
        "stack": "...",
        "code": "ECONNREFUSED"
      },
      "name": "DatabaseError",
      "query": "SELECT 1",
      "code": "DB_FAILED"
    }
  },
  "msg": "request failed"
}
```

Обе записи показывают всю цепочку. Первая сохраняет его как текст, в `message` и `stack`, а код драйвера `ECONNREFUSED` существует только как подстрока. Вторая сохраняет цепочку как поля, поэтому запрос `err.cause.cause.code` срабатывает. Цепочка в виде текста хорошо читается в терминале, но плохо фильтруется и учитывается позже, для чего предназначено хранилище отчетов (log storage).

### Структурированные отчеты могут быть плохими

Структурированная запись может содержать все поля, но по-прежнему ничего не объяснять. Вот реалистичная запись, написанная способом, который используют многие обработчики:

```javascript
log.error({
  operation: 'loadCustomer',
  requestId: 'req-123',
  error: { message: 'Database unavailable' }
}, 'request failed')
```

Pino записывает ее в таком же виде:

```javascripton
{"level":50,"operation":"loadCustomer","requestId":"req-123","error":{"message":"Database unavailable"},"msg":"request failed"}
```

Контекст поступает из приложения, которое предоставляет название операции и идентификатор запроса. Ошибка добавляет одну строку, а причина, код и стек пропадают. Сравните запись из дочернего логера, который содержит контекст приложения и сериализатора, сохраняющего ошибку. Вывод сокращен до первого уровня причины:

```javascript
const log = logger.child({ requestId: 'req-123', operation: 'loadCustomer' })

log.error({ err }, 'request failed')
```

```javascripton
{
  "level": 50,
  "requestId": "req-123",
  "operation": "loadCustomer",
  "err": { "type": "Error", "message": "Unable to load customer", "cause": { "...": "as in the previous record" } },
  "msg": "request failed"
}
```

Два вида контекста отвечают на разные вопросы. ИД запроса и название операции находят каждую строку, принадлежащую одному запросу, а коды внутри ошибки говорят, что произошло и имеет ли смысл повторять операцию. Стек, даже длинный, говорит, где произошла ошибка, и ничего - о запросе. В ["Ваш console.log обманывает вас"](https://blog.gaborkoos.com/posts/2026-06-28-Your-Console-Is-Lying-to_You/#what-happened-in-production) приводятся те же аргументы для отладки в производственной среде, где необходимы поля, доступные для запросов, и идентификаторы корреляции.

### Больше информации не всегда лучше

Дефолтный сериализатор Pino копирует каждое перечислимое собственное свойство ошибки в запись. Ошибка, содержащая упавший запрос, показывает, что это означает:

```javascript
const leaky = new Error('Export failed')
leaky.url = 'https://api.example.com/export?token=abc123'
leaky.headers = { authorization: 'Bearer secret-token', accept: 'application/json' }
leaky.query = "SELECT * FROM users WHERE email = 'alice@example.com'"

logger.error({ err: leaky }, 'export failed')
```

```javascripton
{"level":50,"err":{"type":"Error","message":"Export failed","stack":"...","url":"https://api.example.com/export?token=abc123","headers":{"authorization":"Bearer secret-token","accept":"application/json"},"query":"SELECT * FROM users WHERE email = 'alice@example.com'"},"msg":"export failed"}
```

В отчете содержатся токен, заголовок авторизации и персональные данные. [Настройка "redact"](https://github.com/pinojs/pino/blob/main/docs/api.md#opt-redact) Pino заменяет значения по указанным путям, и с `redact: ['err.headers.authorization', 'err.url']` эти два значения становятся `[Redacted]`. `query` остается в запросе, поскольку редактирование удаляет только указанные имена и сохраняет все остальное. Утечка (leak) происходит из-за свойства, о котором никто не подумал, и `query`, добавленное в ошибку, вызывает такую утечку.

Список разрешенных полей отменяет значение по умолчанию. Этот сериализатор присваивает имена полям, которые могут быть записаны в лог:

```javascript
const allow = (e) => ({ type: e.name, message: e.message, code: e.code, stack: e.stack })

const logger = pino({ serializers: { err: allow } })
```

С ним запись содержит `type`, `message` и `stack` для той же ошибки и ничего больше, поскольку `code` был `undefined`, а `url`, `headers` и `query` не были указаны. Цена - разрешенный список должен содержать все, что хочет команда, включая цепочку причин, или она также пропадет.

Размер - другая сторона того же решения. Цепочка из семи ошибок с четырьмя кадрами каждая дает запись размером 2,490 байт с дефолтным сериализатором Pino и 2,694 байтов с `errWithCause`, оба содержат 28 строк кадров, один набор на уровень. Каждая обертка в реальном приложении имеет собственный стек, эти стеки часто повторяют одинаковые кадры, поэтому глубокая цепочка увеличивает объем текста, который логируется для одной ошибки.

Успешное логирование доказывает лишь, что что-то было зафиксировано. Объясняет ли запись ошибку, зависит от логера, ключа ошибки, сериализатора и структуры, которую он сохраняет. Рассмотрев, как информация скрывается в процессе логирования, последний шаг - определить, что сохранять.

## Сохранение ошибки, а не только сообщения

В предыдущих разделах не было найдено механизма, позволяющего сохранить ошибку в неизменном виде, а также не был найден единственный правильный способ сериализации, передачи и логирования такой ошибки. В этом разделе полученные результаты применяются на практике без использования фреймворка. Ошибка локализуется в источнике, разделяются решения, принимаемые разными читателями (readers), и создается небольшая функция, извлекающая данные, необходимые для формирования информативной записи.

### Сохранение ошибки в `cause`

В разделе о причине (cause) было показано, что обертка без `cause` приводит к потере исходной ошибки. Шаблон, позволяющий этого избежать, очень краток:

```javascript
async function loadCustomer(id) {
  try {
    return await repository.find(id)
  } catch (cause) {
    throw new Error('Unable to retrieve customer', { cause })
  }
}
```

Обертка оправдана, когда она знает что-то, чего не знает нижележащий слой, например, операцию, идентификатор или значение ошибки для бизнеса. Когда слою нечего добавить, обертка лишь увеличивает цепочку и стек. Функция, которой нужно выполнить очистку и затем обработать сбой, может повторно выбросить перехваченную ошибку, а функция без очистки не нуждается в блоке `try` совсем. Единственное правило, которое должно соблюдаться во всех случаях, - новая ошибка, создаваемая в блоке `catch`, должно получать перехваченное значение в виде `cause`.

### Отделение обработки от диагностики

Три читателя (readers) хотят разные вещи от ошибки. Код, обрабатывающий ошибку, решает, следует ли повторить операцию, восстановить состояние, передать ошибку дальше или остановить выполнение программы. Диагностическая запись собирает достаточно информации для анализа ошибки в будущем. Презентация решает, что показывать логеру, клиенту API или пользователю. Это не должно зависеть от одного общего представления ошибки.

Логике повторов нужен стабильный код, но не нужен стек. Он читает код через цепочку с помощью функции `causeChain` из раздела о причине (cause), чтобы обертка не скрыла ее:

```javascript
const RETRYABLE = new Set(['ECONNREFUSED', 'ETIMEDOUT'])

const isRetryable = (err) => [...causeChain(err)].some((e) => RETRYABLE.has(e?.code))
```

Обертка с ошибкой драйвера в самом низу цепочки возвращает `true`, а ошибка без указанных кодов - `false`, а выброшенная строка возвращает `false` без выброса исключения. Запись, которая отправляется в лог, требует стека и вложенных причин, а API-клиенту не нужно ни то, ни другое, как показано в разделе об HTTP. Функция, которая пытается обработать все три случая, выдает результат, слишком большой для одного читателя и слишком маленький для другого.

### Определение минимального диагностического представления

Диагностическая запись нуждается в функции извлечения с четким контрактом. Ее входным значением может быть что угодно, поскольку блок `catch` принимает любые значения. Ее результат - обычные данные, которые может записать `JSON.stringify`, с соблюдением следующих правил:

- в нее записывается `type`, `name`, `message` и `code` ошибки, а также `stack` при наличии
- в нее копируются кастомные поля, только явно указанные вызывающим, и только примитивные значения
- учитывается цепочка `cause`, члены `errors`, а для `SuppressedError` как `error`, так и `suppressed`, сохраняются все связи
- посещенные объекты помечаются, обход останавливается на определенной глубине и количестве членов
- читаются только свойства с данными, геттеры не вызываются

```javascript
export function describeError(value, { fields = [], maxDepth = 5, maxMembers = 20 } = {}) {
  const seen = new WeakSet()

  // Читаем только свойства с данными, геттеры не вызываются
  const read = (obj, key) => {
    for (let o = obj; o; o = Object.getPrototypeOf(o)) {
      const d = Object.getOwnPropertyDescriptor(o, key)
      if (d) return 'value' in d ? d.value : undefined
    }
  }
  const own = (obj, key) => {
    const d = Object.getOwnPropertyDescriptor(obj, key)
    return d && 'value' in d ? d.value : undefined
  }
  const safe = (v) => {
    if (typeof v === 'string') return v.length 200 ? v.slice(0, 200) + '…' : v
    if (typeof v === 'bigint') return `${v}n`
    if (v === null || ['number', 'boolean', 'undefined'].includes(typeof v)) return v
    return `[${typeof v}]`
  }

  function walk(v, depth) {
    if (v === null || (typeof v !== 'object' && typeof v !== 'function')) {
      return { type: v === null ? 'null' : typeof v, value: safe(v) }
    }
    const type = read(v, 'constructor')?.name ?? 'Object'
    if (seen.has(v)) return { type, seen: true, message: safe(read(v, 'message')) }
    if (depth= maxDepth) return { type, truncated: 'depth' }
    seen.add(v)

    const node = { type, name: safe(read(v, 'name')), message: safe(read(v, 'message')) }
    const code = read(v, 'code')
    if (code !== undefined) node.code = safe(code)

    if (v instanceof Error) {
      try { if (typeof v.stack === 'string') node.stack = v.stack } catch {}
    }
    const meta = {}
    for (const key of fields) {
      const field = read(v, key)
      if (field !== undefined) meta[key] = safe(field)
    }
    if (Object.keys(meta).length) node.meta = meta

    if (Object.hasOwn(v, 'cause')) node.cause = walk(own(v, 'cause'), depth + 1)

    const errors = own(v, 'errors')
    if (Array.isArray(errors)) {
      node.errors = errors.slice(0, maxMembers).map((e) => walk(e, depth + 1))
      if (errors.length maxMembers) node.omittedErrors = errors.length - maxMembers
    }
    if (node.name === 'SuppressedError') {
      node.error = walk(own(v, 'error'), depth + 1)
      node.suppressed = walk(own(v, 'suppressed'), depth + 1)
    }
    return node
  }

  return walk(value, 0)
}
```

Функция тестировалась на ошибках из предыдущих разделов в Node.js 24.2.0. Обертка с `DatabaseError` и ошибкой драйвера, с `fields: ['query']`, возвращается в виде следующего дерева, где каждый узел содержит строку `stack`, которая здесь опущена:

```javascripton
{
  "type": "Error",
  "name": "Error",
  "message": "Unable to load customer",
  "stack": "...",
  "cause": {
    "type": "DatabaseError",
    "name": "DatabaseError",
    "message": "Database query failed",
    "code": "DB_FAILED",
    "stack": "...",
    "meta": { "query": "SELECT 1" },
    "cause": {
      "type": "Error",
      "name": "Error",
      "message": "connect ECONNREFUSED 10.0.0.5:5432",
      "code": "ECONNREFUSED",
      "stack": "..."
    }
  }
}
```

Дерево группы из раздела о нескольких ошибках возвращается с `cause` и `errors`, вложенная группа содержит двух членов. `SuppressedError` из примера об очистке содержит узел `node` для ошибки `close` и узел `suppressed` для ошибки запроса. Цикл между `a` и `b` разрешается в `{ "type": "Error", "seen": true, "message": "a" }`, где каждая цепочка указывает назад, ошибка, которая является собственной причиной, разрешается похожим образом, в группе, содержащей две одинаковые ошибки, вторая пропускается.

Выбрасываемые значения из первого раздела также разрешаются в записи. Строка `'plain string'` становится `{ "type": "string", "value": "plain string" }`, `null` - `{ "type": "null", "value": null }`, обычный объект с `message`, `code` и `password` - `{ "type": "Object", "message": "failed", "code": "E_FAIL" }`, поскольку `password` не указан в `fields`. `BigInt` в именованном поле становится строкой `10n` и не приводит к ошибке в `JSON.stringify`. Ошибка с перечислимым геттером и именованным полем, поддерживаемым геттером, разрешается в запись без обоих типов геттеров, и геттеры не выполняются. Цепочка из 9 ошибок с `maxDepth: 3` заканчивается на третьем уровне с `{ "type": "Error", "truncated": "depth" }`. Группа из 5 членов и `maxMembers: 2` отображается с двумя членами и `"omittedErrors": 3`.

### Ограничения должны быть явными

Эта запись содержит диагностические данные. Она не позволяет восстановить исходную ошибку, поскольку исходный объект в ней отсутствует, и она не содержит прототипа, поэтому ничто не делает ее экземпляром класса, вызвавшего ошибку. Она описывает стек, созданный одним из движков, а стек не является полной историей выполнения, как было показано в соответствующем разделе. Она исключает поля, специфичные для движка, такие как `fileName` или `sourceURL`, и считывает только свойства данных полей, которые указал вызывающий, поэтому любой прикрепленный объект с поведением поступает в качестве заполнителя. Она не делает запись переносимой между средами выполнения, поскольку стек из Firefox имеет другой формат, чем стек, созданный V8, и тексты `message` для одной и той же ошибки различаются между движками.

Функция также принимает собственные решения. Она обрезает строки после 200 символов, сохраняет стеки целыми и игнорирует геттеры. Это те решения, которые команда должна принимать явно, поскольку каждое из них удаляет некоторую информацию ради более надежной записи.

### Возвращение к начальному примеру

Ошибка из начала статьи, `new Error('Connection failed', { cause: new Error('ECONNREFUSED') })`, разрешается тремя способами. Обычный `JSON.stringify` дает:

```javascripton
{}
```

Pino 10.4.0 с дефолтными настройками, получивший `{ err }`, дает такую запись (кадры опущены):

```javascripton
{"level":50,"err":{"type":"Error","message":"Connection failed: ECONNREFUSED","stack":"Error: Connection failed\n    at ...\ncaused by: Error: ECONNREFUSED\n    at ..."},"msg":"request failed"}
```

Winston 3.19.0 с дефолтным форматом, получивший ошибку в качестве аргумента, дает `{"level":"error"}`.

Наша функция дает следующее (кадры опущены):

```javascripton
{
  "type": "Error",
  "name": "Error",
  "message": "Connection failed",
  "stack": "Error: Connection failed\n    at ...",
  "cause": {
    "type": "Error",
    "name": "Error",
    "message": "ECONNREFUSED",
    "stack": "Error: ECONNREFUSED\n    at ..."
  }
}
```

Наивный результат ничего не сохраняет. Дефолтный Winston сохраняет уровень, но ничего об ошибке. Запись Pino содержит оба сообщения и оба стека, объединенных в одно `message` и одно `stack`, а `cause` существует только как текст внутри них. Наша функция сохраняет ту же информацию в виде полей, при этом сообщение и стек каждой ошибки находятся на своем месте, а причина представлена узлом, к которому может обращаться запрос. Сбой, который первоначально отображался как пустой объект, теперь поступает вместе со своим контекстом.

## Главный вывод

`Error` - это объект, представляющий собой информацию о сбое в одной из сред выполнения JavaScript. Трассировка стека, запись в журнале, сериализованный объект и ответ об ошибке API - разные представления этого сбоя. Они не взаимозаменяемы, и ни один из них не содержит всей информации, известной исходной ошибке.

В JavaScript существует множество других мест, где абстракция обещает больше, чем выполняет:

- [Ваш Debounce вас обманывает](https://blog.gaborkoos.com/posts/2026-03-28-Your-Debounce-Is-Lying-to-You/)
- [Ваша Throttling вас обманывает](https://blog.gaborkoos.com/posts/2026-03-31-Your-Throttling-Is-Lying-to-You/)
- [Ваш HTTP-клиент вас обманывает](https://blog.gaborkoos.com/posts/2026-04-19-Your-HTTP-Client-Is-Lying-to-You/)
- [Ваша рекурсия вас обманывает](https://blog.gaborkoos.com/posts/2026-05-09-Your-Recursion-Is-Lying-to-You/)
- [Ваш менеджер пакетов вас обманывает](https://blog.gaborkoos.com/posts/2026-06-11-Your-Package-Manager-Is-Lying-to-You/)
- [Ваш console.log вас обманывает](https://blog.gaborkoos.com/posts/2026-06-28-Your-Console-Is-Lying-to_You/)
- [Ваш JS Date вас обманывает](https://blog.gaborkoos.com/posts/2026-07-21-Your-JS-Date-Is-Lying-to-You/)
- [Ваш JSON вас обманывает](https://blog.gaborkoos.com/posts/2026-08-03-Your-JSON-Is-Lying-to-You/)
- [Ваши модули вас обманывают](https://blog.gaborkoos.com/posts/2026-08-14-Your-Modules-Are-Lying-to-You/)
- [Ваш typeof вас обманывает](https://blog.gaborkoos.com/posts/2026-09-04-Your-typeof-Is-Lying-to-You/)
