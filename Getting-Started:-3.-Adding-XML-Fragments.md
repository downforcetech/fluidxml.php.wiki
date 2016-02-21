Sometimes XML/XHTML comes from legacy templating systems or external sources. In those cases the raw XML fragment can be injected directly into the document.

```php
$book->add('cover', true)
        ->add(<<<XML
              <h1>The Theory Of Everything</h1>
              <img src="http://goo.gl/kO3Iov"/>
XML
);
```


> **Pro Tip**:<br/>
> The XML fragment doesn't need necessarily a root node, as in the example above.

<p align="right">
    <b><a href="https://github.com/servo-php/fluidxml/wiki/Getting-Started:-4.-XPath-Queries">4. XPath Queries 〉</a></b>
</p>