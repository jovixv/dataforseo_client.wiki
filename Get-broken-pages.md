# Get broken pages

Original docs can be found at https://docs.dataforseo.com/#get-broken-pages

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetBrokenPages;


$DFSClient = new DFSClient('login','password');
$model     = new GetBrokenPages();

$completed = $model->setExtraToRequestUrl()->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
