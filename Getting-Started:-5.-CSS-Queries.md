XPath is very powerful but CSS Selectors are more concise sometimes.

> Concise syntax
> ```php
> $eggs   = $food('egg');
> $fruits = $food('fruit[price="expensive"');
> ```

> Extended syntax
> ```php
> $eggs   = $food->query('egg');
> $fruits = $food->query('fruit[price="expensive"]');
> ```

> **Pro Tip**:<br/>
> Like for XPath, `query()` supports a variable number of CSS queries.
> In addition, XPaths and CSS Selectors can be mixed in the same query.
> ```php
> $food('//title', 'chapters > chapter');
> ```

The supported CSS selectors are:
* `#id`
* `.class`
* `E[attr="val"]`
* `*`
* `:root`
* `namespace|E`
* `E E`
* `E > E`
* `E + E`
* `E ~ E`
* `E , E`

> **Note**:<br/>
> Remember that CSS selectors are translated internally to XPath and this operation adds some overhead. If you need **the best performances possible**, go with XPath.

<p align="right">
    <b><a href="https://github.com/servo-php/fluidxml/wiki/Getting-Started:-6.-Iterating-And-Filtering">6. Iterating And Filtering 〉</a></b>
</p>