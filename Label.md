# Label

Text display element with font customization.

## Creation

```php
use refaltor\ui\elements\Label;

$label = Label::create("my_label", "Hello World!");
```

## Properties

### Font Size

```php
$label->setFontSize(Label::FONT_SMALL);       // Small text
$label->setFontSize(Label::FONT_NORMAL);       // Default size
$label->setFontSize(Label::FONT_LARGE);        // Large text
$label->setFontSize(Label::FONT_EXTRA_LARGE);  // Extra large
```

### Font Type

```php
$label->setFontType(Label::TYPE_DEFAULT);       // Standard font
$label->setFontType(Label::TYPE_RUNE);          // Enchanting runes
$label->setFontType(Label::TYPE_UNICODE);       // Unicode font
$label->setFontType(Label::TYPE_SMOOTH);        // Smooth font
$label->setFontType(Label::TYPE_MINECRAFT_TEN); // MinecraftTen (title font)
```

### Font Scale

```php
$label->setFontScaleFactor(2.0); // Scale text by 2x
```

### Shadow

```php
$label->setShadow();       // Enable shadow
$label->setShadow(false);  // Disable shadow
```

### Color

```php
use refaltor\ui\colors\BasicColor;

$label->setColor(BasicColor::yellow());
$label->setColor(BasicColor::rgb(0.5, 0.8, 0.2));
$label->setColor([1.0, 0.0, 0.0]); // Direct RGB array
```

## Complete Example

```php
$title = Label::create("game_title", "My Game")
    ->setFontSize(Label::FONT_EXTRA_LARGE)
    ->setFontType(Label::TYPE_MINECRAFT_TEN)
    ->setFontScaleFactor(1.5)
    ->setShadow()
    ->setColor(BasicColor::yellow())
    ->setAnchorFrom(Element::ANCHOR_TOP_MIDDLE)
    ->setAnchorTo(Element::ANCHOR_TOP_MIDDLE)
    ->setOffset(0, 10);

$root->addElement($title);
```

## With Bindings

```php
// Dynamic text from game data
$playerName = Label::create("name", "#localplayername")
    ->addBinding(Binding::global("#localplayername"))
    ->setColor(BasicColor::white());
```

## See Also

- [[Element]] — Base class properties
- [[BasicColor]] — Color utilities
- [[Binding]] — Dynamic text binding
