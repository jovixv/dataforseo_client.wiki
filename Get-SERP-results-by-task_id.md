# Get SERP results by task_id

Original docs can be found at https://docs.dataforseo.com/?php#search-volume-for-keyword

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\SERP_API\GetSerpResultsByTaskId;

$DFSClient = new DFSClient('Your Login','Your password');
$model   = new GetSerpResultsByTaskId();
$task_id = 100;

$completed = $model->setExtraToRequestUrl($task_id)->get(); // if you want add task_id, use ->setExtraToRequestUrl($task_id);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}

```
