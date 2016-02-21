The document can be exported in multiple ways.

#### DOMDocument:

```php
$dom = $book->dom();
```

#### XML String:

> Concise syntax
> ```php
> $xml =(string) $book;
> ```
> Extended syntax
> ```php
> $xml = $book->xml();
> ```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<book>
  ...
</book>
```

The XML declaration can be removed from the output string too.

```php
$xml = $book->xml(true);
```

```xml
<book>
  ...
</book>
```

Not only the entire document but even only specific nodes (with their content) can be exported.

```php
$xml = $book->query('//chapter')->xml();
```

```xml
<chapter lang="en" first="">Ideas About The Universe</chapter>
<chapter lang="en" last="">The Expanding Universe</chapter>
```

#### HTML String:

```php
$html = $book->html();
```

The HTML export differs from the XML one for these aspects:
- The HTML export has a `DOCTYPE` header, the XML export has an XML declaration;
- The HTML export leaves not void tags — like `div` — open (`<div></div>`), the XML export use the void form for every empty tag.

```xml
<!DOCTYPE html>
<book>
  ...
</book>
```

The DOCTYPE declaration can be removed from the output string too.

```php
$html = $book->html(true);
```

```xml
<book>
  ...
</book>
```

As for `->xml()`, not only the entire document but even only specific nodes (with their content) can be exported.

```php
$html = $book->query('//chapter')->html();
```

```xml
<chapter lang="en" first="">Ideas About The Universe</chapter>
<chapter lang="en" last="">The Expanding Universe</chapter>
```

#### File:

```php
$book->save('book.xml');
```

As for `->xml()`, the output document can be saved without the XML declaration

```php
$book->save('book.xml', true);
```

or only specific nodes can be saved.

```php
$book->query('//chapter')
     ->save('book_chapters.xml');
```

Saving is fluent too.

```php
$book->save('book.xml')
     ->save('book_tidy.xml', true)
     ->query('//chapter')
     ->save('book_chapters.xml');
```

<p align="right">
    <b><a href="https://github.com/servo-php/fluidxml/wiki/Getting-Started:-11.-Importing">11. Importing 〉</a></b>
</p>