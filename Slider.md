# Slider

Value cursor element for settings (volume, brightness, FOV, etc.).

## Creation

```php
use refaltor\ui\elements\Slider;

$slider = Slider::create("my_slider");
```

## Properties

### Core

```php
$slider->setSliderName("slider_volume");       // Identifier
$slider->setSliderDirection("horizontal");      // horizontal | vertical
$slider->setSliderSteps(20);                    // Number of steps
$slider->setDefaultControlValue(0.8);           // Default value (0.0 - 1.0)
$slider->setSliderTimeout(0.3);                 // Repeat delay
$slider->setSliderSelectOnHover(true);          // Select on hover
```

### Buttons

```php
$slider->setSliderTrackButton("button.menu_select");      // Track click
$slider->setSliderSmallDecreaseButton("button.menu_left"); // Decrease
$slider->setSliderSmallIncreaseButton("button.menu_right"); // Increase
```

### Visual Controls

```php
$slider->setBackgroundControl("slider_bg");
$slider->setBackgroundHoverControl("slider_bg_hover");
$slider->setProgressControl("slider_progress");
$slider->setProgressHoverControl("slider_progress_hover");
$slider->setSliderBoxControl("slider_thumb");
$slider->setSliderBoxHoverControl("slider_thumb_hover");
$slider->setSliderBoxLockedControl("slider_thumb_locked");
$slider->setSliderBoxIndeterminateControl("slider_indeterminate");
```

### Collection

```php
$slider->setSliderCollectionName("sliders"); // For collection-based sliders
```

## Complete Example

```php
$volumeSlider = Slider::create("volume_slider")
    ->setSliderName("slider_volume")
    ->setSliderDirection("horizontal")
    ->setSliderSteps(20)
    ->setDefaultControlValue(0.8)
    ->setSliderTrackButton("button.menu_select")
    ->setSize(280, 20);
```

## Vertical Slider

```php
$vertSlider = Slider::create("vert_slider")
    ->setSliderName("slider_vertical")
    ->setSliderDirection("vertical")
    ->setSliderSteps(10)
    ->setDefaultControlValue(0.5)
    ->setSize(20, 120);
```

## See Also

- [[Element]] — Base class
- [[Binding]] — Bind slider value
