FluidXML provides an easy way to import existing XML documents from a variety of formats.

The resulting object is a `FluidXml` instance filled with the XML of the imported document.

* **XML String**<br/>
  ```php
$xml = <<<XML
<?xml version="1.0" encoding="UTF-8"?>
<html>
    <head/>
    <body/>
</html>
XML;
```
> Concise syntax
> ```php
> $doc = fluidxml($xml);
> ```
> Extended syntax
> ```php
> $doc = new FluidXml($xml);
> ```

* **XML File**<br/>
> Concise syntax
> ```php
> $doc = fluidify('path/to/file.xml');
> ```
> Extended syntax
> ```php
> $doc = FluidXml::load('path/to/file.xml');
> ```

* **DOMDocument**<br/>
> Concise syntax
> ```php
> $doc = fluidxml($domdocument);        // $domdocument is an instance of DOMDocument/DOMNodeList/DOMNode.
> ```
> Extended syntax
> ```php
> $doc = new FluidXml($domdocument);    // $domdocument is an instance of DOMDocument/DOMNodeList/DOMNode.
> ```

* **SimpleXMLElement**<br/>
> Concise syntax
> ```php
> $doc = fluidxml($simplexml);          // $simplexml is an instance of SimpleXMLElement.
> ```
> Extended syntax
> ```php
> $doc = new FluidXml($simplexml);      // $simplexml is an instance of SimpleXMLElement.
> ```

Existing XML documents instances can be injected in any point of the FluidXML document.

```php
$doc = fluidxml();

$doc->add($dom)                     // A DOMDocument/DOMNode/DOMNodeList instance.
    ->add($simplexml)               // A SimpleXMLElement instance.
    ->add($fluidxml)                // A FluidXml instance.
    ->add($fluidxml->query('//p')); // A FluidXml query instance.
```

Crazy things are possible too using arrays and I will not stop you from doing them.

```php
$doc->add([ 'dom'    => $dom,
            'simple' => $simplexml,
            'file'   => fluidify('path/to/file.xml') ]);
```

<p align="right">
    <b><a href="https://github.com/servo-php/fluidxml/wiki/Getting-Started:-12.-Where-To-Go-Next">12. Where To Go Next 〉</a></b>
</p>