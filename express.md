# :mortar_board: express

С помощью **`express`** создаем объект приложения класса **`EventEmitter`**

~~~js
const express = require('express')
const app = express()
~~~

Посмотрим на него внимательнее

~~~console
{ [EventEmitter: app]
    domain: undefined,
    _events: { mount: [Function: onmount] },
    _maxListeners: undefined,
    setMaxListeners: [Function: setMaxListeners],
    getMaxListeners: [Function: getMaxListeners],
    emit: [Function: emit],
    addListener: [Function: addListener],
    on: [Function: addListener],
    prependListener: [Function: prependListener],
    once: [Function: once],
    prependOnceListener: [Function: prependOnceListener],
    removeListener: [Function: removeListener],
    removeAllListeners: [Function: removeAllListeners],
    listeners: [Function: listeners],
    listenerCount: [Function: listenerCount],
    eventNames: [Function: eventNames],
    init: [Function: init],
    defaultConfiguration: [Function: defaultConfiguration],
    lazyrouter: [Function: lazyrouter],
    handle: [Function: handle],
    use: [Function: use],
    route: [Function: route],
    engine: [Function: engine],
    param: [Function: param],
    set: [Function: set],
    path: [Function: path],
    enabled: [Function: enabled],
    disabled: [Function: disabled],
    enable: [Function: enable],
    disable: [Function: disable],
    acl: [Function],
    bind: [Function],
    checkout: [Function],
    connect: [Function],
    copy: [Function],
    delete: [Function],
    get: [Function],
    head: [Function],
    link: [Function],
    lock: [Function],
    'm-search': [Function],
    merge: [Function],
    mkactivity: [Function],
    mkcalendar: [Function],
    mkcol: [Function],
    move: [Function],
    notify: [Function],
    options: [Function],
    patch: [Function],
    post: [Function],
    propfind: [Function],
    proppatch: [Function],
    purge: [Function],
    put: [Function],
    rebind: [Function],
    report: [Function],
    search: [Function],
    source: [Function],
    subscribe: [Function],
    trace: [Function],
    unbind: [Function],
    unlink: [Function],
    unlock: [Function],
    unsubscribe: [Function],
    all: [Function: all],
    del: [Function],
    render: [Function: render],
    listen: [Function: listen],
    request: IncomingMessage { app: [Circular] },
    response: ServerResponse { app: [Circular] },
    cache: {},
    engines: {},
    settings: { ... },
    _eventsCount: 1,
    locals: { ... },
    mountpath: '/',
    _router: { [Function: router]
        params: {},
        _params: [],
        caseSensitive: false,
        mergeParams: undefined,
        strict: false,
        stack: [ [Object], [Object], [Object] ]
    }
}
~~~

__________________________________________________

## :mortar_board: EventEmitter

Как уже было упомянуто, **`express`**-приложение является объектом класса **`EventEmitter`**, т.е. может эмитировать события

Для этого у него есть метод **_`emit`_**

Легко заметить, что приложение **`express`** располагает развитой мощной системой работы с событиями

Естественно, объект приложения может прослушивать события, и для этого у него есть методы 

* **_`addListener`_**
* **_`on`_**
* **_`prependListener`_**


_________________________________________________________

## :mortar_board: Server

Мы видим, что у объекта **`app`** есть метод **_`listen`_**

а так же свойства

* **_`request`_**
* **_`response`_**

Методу **_`listen`_** передается аргумент _`port`_ - номер порта, который будет слушать приложение

Таким образом создается сервер 

~~~js
const server = app.listen( port )
~~~