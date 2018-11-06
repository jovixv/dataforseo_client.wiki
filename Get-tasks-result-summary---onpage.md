# Get tasks result summary   onpage

Original docs can be found at https://docs.dataforseo.com/#get-task-result-summary

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetTaskResultSummary;


$DFSClient = new DFSClient('login','password');
$model     = new GetTaskResultSummary();

$task_id = '4343646';
$completed = $model->setExtraToRequestUrl($task_id)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
