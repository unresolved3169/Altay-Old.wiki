### Bossbar API

Altay's bossbar api is very simple! Lets read the blog.

#### How can I create a Bossbar?

```php
$bossbar = new Bossbar();
```

#### How can I set health percent of Bossbar?

```php
$currentHealth = 1;
$maxHealth = 1; // optional
$bossbar->setHealthPercent($currentHealth, $maxHealth); // this fulls the bossbar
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

**NOTE:** If you changed title or health percent of bassbar, you should send a update to player, so you must use this:

```php
$bossbar->updateFor($player);
```

End.

Yup, that's it. It's that simple 😄 .