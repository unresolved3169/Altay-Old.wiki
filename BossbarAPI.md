Bossbar API

Altay's bossbar api is very simple! Lets read the blog.

How can i create a Bossbar?

`$bossbar = new Bossbar();`

How can i set health percent of Bossbar?

`// first value: current health percent`

`// second value: maximum health percent (this a optional option)`

`$bossbar->setHealthPercent(1, 1); // this fulls the bossbar`

How can i set/change title of Bossbar?

`$bossbar->setTitle("test");`

Show bossbar to a player:

`$bossbar->showTo($player);`

Hide bossbar from a player:

`$bossbar->hideFrom($player);`

if you changed title or health percent of bassbar, you should send a update to player, so you must use this:

`$bossbar->updateFor($player);`

End.

This is very simple :)