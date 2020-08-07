## Serialize a simple value object
```php
use CNastasi\Serializer\Serializer\SimpleValueObjectSerializer;
use CNastasi\Example\Age;

$serializer = new SimpleValueObjectSerializer();

// $result === 37
$result = $serializer->serialize(new Age(37));
```

## Serialize a composite value object

## Serialize a collection

## Serialize a generic value object