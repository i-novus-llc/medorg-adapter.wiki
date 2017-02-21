# Описание интеграционного API
Информационное взаимодействие с веб-сервисом осуществляется по протоколу HTTPS с помощью обычных HTTP-запросов.

Для идентификации пользователя используется Basic Authentication.

## RESTful API
### Обращение потребителя к адаптеру для получения id принятого в обработку сообщения
Целевой метод: **/rest/sendDocument**
#### Параметры запроса
* **oid** - OID медицинского учреждения.
* **service** - Имя подсистемы и целевого метода. Указывается в формате target.method, где target - имя подсистемы, method - имя метода подсистемы.
* **document** - Документ, кодированный в base64, который передается целевому методу для обработки. Описание формата документов приведено в [ФРМР. Описание интеграционных профилей](http://portal.egisz.rosminzdrav.ru/materials/483) и [ФРМО. Описание интеграционных профилей](http://portal.egisz.rosminzdrav.ru/materials/481).
* **callbackUrl** - url сервиса потребителя, для доставки результирующего сообщения адаптером.

В параметре endPoint запроса, потребитель передает адрес сервиса ИПС, который необходимо вызвать. Пример строки-запроса:
`https://medorg.i-novus.ru/medorg-adapter/rest/sendDocument?endPoint=http://ips-test.rosminzdrav.ru/57234d87b0838`

#### Пример запроса
`POST https://medorg.i-novus.ru/medorg-adapter/rest/sendDocument?endPoint=http://ips-test.rosminzdrav.ru/57234d87b0838 HTTP/1.1`

`Accept-Encoding: gzip,deflate`

`Content-Type: application/x-www-form-urlencoded;charset=UTF-8`

`Content-Length: ...`

`Host: medorg.i-novus.ru`

`Connection: Keep-Alive`

`User-Agent: Apache-HttpClient/4.1.1 (java 1.5)`

`Authorization: Basic .......`

`oid=1.2.643.5.1.13.13.12.2.77.9211&service=mo.read&document=PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiIHN0YW5kYWxvbmU9InllcyI%2FPg0KPGVtcHR5Lz4%3D&callbackUrl=https%3A%2F%2Ftasks.i-novus.ru%2FCallback`

#### Пример ответа

`HTTP/1.1 200 OK`

`Server: nginx/1.9.9`

`Date: Wed, 01 Feb 2017 10:53:52 GMT`

`Content-Type: application/xml;charset=UTF-8`

`Content-Length: 142`

`Connection: keep-alive`

`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`

`<content>`

`<success>true</success>`

`<id>4d30ab7e-1576-4b1d-acc3-babe74ab944a</id>`

`</content>`

## Вызов сервиса потребителя для доставки результирующего сообщения адаптером
#### Пример запроса

`POST https://tasks.i-novus.ru/Callback HTTP/1.1`

`Accept-Encoding: gzip,deflate`

`Content-Type: application/xml;charset=UTF-8`

`Content-Length: 227`

`Host: tasks.i-novus.ru`

`Connection: Keep-Alive`

`User-Agent: Apache-HttpClient/4.1.1 (java 1.5)`

`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`

`<content>`

`<success>true</success>`

`<id>4d30ab7e-1576-4b1d-acc3-babe74ab944a</id>`

`<oid>1.2.643.5.1.13.13.12.2.77.9211</oid>`

`<response>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRG......</response>`

`</content>`

#### Пример ответа
`HTTP/1.1 200 OK`
или
`HTTP/1.1 202 Accepted`