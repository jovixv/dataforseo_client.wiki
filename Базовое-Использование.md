
**В данном wiki, используется такое понятие как модель, модель представляется собой класс реализующий функционал запроса к api. Для примера была взята модель RelatedKeywords из KeywordFinder**


_**Step 1.**_

Первое что нам нужно сделать, это добавить основной класс DFSClient и выбранной вами модели в пространство имен. 

```php
use DFSClient\DFSClient;
use DFSClient\Models\KeywordsFinderApi\Related_Keywords\RelatedKeywords;
 ```

_**Step 2.**_ 
Необходимо инициализировать наши объекты. 

**В конструкторе DFSClient вы обязаны указать логин и пароль для доступа к api, это обязательные аргументы.**

```php
 $DFSClient = new DFSClient('SET Your Login', 'SET Your Password'); // Инициализация клиента
 $model     = new RelatedKeywords(); //инициализация нужной вам модели. 
```
Step 3. 
После инициализации модели вы можете ее использовать, как билдер, все доступные параметры можете найти в документации [Builder](http://test.com)

Метод **->setOpt('field','param')**  задает параметры которые требует dfsAPI для запроса, иными словами задает payload.
Первый аргумент, это имя параметра, второй его значения. Значения могут быть, int, string, array. Необходимые имена параметров для выбранного вами Api-endpoint вы сможете найти на https://docs.dataforseo.com

Meтод **-get()** это метод, который выполняет сам запрос к api, обрабатывает данные и отдает вам [ResponseCollection](http://test.com). Прошу заметить **get** **не является** "**методом http запроса.**" Это внутренний метод, для получения данных. 

```php
$completed  = $model->setOpt('keyword','big data')
    ->setOpt('language', 'en')
    ->setOpt('country_code', 'US')
    ->setOpt('depth', 2)
    ->get();
```
_**Step 3**_

Третий шаг заключается, в проверке успешности запроса. 

```php
if (!$completed->isSuccessFul())
    dd($completed);
```

_**Step 4**_

После того как запрос выполнен успешно, вы можете обрабатывать ваши данные, которые уже получены. 
Исходя из описанного кода выше, вы имеете переменную $completed, которая хранит в себе объект ResponseCollection. 

**ВНИМАНИЕ** 

ResponseCollection по себе является простым объектом реализующим Traversable - ItteratorAgregate, и все настроено таким образом, что если вы будете итерировать вашу переменную $completed как описано ниже, внутри цикла вы получаете **основные данные** из response dataforseo api. На первый взгляд это кажется магически и не понятно. Но просто представьте что во время прохождения цикла по этой переменной она ставится массивом с основным результатом, в тот момент когда данная переменная не итерируется вы можете обращаться с ней как с объектом,при этом объект сформирован из json ответа. Вот что я имею ввиду, любое api DataForSeo в своих ответах возвращает, status, что бы получить статус вы можете сделать так:

```php
$completed->status  // получит статус, который находит в json ответе DataForSeo
$completed->results_time // получит время выполнения, которое находилось в json ответе DataForSeo
```
Как я уже говорил, за пример было Взято api-endpoint RelatedKeywords. Ответ этого api имеет такую схему. 

```json
{
    "status": "ok",
    "results_time": "0.5441 sec.",
    "results_count": 1,
    "results": {
        "11913049": {
            "post_id": "11913049",
            "task_id": 12937,
            "meta": {
                "keyword": "mountain house",
                "depth": 2,
                "limit": 1,
                "offset": 0,
                "orderby": "cpc,desc",
                "total_count": 71,
                "result_count": 1
            },
            "related": [
                {
                    "key": "freeze dried food reviews",
                    "country_code": "US",
                    "language": "en",
                    "search_volume": 50,
                    "competition": 1,
                    "cpc": 6.746295,
                    "history": [
                       ...
                    ]
                }
            ]
        }
    }
}
```

Когда вы итерируете $completed в цикле foreach, получается так, как будто бы он смотрит в 
```json
            "related": [
                {
                    "key": "freeze dried food reviews",
                    "country_code": "US",
                    "language": "en",
                    "search_volume": 50,
                    "competition": 1,
                    "cpc": 6.746295,
                    "history": [
                       ...
                    ]
                }
            ]
```

Вот так выглядит сама итерация. 

```php
foreach ($completed as $key=>$item) {
    dump($item);
}
```


Вот так выглядит весь код:

```php

require_once '../../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\KeywordsFinderApi\Related_Keywords\RelatedKeywords;

$DFSClient = new DFSClient('SET your password','SET your password');
$model     = new RelatedKeywords();

$completed  = $model->setOpt('keyword','big data')
    ->setOpt('language', 'en')
    ->setOpt('country_code', 'US')
    ->setOpt('depth', 2)
    ->get();


if (!$completed->isSuccessFul())
    dd($completed);

dd($completed);
// you can call property as described below
echo 'status: '       .$completed->status        ."<br>";
echo 'results_time: ' .$completed->results_time  ."<br>";
echo 'results_count: '.$completed->results_count ."<br>";

foreach ($completed as $key=>$item) {
    dump($item);
}
```