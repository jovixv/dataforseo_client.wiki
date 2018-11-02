
Since you used a composer to install the library, make sure the **autoload.php** file is connected. 

That's how it can be done:
```php 
 require_once 'pathToYourVendor/autoload.php'; 
```

You can skip this step if the **autoload.php** file had already been connected in your scripts.  