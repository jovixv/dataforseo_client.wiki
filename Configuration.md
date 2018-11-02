```php
  public function __get($name)
    {
        if (!$model = $this->app->getModel($name))
            throw new \Exception('Dynamic property, not found. Or DFSClient property does not exist');

        return $model;
    }
