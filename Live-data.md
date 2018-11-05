# Search Volume for Keyword - Live Data

Оригинальные доки: [Original DFS Docs](https://docs.dataforseo.com/?php#search-volume-for-keyword)

В многих API DataForSeo используется вариация одиночного массива в payload, но в некоторых случаях вам может потребоваться добавить несколько массивов в payload с использование postID или без него. Примеры как это сделать будут описаны ниже. 

**Внимание**
Каждая модель имеет ряд своих конфигураций, для определения можно ли в этой модели использовать несколько массивов в payload используется свойство $isSupportedMerge, если вы пытаетесь использовать несколько массивов где это запрещено вы получите Exeption or die. 

### Пример использование, с одним массивом в payload.

Метод: **get()** - выполняет запрос к api и возвращает объект [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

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


**Внимание.**

Обратите внимание что метод **get()**  как в предыдущем примере **не используется**, вместо него используется статический вызов ::getAfterMerge() , **а первый вызов setOpt() должен быть статический.**

Метод: **::getAfterMerge($pool)** - создает единый payload из списка объектов,  выполняет одиночный запрос к api, где payload содержит массивы c postId или без, и возвращает объект [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

### Пример использование, с несколькими массивами в payload.. 

```php
$DFSClient = new DFSClient('igrolan@gmail.com','8CKHKXM8YnGoFJfr');
$model     = new SearchVolumeForKeywordLive();

$pool=[]; // array with objects. 

for($i=0; $i<3; $i++){
  $pool[] = $model::setOpt('key', 'seo'.$i) // seo0,seo1,seo2.
        ->setOpt('loc_name_canonical', 'United States' )
        ->setOpt('language', 'en');
       //->setPostId($i); - you can use postId method, if you want send custom id for payload array.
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