# ScrollView

Scrollable container for content that exceeds the visible area.

## Creation

```php
use refaltor\ui\elements\ScrollView;

$scroll = ScrollView::create("my_scroll");
```

## Orientation

```php
$scroll->setOrientation(ScrollView::ORIENTATION_VERTICAL);   // Default
$scroll->setOrientation(ScrollView::ORIENTATION_HORIZONTAL);
```

## Properties

### Scroll Behavior

```php
$scroll->setScrollSpeed(1.5);              // Scroll speed multiplier
$scroll->setTouchMode(true);               // Enable touch scrolling
$scroll->setAlwaysListenToInput(true);     // Always capture input
$scroll->setJumpToBottomOnUpdate(true);    // Auto-scroll to bottom (chat)
$scroll->setScrollbarTrackButton(false);   // Scrollbar track clickable
```

### Scrollbar Controls

```php
$scroll->setScrollViewPort("viewport");
$scroll->setScrollContent("content");
$scroll->setScrollBarTrack("track");
$scroll->setScrollBarBox("thumb");
$scroll->setScrollBarBoxTrack("thumb_track");
$scroll->setScrollBarBoxMiddleSize(8.0);
$scroll->setScrollSize("100%");
```

## Complete Example — Vertical List

```php
$scroll = ScrollView::create("item_scroll")
    ->setOrientation(ScrollView::ORIENTATION_VERTICAL)
    ->setScrollSpeed(1.5)
    ->setTouchMode(true)
    ->setSize(250, 180)
    ->setAnchorFrom(Element::ANCHOR_CENTER)
    ->setAnchorTo(Element::ANCHOR_CENTER);

$content = StackPanel::create("scroll_items")
    ->setOrientation(OrientationHelper::VERTICAL)
    ->setCustomSize(["100%", "default"]);

for ($i = 1; $i <= 20; $i++) {
    $content->addChild(
        Label::create("item_$i", "Item #$i")
            ->setSize(240, 20)->setShadow()
    );
}

$scroll->addChild($content);
```

## Chat Window (Jump to Bottom)

```php
$chat = ScrollView::create("chat_scroll")
    ->setOrientation(ScrollView::ORIENTATION_VERTICAL)
    ->setJumpToBottomOnUpdate(true) // New messages auto-scroll
    ->setScrollSpeed(1.0)
    ->setTouchMode(true)
    ->setSize(200, 100);
```

## Horizontal Scroll

```php
$hScroll = ScrollView::create("card_scroll")
    ->setOrientation(ScrollView::ORIENTATION_HORIZONTAL)
    ->setScrollSpeed(2.0)
    ->setTouchMode(true)
    ->setSize(300, 80);

$cards = StackPanel::create("card_row")
    ->setOrientation(OrientationHelper::HORIZONTAL)
    ->setCustomSize(["default", "100%"]);

// Add cards...
$hScroll->addChild($cards);
```

## See Also

- [[Element]] — Base class
- [[Stack Panel]] — Common scroll content layout
