The `QueryBuilder` class allows to build up a query using its methods. It uses `$wpdb` in its core to build and execute the queries. 

## Instantiate

In order to use the class, this must be instantiated into a variable; requires to use php's `use` statement at the beginning of the script:

```php
use TenQuality\WP\Database\QueryBuilder;
```

### With constructor

Default:
```php
$builder = new QueryBuilder();
```

Using an ID to identify the query (which can be later use for wordpress hooks):
```php
$builder = new QueryBuilder( 'my_query' );
```

### With static constructor
Default:
```php
$builder = QueryBuilder::create();
```

Using an ID:
```php
$builder = QueryBuilder::create( 'my_query' );
```