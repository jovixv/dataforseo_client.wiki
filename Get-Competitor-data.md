# Get Competitor data

Original docs can be found at https://docs.dataforseo.com/#competitor-info


Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\CompetitorDataApi\CompetitorInfo;

$DFSClient = new DFSClient('Login','password');
$model   = new CompetitorInfo();

$completed = $model->setExtraToRequestUrl('keywordfox.com')->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}

```