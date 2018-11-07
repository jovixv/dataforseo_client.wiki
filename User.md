# Get User

Original docs can be found at https://docs.dataforseo.com/#user

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
Use DFSClient\Models\CommonApi\User;


$DFSClient = new DFSClient('login','password');
$model     = new User();

$completed = $model->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
