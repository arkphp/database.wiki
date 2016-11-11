## Like

```php
$kw = 'keyword';
$db->builder()
    ->where('field1 LIKE :kw', [
        ':kw' => '%'.$kw.'%'
    ]);
```