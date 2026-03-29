# Dropdown

Dropdown / select menu element.

## Creation

```php
use refaltor\ui\elements\Dropdown;

$dropdown = Dropdown::create("my_dropdown");
```

## Properties

```php
$dropdown->setDropdownName("dropdown_gamemode");         // Identifier
$dropdown->setDropdownContentControl("content_panel");    // Content control
$dropdown->setDropdownArea("dropdown_area");               // Area control
$dropdown->setDropdownScrollContentPanel("scroll_panel"); // Scroll panel
```

## Adding Items

```php
$dropdown->addDropdownItem("Survival", "0");
$dropdown->addDropdownItem("Creative", "1");
$dropdown->addDropdownItem("Adventure", "2");
```

## Complete Example

```php
$gamemode = Dropdown::create("gamemode_dropdown")
    ->setDropdownName("dropdown_gamemode")
    ->setDropdownContentControl("gamemode_content")
    ->addDropdownItem("Survival", "0")
    ->addDropdownItem("Creative", "1")
    ->addDropdownItem("Adventure", "2")
    ->addDropdownItem("Spectator", "3")
    ->setSize(280, 25);
```

## With Scroll (Many Items)

```php
$language = Dropdown::create("language_dropdown")
    ->setDropdownName("dropdown_language")
    ->setDropdownContentControl("language_content")
    ->setDropdownScrollContentPanel("language_scroll")
    ->addDropdownItem("English", "en")
    ->addDropdownItem("French", "fr")
    ->addDropdownItem("Spanish", "es")
    ->addDropdownItem("German", "de")
    ->addDropdownItem("Japanese", "ja")
    ->addDropdownItem("Chinese", "zh")
    ->setSize(280, 25);
```

## See Also

- [[Element]] — Base class
- [[ScrollView]] — For long dropdown lists
