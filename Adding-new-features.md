## Adding a new Enemy

1. Create a new Java class in the `combatgame.entities.enemies` package, named after the enemy you want to add.
1. Edit the class declaration so that it extends the `Enemy` class.
1. Add a constructor that calls the `Enemy` constructor using `super`.
1. Implement your custom enemy logic by overriding the `performCombatAction(Player)` method.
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
    public void performCombatAction(Player player)
    {
        System.out.println(String.format("The %s launches a fireball at you! It hits both of you!", NAME));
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