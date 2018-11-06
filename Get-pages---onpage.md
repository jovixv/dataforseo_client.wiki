# Get tasks status   onpage

Original docs can be found at https://docs.dataforseo.com/#get-tasks-status

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetPages;


$DFSClient = new DFSClient('login','password');
$model     = new GetPages();
$task_id = '46434';
$completed = $model->setExtraToRequestUrl($task_id)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
