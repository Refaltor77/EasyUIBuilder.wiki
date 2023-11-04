![label](https://github.com/GoldRush-developpement/EasyUIBuilder/blob/main/img/label.png)

## What is a Label?
A label is a form element used to display text with specific attributes such as color, size, or font type.

## How to Create a Label on My Root Builder? 🔥
1. Instantiate the label :
```PHP
$label = Label::create("label_test", "Hello EasyUIBuilder !");
```
2. Set the desired properties:
```PHP
// Set the text of the Label
$label->setText($text);

// Set the font size of the Label
$label->setFontSize($fontSize);

// Set the font scale factor of the Label
$label->setFontScaleFactor($fontScaleFactor);

// Enable or disable shadow for the Label
$label->setShadow(true); // Enable shadow
$label->setShadow(false); // Disable shadow

// Set the color of the Label
$label->setColor($color);

// Set the font type of the Label
$label->setFontType($fontType);

# # Other functions are useful, but it's up to you to discover them!
```
3. Ajouter le label a mon root
```PHP
# Add the label to my root:
$root->addElement($label);
```