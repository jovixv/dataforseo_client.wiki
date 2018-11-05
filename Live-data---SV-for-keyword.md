# Search Volume for Keyword - Live Data

Original docs can be found at https://docs.dataforseo.com/?php#search-volume-for-keyword

Many APIs of DataForSEO are incorporating the variation of a single array in the payload, but in some cases, you may need adding several arrays to the payload with postID or without it. Examples of how to do that are described below. 

**Attention** 
Each model holds a set of its own configurations. The $isSupportedMerge property applies to determine whether several arrays can be used in the payload of the particular model. If you try using several arrays where it's not possible, you'll receive an Exception or die. 

### Use case with a single array in the payload.

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\KeywordsDataApi\Search_Volume_for_Keyword\SearchVolumeForKeywordLive;


$DFSClient = new DFSClient('Your Login','Your Password');
$model     = new SearchVolumeForKeywordLive();

$completed = $model->setOpt('key', 'seo')
    ->setOpt('loc_name_canonical', 'United States' )
    ->setOpt('language', 'en')
    ->get();

if (!$completed->isSuccessful())
    dd($completed);

// you can call property as described below
echo 'status: '.$completed->status.'<br>';

foreach ($completed as $key=>$item){
    dump($item);
}
```

**Attention**
Please notice that the **get()** method **isn't used**. The static call ::getAfterMerge() is used instead. Note that **the first setOpt() call should be static**

Method: **::getAfterMerge($pool)** - creates a single payload out of the list of objects, makes a single call to the API, whereas the payload contains arrays with postIds or without, and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

### Use case with several arrays in the payload.

```php
$DFSClient = new DFSClient('SET Your Login','SET Your Login');
$model     = new SearchVolumeForKeywordLive();

$pool=[]; // array with objects. 

for($i=0; $i<3; $i++){
  $pool[] = $model::setOpt('key', 'seo'.$i) // seo0,seo1,seo2.
        ->setOpt('loc_name_canonical', 'United States' )
        ->setOpt('language', 'en');
       //->setPostId($i); - you can use postId method, if you want set custom id for each array in payload.
}

// run request to api. 
$completed = SearchVolumeForKeywordLive::getAfterMerge($pool);

if (!$completed->isSuccessful())
    dd($completed);

// you can call property as described below
echo 'status: '.$completed->status.'<br>';

foreach ($completed as $key=>$item){
    dump($item);
}
```        