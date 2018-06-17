### Bossbar API

Altay's bossbar api is very simple! Lets read the blog.

#### How can I create a Bossbar?

```php
$title = "title"; // optional, default value: Altay Bossbar API
$currentHealth = 1; // optional, default value: 1
$maxHealth = 1; // optional, default value: 1
$bossbar = new Bossbar($title, $currentHealth, $maxHealth);
```

#### How can I set/change health percent of Bossbar?

```php
$currentHealth = 1;
$maxHealth = 1; // optional
$bossbar->setHealthPercent($currentHealth, $maxHealth); // fill this bossbar
```

#### How can I set/change title of Bossbar?

```php
$bossbar->setTitle("test");
```

#### Show bossbar to a player:

```php
$bossbar->showTo($player);
```

#### Hide bossbar from a player:

```php
$bossbar->hideFrom($player);
```

**NOTE:** If you changed title or health percent of bossbar, you should update bossbar to all viewers, so you can use this
```php
$bossbar->updateForAll();
```

**Other Funtions of Bossbar:**
```php
$bossbar->getTitle(); // type: string , gets title
$bossbar->getHealthPercent(); // type: float , gets current health percentage
$bossbar->getMaxHealthPercent(); // type: float , gets maximum health percentage
$bossbar->getViewers(); // type: array , gets viewers of bossbar
```

End.

Yup, that's it. It's that simple 😄 .