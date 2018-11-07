
# Методы, доступные для использования в компоновке с Builder.

* ```->setOpt('field', 'value')``` - данные метод является сокращением к setOption, первый аргумент это поле которое использует DFS, второй его значение. 

* ```setExtraToRequestUrl($param)``` - данный метод, добавляет любое значение в url запроса. Пример, до выполнения этого метода, url был: dataforseo.com/kwrd_sv_batch_tasks_get, **после выполнения метода** становится: dataforseo.com/kwrd_sv_batch_tasks_get/$yourparam. 
```php
    public function setExtraToRequestUrl($extra)
    {
        $this->requestToFunction = $this->requestToFunction.'/'.$extra;

        return $this;
    }
```

* ```setTimeOut($newTimeout)``` - Устанавливает новый таймаут, для каждого запроса.
 ```php
    public function setTimeOut($newTimeout)
    {
        $this->timeOut = $newTimeout;

        return $this;
    }
 ```


* ```setMethod($newMethod)``` - Устанавливает метод http запроса, GET,POST, DELETE, etc.
 ```php
    public function setMethod($newMethod)
    {
        $this->method = $newMethod;

        return $this;
    }
 ```

* ```setUrl($newUrl)``` - Задает полностью новый url.
 ```php
    public function setUrl($newUrl)
    {
        $this->url = $newUrl;

        return $this;
    }
 ```

* ```setApiVersion($newVersion)``` - Задать версию api которая будет использоваться в запросе.
 ```php
    public function setApiVersion($newVersion)
    {
        $this->apiVersion = $newVersion;

        return $this;
    }
 ```

* ```setPostId($id)``` - Задать ключ для массива в payload, где ключ будет равным $id. 
 ```php
    public function setPostId($id)
    {
        $this->postId = $id;

        return $this;
    }
 ```

* ```setPathToMainData($newPath)``` - Поскольку при итерации ResponseCollection, вы получаете основные данные из запроса, вы можете самостоятельно указать путь к этим данным, после чего при итерации циклом foreach, вы сможете получить доступ к данным которые вы указали в $newPath.
 ```php
    public function setPathToMainData($newPath)
    {
        $this->pathToMainData = $newPath;

        return $this;
    }
 ```

* ``` setRequestToFunction($newRequestToFunction)``` - Имя функции, это конечный url адрес у DFSAPI. 
Пример:  https://api.dataforseo.com/v2/kwrd_sv_batch_tasks_get/$task_id, **в данном примере функцией является: kwrd_sv_batch_tasks_get**
 ```php
    public function setRequestToFunction($newRequestToFunction)
    {
        $this->requestToFunction = $newRequestToFunction;

        return $this;
    }
 ```

