# Get SERP HTML completed tasks

Original docs can be found at https://docs.dataforseo.com/#get-serp-html-completed-tasks

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\SERP_API\GetSerpHtmlCompletedTasks;

$DFSClient = new DFSClient('Your Login','Your Password');
$model = new GetSerpHtmlCompletedTasks();

$completed = $model->get(); // if you want add task_id, use ->setExtraToRequestUrl($task_id);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
