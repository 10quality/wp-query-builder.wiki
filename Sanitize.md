By default, the [QueryBuilder](https://github.com/10quality/wp-query-builder/wiki/Query-Builder) will identify the type of values passed in build methods and will apply sanitization to them.

| Build Method | Documentation |
| --- | --- |
| `join()` | [Read more](https://github.com/10quality/wp-query-builder/wiki/Build-A-Query#join-statement). |
| `where()` | [Read more](https://github.com/10quality/wp-query-builder/wiki/Build-A-Query#where-statement). |
| `keywords()` | [Read more](https://github.com/10quality/wp-query-builder/wiki/Build-A-Query#keywords-statement). |

## Supported Values

The following value types will be detected and sanitization will be applied:

| Type | Sanitize Method |
| --- | --- |
| `null` | *none*, Database `null` value is used. |
| `int` | `absint()` |
| `float` | `floatval()` |
| `string` | `sanitize_text_field()` |
| `array` | The array will be looped recursively, each value within will be sanitize independently. |

## Custom Sanitization

The `where()` and `join()` build methods allow for custom sanitize callbacks to be specified. See example:
```php
$builder->select( 'a.id' )
    ->select( 'b.name' )
    ->from( 'table_a as `a`' )
    ->join( 'table_b as `b`', [
        [
            'key'   => 'b.id',
            'value' => $b_id,
            'sanitize_callback' => 'custom_sanitize_callback',
        ],
    ] )
    ->where( [
        'a.id' => [
            'value' => $a_id,
            'sanitize_callback' => 'custom_sanitize_callback',
        ],
    ] );
```

## Remove Sanitization

The `where()` and `join()` build methods allow for sanitization to be removed. See example:
```php
$builder->select( 'a.id' )
    ->select( 'b.name' )
    ->from( 'table_a as `a`' )
    ->join( 'table_b as `b`', [
        [
            'key'   => 'b.id',
            'value' => $b_id,
            'sanitize_callback' => false,
        ],
    ] )
    ->where( [
        'a.id' => [
            'value' => $a_id,
            'sanitize_callback' => false,
        ],
    ] );
```

**NOTE**: It is recommended to remove sanitization when using `raw` statements.
