## Adding a new Enemy

1. Create a new Java class in the `combatgame.entities.enemies` package, named after the enemy you want to add.
1. Edit the class declaration so that it extends the `Enemy` class.
1. Add a constructor that calls the `Enemy` constructor using `super`.
1. Implement your custom enemy logic by overriding the `performCombatAction(Player player)` method.
1. Create an instance of your new enemy class in the `ENEMY_LIST` array in `App.java`.

### Example

1. Create a new Java class in the `combatgame.entities.enemies` package, named after the enemy you want to add.

```Java
package combatgame.entities.enemies;

public class EvilWizard {

}
```

2. Edit the class declaration so that it extends the `Enemy` class.

```Java
package combatgame.entities.enemies;

public class EvilWizard extends Enemy {

}
```

3. Add a constructor that calls the `Enemy` constructor using `super`.

```Java
package combatgame.entities.enemies;

public class EvilWizard extends Enemy {
    private static final String DEFAULT_NAME = "evil wizard";

    private static final int DEFAULT_STARTING_HEALTH = 12;

    public EvilWizard() {
        super(DEFAULT_NAME, DEFAULT_STARTING_HEALTH);
    }
}
```

4. Implement your custom enemy logic by overriding the `performCombatAction(Player player)` method.

```Java
package combatgame.entities.enemies;

import combatgame.entities.player.Player;

public class EvilWizard extends Enemy {
    private static final String DEFAULT_NAME = "evil wizard";

    private static final int DEFAULT_STARTING_HEALTH = 12;

    private static final int FIREBALL_DAMAGE = 4;

    public EvilWizard() {
        super(DEFAULT_NAME, DEFAULT_STARTING_HEALTH);
    }

    @Override
    public void performCombatAction(Player player) {
        System.out.println(String.format("The %s launches a fireball at you! It hits both of you!", this.name));
        player.takeDamage(FIREBALL_DAMAGE);
        this.takeDamage(FIREBALL_DAMAGE);
    }
}
```

5. Create an instance of your new enemy class in the `ENEMY_LIST` array in `App.java`.

```Java
// App.java:

...

import combatgame.entities.enemies.EvilWizard;

public class App
{
    /**
     * The list of enemies for the player to fight, in order of appearance.
     */
    private static final Enemy[] ENEMY_LIST = new Enemy[]{
        // TODO: Add your custom Enemy subclasses here.
        new EvilWizard()
    };

...
```


## Adding a new Item

1. Create a new Java class in the `combatgame.items` package, named after the item you want to add.
1. Edit the class declaration so that it extends the `Item` class.
1. Add a constructor that calls the `Item` constructor using `super`.
1. Implement your custom item logic by overriding the `use(Player player, Enemy enemy)` method.
1. Create an instance of your new item class in the `PLAYER_STARTING_ITEMS` array in `App.java`.

### Example

1. Create a new Java class in the `combatgame.items` package, named after the item you want to add.

```Java
package combatgame.items;

public class FireBomb {

}
```

2. Edit the class declaration so that it extends the `Item` class.

```Java
package combatgame.items;

public class FireBomb extends Item {

}
```

3. Add a constructor that calls the `Item` constructor using `super`.

```Java
package combatgame.items;

public class FireBomb extends Item {
    private static final String DEFAULT_NAME = "fire bomb";

    private static final String DEFAULT_DESCRIPTION = "A bomb that can be thrown at an enemy, dealing some damage.";

    public FireBomb() {
        super(DEFAULT_NAME, DEFAULT_DESCRIPTION);
    }
}
```

4. Implement your custom item logic by overriding the `use(Player player, Enemy enemy)` method.

```Java
package combatgame.items;

import combatgame.entities.player.Player;
import combatgame.entities.enemies.Enemy;

public class FireBomb extends Item {
    private static final String DEFAULT_NAME = "fire bomb";

    private static final String DEFAULT_DESCRIPTION = "A bomb that can be thrown at an enemy, dealing some damage.";

    private static final int DEFAULT_DAMAGE = 5;

    public FireBomb() {
        super(DEFAULT_NAME, DEFAULT_DESCRIPTION);
    }

    @Override
    public void use(Player player, Enemy enemy) {
        System.out.println(String.format("You toss a %s at the %s!", this.name, enemy.name));
        enemy.takeDamage(DEFAULT_DAMAGE);
    }
}
```

5. Create an instance of your new item class in the `PLAYER_STARTING_ITEMS` array in `App.java`.

```Java
// App.java:

...

import combatgame.items.FireBomb;

public class App
{

...

    /**
     * The list of items that start in the player's inventory.
     */
    private static final Item[] PLAYER_STARTING_ITEMS = new Item[] {
        // TODO: Add any items you want the player to start with here.
        new FireBomb()
    };

...
```
