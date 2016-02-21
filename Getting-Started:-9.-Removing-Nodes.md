Removing a node is just a matter of querying.

```php
$food->remove('//egg');     // Removes all the eggs.
```

Which is the same of

```php
$food->query('//egg')->remove();        // Removes all the eggs.
```

Querying and removing with relative XPaths/CSS-Selectors can be done too.

```php
$food->query('/doc')->remove('egg');    // Removes all the eggs.
```

> **Pro Tip**:<br/>
> `->remove(...$xpath)` accepts the same arguments of `->query(...$xpath)`.<br/>
> This means that, like `->query()`, even `->remove()` accepts multiple queries.<br/>
> ```php
> $food->remove('//fruit', '//pasta', '//pizza');
> ```

<p align="right">
    <b><a href="https://github.com/servo-php/fluidxml/wiki/Getting-Started:-10.-Exporting">10. Exporting 〉</a></b>
</p>