# <img src="https://github.com/garevna/js-course/blob/master/images/node.png?raw=true" height="30"/> process

Этот [**глобальный объект**](process-dir "Посмотреть структуру объекта") содержит всю необходимую информацию о текущем процессе

и обеспечивает возможность его контролировать

Текущий процесс **Node.js** можно запустить консольной командой **`node`**

|<img src="https://github.com/garevna/js-course/blob/master/images/git-bush-ico.png?raw=true" height="20"/>|$ node start|
|-|-|

Таким образом мы запустили серверный скрипт **_start.js_** 

> <sup>файл **_start.js_** должен находиться в папке, в которой была запущена команда **`node`**</sup>

## Ввод и вывод

У процесса **Node.js** есть свойства 

* process.stdin
* process.stdout
* process.stderr

По умолчанию `process.stdin` и `process.stdout` связаны с терминалом ( консолью )

Используем метод `write()` объекта `process.stdout`

###### start.js

~~~js
let name = "Иван"
process.stdout.write ( `\n\nprocess> ` )
setTimeout (
    () => process.stdout
        .write ( `Привет, ${name}, как дела ?` ),
    1000
)
~~~

После запуска в консоли появится `process>`, а через секунду добавится `Привет, Иван, как дела ?`

|<img src="https://github.com/garevna/js-course/blob/master/images/git-bush-ico.png?raw=true" height="20"/>|<sup>$ node start<br>process> Привет, Иван, как дела ?</sup> |
|:-:|:-|

После чего процесс будет завершен - все выполнено, делать больше нечего

Используем событие **`exit`** процесса, чтобы сообщить о его завершении перед выходом:

###### start.js

~~~js
let name = "Иван"
process.stdout.write ( `\n\nprocess >>> ` )
setTimeout (
    () => process.stdout
        .write ( `Привет, ${name}, как дела ?` ),
    1000
)

process.on ( 'exit', () => {
    process.stdout
        .write ( '\n\nprocess >>> Все, я закончил работу\n\n' )
})
~~~

<table>
<tr>
<td>
<img src="https://github.com/garevna/js-course/blob/master/images/git-bush-ico.png?raw=true" height="20"/>
</td><td>
<pre>
$ node start<br/>
 
 
process >>> Привет, Иван, как дела ?

process >>> Все, я закончил работу



</pre></td></tr></table>

____________________________________________________________

Теперь введем в игру **`process.stdin`**

Для этого повесим обработчика события **_`data`_** на входящий поток по умолчанию 

###### start.js

~~~js
process.stdout
    .write ( 'Please, enter your name\n\n>>>' )

process.stdin.on (
    'data',
    data => process.stdout
        .write ( `Hi, ${data.toString()}\n\n` )
)
~~~

Теперь наш процесс не завершается

Сколько бы раз мы не ввели имя, в консоли каждый раз будет выводиться приветствие

Процесс не может завершиться до тех пор, пока есть хоть один активный обработчик события

Изменим ситуацию с помощью метода `process.exit()`

###### start.js

~~~js
process.stdout
    .write ( 'Please, enter your name\n\n>>>' )

process.on ( 'exit', () => {
    process.stdout
        .write ( '\n\nprocess >>> Все, я закончил работу\n\n' )
})

process.stdin.on (
    'data',
    data => {
        process.stdout
            .write ( `Hi, ${data.toString()}\n\n` )
        process.exit()
    }
)
~~~

Теперь после ввода имени и вывода приветствия процесс завершается

Перед этим выводится сообщение "Все, я закончил работу"