# Get Competitor data

Original docs can be found at https://docs.dataforseo.com/#competitor-info

Many APIs of DataForSEO are incorporating the variation of a single array in the payload, but in some cases, you may need adding several arrays to the payload with postID or without it. Examples of how to do that are described below. 

**Attention** 
Each model holds a set of its own configurations. The $isSupportedMerge property applies to determine whether several arrays can be used in the payload of the particular model. If you try using several arrays where it's not possible, you'll receive an Exception or die. 

### Use case with a single array in the payload.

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