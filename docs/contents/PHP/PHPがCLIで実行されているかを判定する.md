---
create_date: 2026-11-30
modificate_date: 2026-11-30
---
<https://www.php.net/manual/ja/function.php-sapi-name.php>

`php_sapi_name`を使う。  
この関数はPHPが使用しているインターフェースを返すため、  
CLI以外にも[[Apache]]やphp-fpmなど判別が可能。
```php
// CLI以外からの実行を拒否
if (php_sapi_name() !== 'cli') {
    http_response_code(403);
    exit('CLI execution only.');
}
```