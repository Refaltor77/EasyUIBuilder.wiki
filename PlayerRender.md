# PlayerRender

Pre-built player skin viewer extending Bedrock's `start.skin_viewer_panel`.

## Creation

```php
use refaltor\ui\elements\utils\PlayerRender;

$player = PlayerRender::create("my_player_render");
```

## Complete Example

```php
$player = PlayerRender::create("player_skin")
    ->setSize(80, 120)
    ->setAnchorFrom(Element::ANCHOR_LEFT_MIDDLE)
    ->setAnchorTo(Element::ANCHOR_LEFT_MIDDLE)
    ->setOffset(20, 0);

$mainPanel->addChild($player);
```

## See Also

- [[Element]] — Base class
- [[CustomRender]] — More renderers (paper_doll, inventory_item, etc.)
