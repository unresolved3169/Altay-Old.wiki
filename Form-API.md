Welcome to the Altay's form api (fork of pmmp)    
This wiki is written for **noob** devs

### Form Types

- MenuForm (buttons, title and description)
- CustomForm (dropdown, slider, stepslider, label, input, title and description)
- ModalForm (yes button, no button, title, description)
- ServerSettingsForm (like CustomForm, additional formicon)

### Namespaces of Files (for noobs):

```php
use pocketmine\form\Form;
use pocketmine\form\MenuForm;
use pocketmine\form\CustomForm;
use pocketmine\form\ModalForm;
use pocketmine\form\ServerSettingsForm;
use pocketmine\form\element\Dropdown;
use pocketmine\form\element\Slider;
use pocketmine\form\element\StepSlider;
use pocketmine\form\element\Input;
use pocketmine\form\FormIcon;
use pocketmine\form\element\Label;
use pocketmine\form\element\FormElement;
```

## Creating a MenuForm:

```php
$buttons = [];
$buttons[] = new MenuOption("text of button");
$form = new class("Title", "Description", $buttons) extends MenuForm{

    public function onSubmit(Player $player) : ?Form{ // response part of form
        //you can get selected button with MenuForm::getSelectedOption() function
        // also you can use MenuForm::getSelectedOptionIndex() function for get index of selected option.
        // like this:
        if($this->getSelectedOption()->getText() === "text of button") {
             // ...    
        }
        return null; // if you want send a form after this form, you should return it, except that one return null.
    }
};
```