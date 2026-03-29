# Binding

Data binding system to connect UI elements to game data.

## Creation

```php
use refaltor\ui\components\Binding;
```

Bindings are attached to elements, not standalone.

## Factory Methods

### Global Binding

Reads a global game property:

```php
Binding::global("#title_text");
Binding::global("#title_text", "#title_text"); // With override
```

### View Binding

Evaluates an expression and maps to a target property:

```php
Binding::view("(#title_text = 'MY_SCREEN')", "#visible");
```

### Collection Binding

Reads from a collection (grid items, button lists):

```php
Binding::collection("#form_button_text", "form_buttons");
Binding::collection("#item_id", "inventory_items", "#item_id_aux");
```

### Collection Details

```php
Binding::collectionDetails("form_buttons");
```

### Visibility Shorthand

```php
Binding::visibility("(#title_text = 'SHOW')");
// Equivalent to: Binding::view("(#title_text = 'SHOW')", "#visible")
```

## Binding Types

| Constant | Value | Use |
|----------|-------|-----|
| `TYPE_GLOBAL` | `global` | Game-wide properties |
| `TYPE_VIEW` | `view` | Expression evaluation |
| `TYPE_COLLECTION` | `collection` | Collection item data |
| `TYPE_COLLECTION_DETAILS` | `collection_details` | Collection metadata |
| `TYPE_NONE` | `none` | No dynamic binding |

## Binding Conditions

| Constant | Value | Behavior |
|----------|-------|----------|
| `CONDITION_ALWAYS` | `always` | Update every frame (default) |
| `CONDITION_ONCE` | `once` | Update once at creation |
| `CONDITION_VISIBLE` | `visible` | Update when visible |
| `CONDITION_ALWAYS_WHEN_VISIBLE` | `always_when_visible` | Every frame when visible |
| `CONDITION_VISIBILITY_CHANGED` | `visibility_changed` | When visibility changes |
| `CONDITION_NONE` | `none` | Never update |

## Advanced Properties

```php
$binding = new Binding();
$binding->setBindingType(Binding::TYPE_VIEW);
$binding->setBindingName("#property");
$binding->setBindingNameOverride("#text");
$binding->setBindingCollectionName("items");
$binding->setBindingCondition(Binding::CONDITION_ONCE);
$binding->setSourceControlName("other_element");
$binding->setSourcePropertyName("#value");
$binding->setTargetPropertyName("#text");
$binding->setResolveSimdOperations(true);
```

## Attaching to Elements

```php
// Single binding
$label->addBinding(Binding::global("#localplayername"));

// Multiple bindings
$label->addBindings([
    Binding::global("#title_text", "#title_text"),
    Binding::visibility("(#title_text = 'SHOW')"),
]);

// Shorthand visibility on any element
$panel->setVisible("(#title_text = 'MY_SCREEN')");
```

## Common Binding Names

| Name | Type | Description |
|------|------|-------------|
| `#title_text` | string | Server form title |
| `#localplayername` | string | Local player name |
| `#form_button_text` | string | Button text (collection) |
| `#form_button_length` | int | Number of buttons |
| `#visible` | bool | Element visibility |
| `#enabled` | bool | Element enabled |
| `#text` | string | Dynamic text |
| `#texture` | string | Dynamic texture |
| `#color` | array | Dynamic color |
| `#clip_ratio` | float | Clip progress |
| `#item_id_aux` | int | Item ID in slot |
| `#toggle_state` | bool | Toggle state |
| `#collection_length` | int | Collection size |

## Complete Example

```php
// Player name with global binding
$name = Label::create("player_name", "#localplayername")
    ->addBinding(Binding::global("#localplayername"))
    ->setColor(BasicColor::white());

// Conditional visibility panel
$panel = Panel::create("secret_panel")
    ->setSize(200, 100)
    ->addBinding(Binding::visibility("(#title_text = 'SECRET')"));

// Read from another element
$mirror = Label::create("mirror_text", "")
    ->addBinding(
        (new Binding())
            ->setBindingType(Binding::TYPE_VIEW)
            ->setSourceControlName("player_name")
            ->setSourcePropertyName("#localplayername")
            ->setTargetPropertyName("#text")
    );

// Binding that updates only once
$static = Label::create("static_value", "#some_value")
    ->addBinding(
        Binding::global("#some_value")
            ->setBindingCondition(Binding::CONDITION_ONCE)
    );
```

## See Also

- [[Element]] — Where bindings are attached
- [[Variable]] — Conditional values
- [[Animation]] — Animated properties
