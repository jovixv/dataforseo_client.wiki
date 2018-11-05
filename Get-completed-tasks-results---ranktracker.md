# Search Volume for Keyword - Live Data

Original docs can be found at https://docs.dataforseo.com/?php#search-volume-for-keyword

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\RankTrackerApi\GetRankTasksResults;


$DFSClient = new DFSClient('Your Login','Your Password');
$model     = new GetRankTasksResults();

$completed = $model->get(); // if you want add task_id, use ->setExtraToRequestUrl($task_id);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
