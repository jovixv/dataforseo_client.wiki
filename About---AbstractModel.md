
# Methods available for use with the configuration of the Builder. 

* ```->setOpt('field', 'value')``` - this method is the abridge of setOption, where the first argument is a field used by DataForSEO, the second is its value. 

* ```setExtraToRequestUrl($param)``` - this method adds a particular value to the request's URL. For example, before executing this method, the url was: dataforseo.com/kwrd_sv_batch_tasks_get, **after executing the method** becomes: dataforseo.com/kwrd_sv_batch_tasks_get/$yourparam. 
```php
    public function setExtraToRequestUrl($extra)
    {
        $this->requestToFunction = $this->requestToFunction.'/'.$extra;

        return $this;
    }
```

* ```setTimeOut($newTimeout)``` - Sets a new timeout for each request.
 ```php
    public function setTimeOut($newTimeout)
    {
        $this->timeOut = $newTimeout;

        return $this;
    }
 ```


* ```setMethod($newMethod)``` - Sets the method of an http request: GET,POST, DELETE, etc.
 ```php
    public function setMethod($newMethod)
    {
        $this->method = $newMethod;

        return $this;
    }
 ```

* ```setUrl($newUrl)``` - Sets a completely new URL. 
 ```php
    public function setUrl($newUrl)
    {
        $this->url = $newUrl;

        return $this;
    }
 ```

* ```setApiVersion($newVersion)``` - Set a particular version of the API that will be used in the request. 
 ```php
    public function setApiVersion($newVersion)
    {
        $this->apiVersion = $newVersion;

        return $this;
    }
 ```

* ```setPostId($id)``` - Set a key for an array in the payload, where a key will be equal to the $id. 
 ```php
    public function setPostId($id)
    {
        $this->postId = $id;

        return $this;
    }
 ```

* ```setPathToMainData($newPath)``` - Since you receive all the main data for the request at the point of iteration, you can set a route to this data yourself. This way, you can access the data that you specified in the $newPath at the point of iteration by the foreach cycle. 
 ```php
    public function setPathToMainData($newPath)
    {
        $this->pathToMainData = $newPath;

        return $this;
    }
 ```

* ``` setRequestToFunction($newRequestToFunction)``` - The name of the function, this is the end url of the DFSAPI API.
Example:  https://api.dataforseo.com/v2/kwrd_sv_batch_tasks_get/$task_id, **in this example the function is kwrd_sv_batch_tasks_get**
 ```php
    public function setRequestToFunction($newRequestToFunction)
    {
        $this->requestToFunction = $newRequestToFunction;

        return $this;
    }
 ```

