The [QueryBuilder](https://github.com/10quality/wp-query-builder/wiki/Query-Builder) class provides various methods (similar to *SQL* statements) to build a query.

## How to build

Every method in the class can be used in chain to provide a consistent and clean code or can be used independently to provide versatility when building complex queries.

```php
// Single method calling
$builder = QueryBuilder::create();
$builder->select( '*' );
$builder->from( 'table_name' );

// Chaining
$builder = QueryBuilder::create()
    ->select( '*' )
    ->from( 'table_name' );
```

## Build Statements

### Select Statement

`select( $statement )`

| Parameter | Type | Description |
| --- | --- | --- |
| *$statement* | `string` | Select SQL statement. |

Usage sample:
```php
$builder->select( 'column_a' )
    ->select( 'min(column_b) as `minimum`' )
    ->select( 'case column_a = 1 then column_b else table_b.id end as `case`' );
```

### From Statement

`from( $from, $add_prefix = true )`

| Parameter | Type | Description |
| --- | --- | --- |
| *$from* | `string` | From SQL statement. |
| *$add_prefix* | `bool` | Flag that inidicates if DB prefix should be added at the beginning of the statement. Default: `true` |

Usage sample:
```php
$builder->select( 'ta.*' )
    ->from( 'table_a as `ta`' );
```
*NOTE:* The previous statement will add the prefix to `table_a`. For example, if the configured prefix is *wp_*, the table name used in the built query would be `wp_table_a`.

No prefix usage sample:
```php
$builder->select( 'tc.*' )
    ->from( $other_prefix . 'table_c as `tc`', false );
```
*NOTE:* The previous statement will not add the prefix to `table_c`, instead, it is using a variable containing other custom prefix. For example, if `$other_prefix` value is *other_*, the table name used in the built query would be `other_table_c`.

