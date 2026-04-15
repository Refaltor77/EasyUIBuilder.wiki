# JsonValidator

Validates generated JSON UI files against Bedrock UI schema rules. Runs automatically during pack generation, or can be used standalone.

## Automatic Validation

Validation runs by default when calling `RegisterHelper::register()`. Results are printed during generation:

```
[INFO] [VALIDATION] my_screen: no issues found
```

Or when errors are found:

```
[ERROR] [VALIDATION] [my_element] Invalid value 'gigantic' for 'font_size'. Valid values: small, normal, large, extra_large
[WARNING] [VALIDATION] [my_image] Image has no 'texture' defined.
```

### Configuration

```php
$entry = new Entry();

// Disable validation
$entry->setValidationEnabled(false);

// Enable strict mode (warns about unknown properties per type)
$entry->setStrictValidation(true);
```

## Standalone Usage

```php
use refaltor\ui\validators\JsonValidator;

$validator = new JsonValidator();         // Normal mode
$validator = new JsonValidator(true);     // Strict mode

// Validate a UI file
$result = $validator->validate($jsonArray);

// Validate _ui_defs.json
$result = $validator->validateUiDefs($jsonArray);
```

## What It Validates

### Element Types

14 valid types: `panel`, `stack_panel`, `label`, `image`, `button`, `toggle`, `slider`, `edit_box`, `dropdown`, `grid`, `scroll_view`, `input_panel`, `screen`, `custom`.

### Common Properties

Anchors (9 values), size format, offset format, alpha range (0-1), layer (integer), color arrays (RGB/RGBA in 0.0-1.0).

### Type-Specific Validation

| Type | Checks |
|------|--------|
| **label** | `font_size`, `font_type`, `font_scale_factor` > 0, color array |
| **image** | `texture` defined, `texture_file_system` enum, `clip_direction`, `clip_ratio` 0-1, UV arrays |
| **grid** | `grid_dimensions` array[2], `grid_fill_direction`, `grid_rescaling_type`, `maximum_grid_items` >= 0 |
| **edit_box** | `text_type` enum, `max_length` > 0 |
| **slider** | `slider_direction` enum, `slider_steps` > 0 |
| **input_panel** | `button_mappings` structure, `mapping_type`, `input_mode_condition` |
| **custom** | `renderer` required, known renderer names |
| **scroll_view** / **stack_panel** | `orientation` enum |

### Bindings

- `binding_type` enum (global, view, collection, collection_details, none)
- `binding_condition` enum (always, once, visible, always_when_visible, visibility_changed, none)
- Required fields per type: `binding_name` for global/collection, `source_property_name` + `target_property_name` for view, `binding_collection_name` for collection/collection_details

### Animations

- `anim_type` enum (alpha, offset, size, flip_book, uv, color, wait, aseprite_flip_book, clip)
- `easing` enum (32 values)
- `duration` >= 0, `delay` >= 0
- `from`/`to` type matches animation type (number for alpha/clip, array[2] for offset/size/uv, array[3-4] for color)
- `fps` > 0 for flip_book types

### Variables

- `requires` field required
- At least one value besides `requires`

### Modifications

- `operation` enum (11 values)
- Required fields per operation type (array_name, where, target, value, control_name)

### _ui_defs.json

- `ui_defs` array required
- Entries must be strings ending in `.json`
- Duplicate detection

### Strict Mode

When enabled, unknown property names are reported as warnings per element type.

## ValidationResult

The `validate()` and `validateUiDefs()` methods return a `ValidationResult` object:

```php
$result->isValid();          // true if no errors
$result->hasErrors();        // true if errors exist
$result->hasWarnings();      // true if warnings exist
$result->getErrors();        // string[] of error messages
$result->getWarnings();      // string[] of warning messages
$result->getErrorCount();    // int
$result->getWarningCount();  // int
```

## See Also

- [[Root]] — JSON generation
- [[Modification]] — Modification validation rules
- [[Binding]] — Binding validation rules
- [[Animation]] — Animation validation rules
