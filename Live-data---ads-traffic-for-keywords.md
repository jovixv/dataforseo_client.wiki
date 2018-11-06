# Ads Traffic for Keywords - Live Data

Original docs can be found at https://docs.dataforseo.com/#ads-traffic-for-keywords

Many APIs of DataForSEO are incorporating the variation of a single array in the payload, but in some cases, you may need adding several arrays to the payload with postID or without it. Examples of how to do that are described below. 

**Attention** 
Each model holds a set of its own configurations. The $isSupportedMerge property applies to determine whether several arrays can be used in the payload of the particular model. If you try using several arrays where it's not possible, you'll receive an Exception or die. 

### Use case with a single array in the payload.

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\KeywordsDataApi\Ads_Traffic_For_Keywords\AdsTrafficForKeywordsLive;

$DFSClient = new DFSClient('login','password');
$model = new AdsTrafficForKeywordsLive();

$completed = $model->setOpt('language','en')
    ->setOpt('loc_name_canonical', 'United States')
    ->setOpt('bid', 100.00)
    ->setOpt('match', 'exact')
    ->setOpt('keys', ['seo', 'seo tools', 'traffic for keywords seo'])
    ->get();

if (!$completed->isSuccessful())
    dd($completed);


// you can call property as described below
echo 'status: '       .$completed->status        ."<br>";
echo 'task_id: '      .$completed->task_id       ."<br>";
echo 'results_time: ' .$completed->results_time  ."<br>";
echo 'results_count: '.$completed->results_count ."<br>";

foreach ($completed as $key=>$item) {
    dump($item);
}
```
