Welcome to the Altay's form api (spoon of pmmp)

### Form Types

- MenuForm (buttons, title and description)
- CustomForm (dropdown, slider, stepslider, label, input, title and description)
- ModalForm (yes button, no button, title, description)
- ServerSettingsForm (like CustomForm, additional formicon)

## Creating a MenuForm:

```php
$buttons = [];
$buttons[] = new MenuOption("text of button");
$form = new class("Title", "Description", $buttons) extends MenuForm{};
```