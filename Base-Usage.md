
**In this Wiki we refer to the concept of the model, which constitutes a class that implements the functionality of an API request. Examples were drawn from the RelatedKeywords model of the KeywordFinder API. 


_**Step 1.**_

First things first, we have to copy the main class DFSClient from any model and add it to the namespace.

```php
use DFSClient\DFSClient;
use DFSClient\Models\KeywordsFinderApi\Related_Keywords\RelatedKeywords;
 ```

_**Step 2.**_ 
You'll need to initialize objects.

**You must specify your DataForSEO credentials in the DFSClient constructor. Login and password are compulsory to access APIs involved.**

```php
 $DFSClient = new DFSClient('SET Your Login', 'SET Your Password'); // Client's initialization
 $model     = new RelatedKeywords(); //initialization of the needed model. 
```
Step 3. 
After model's initialization, you can use it as a builder -- all available parameters are available in the documentation.  [Builder](http://test.com)

Method **->setOpt('field','param')**  sets the parameters required by DFSapi to make a request; in other words it sets a payload.
The first argument is the parameter's name, the second is its values. Values can be int, string, array. Names of parameters which are necessary for the chosen API-endpoint can be found at https://docs.dataforseo.com. 

Method **-get()** handles request to the api, processes data and provides you with [ResponseCollection](http://test.com). Please, notice that **get** **is not** "**the http request method.**" It's the internal method used for data retrieval. 

```php
$completed  = $model->setOpt('keyword','big data')
    ->setOpt('language', 'en')
    ->setOpt('country_code', 'US')
    ->setOpt('depth', 2)
    ->get();
```
_**Step 3**_

The third step is to verify the request's success. 

```php
if (!$completed->isSuccessFul())
    dd($completed);
```

_**Step 4**_

Upon the successful completion of the request, you can process the obtained data. 
From the code described above, you have the $completed variable, which stores the ResponseCollection object. 

**ATTENTION** 

ResponseCollection is a simple object implementing the Traversable - ItteratorAgregate. Everything is configured in such a way that if you iterate the $completed variable as described below, you will get **main data** from the response of dataforseoapi. At the first glance it may seem a little sophisticated. Но просто представьте что во время прохождения цикла по этой переменной она ставится массивом с основным результатом, в тот момент когда данная переменная не итерируется вы можете обращаться с ней как с объектом,при этом объект сформирован из json ответа. Вот что я имею ввиду, любое api DataForSeo в своих ответах возвращает, status, что бы получить статус вы можете сделать так:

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