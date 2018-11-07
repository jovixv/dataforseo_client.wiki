# Get duplicate pages

Original docs can be found at https://docs.dataforseo.com/#get-duplicate-pages

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetDuplicatePages;


$DFSClient = new DFSClient('login','password');
$model     = new GetDuplicatePages();
$task_id   = '5454654';

$completed = $model->setExtraToRequestUrl(task_id)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
