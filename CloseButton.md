# CloseButton

Pre-built close button extending Bedrock's `common_dialogs.common_close_button_holder`.

## Creation

```php
use refaltor\ui\elements\utils\CloseButton;

$close = CloseButton::create("my_close_button");
```

## Properties

```php
$close->setDefaultTextureButton("textures/ui/close_default");
$close->setHoverTextureButton("textures/ui/close_hover");
$close->setPressedTextureButton("textures/ui/close_pressed");
```

## Complete Example

```php
$close = CloseButton::create("close_btn")
    ->setAnchorFrom(Element::ANCHOR_TOP_RIGHT)
    ->setAnchorTo(Element::ANCHOR_TOP_RIGHT)
    ->setOffset(-5, 5);

$mainPanel->addChild($close);
```

## See Also

- [[Element]] — Base class
- [[Button]] — Custom buttons
