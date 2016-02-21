The possibility to execute XPath queries easily is another feature of FluidXML.

> Concise syntax
> ```php
> $eggs   = $food('//egg');
> $fruits = $food('//fruit[@price="expensive"]');
> ```
> Extended syntax
> ```php
> $eggs   = $food->query('//egg');
> $fruits = $food->query('//fruit[@price="expensive"]');
```

```php
echo "We have {$eggs->size()} eggs and {$fruits->size()} expensive fruit.\n";
```

Chaining queries together with the usage of relative XPath queries gives an immense flexibility.

> Concise syntax
> ```php
> $book('//chapter')
>          ->attr('lang', 'en')
>      ->query('..')
>          ->attr('lang', 'en')
>      ->query('../title')
>          ->attr('lang', 'en');
> ```
> Extended syntax
> ```php
> $book->query('//chapter')
>           ->setAttribute('lang', 'en')
>      ->query('..')
>           ->setAttribute('lang', 'en')
>      ->query('../title')
>           ->setAttribute('lang', 'en');
> ```

Note that the query `./chapter` is a valid XPath query, but `chapter` is not; instead `chapter` is handled as a CSS selector and is translated to `//chapter` (which has a different meaning of course).

> **Pro Tip**:<br/>
> `query()` supports quering multiple XPaths. The previous example can be refactored<br/>
> using this feature.
> ```php
> $book->query('//chapter', '//chapters','/book/title')
>          ->attr('lang', 'en');
> ```

<p align="right">
    <b><a href="https://github.com/servo-php/fluidxml/wiki/Getting-Started:-4.-XPath-Queries">4. XPath Queries 〉</a></b>
</p>