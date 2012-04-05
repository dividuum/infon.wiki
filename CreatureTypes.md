# The three different creature types

Currently there are three different types of Creatures in infon. Each one of them has different abilities.

Every new bot starts at type 0. The abilities of the different bot types are listed below.

### type 0:

![](http://infon.dividuum.de/d/type0.png)

- slower than type 2 but faster than type 1. Their speed depends on their health. So if they are nearly dead, they're already slower than type 1. Exact speed is (200 + healthpoints / 16) units / second
- can hold 10.000 units of food
- 10.000 hitpoints
- can attack type 2 from a distance of 768 units.
- can convert to type 1 (using 8000 food) or type 2 (using 5000 food)
- looses 50 healthpoints / second
- can heal at a rate of 500 healthpoints / second
- can eat 800 food / second
- can feed other creatures at a rate of 400 food / second

### type 1:

![](http://infon.dividuum.de/d/type1.png)

- slowest bot type: 400 units / second
- can hold 20.000 units of food
- 20.000 hitpoints
- can attack all other types from a distance of 512 units.
- can convert to type 0 (using 8000 food)
- looses 70 healthpoints / second
- can heal at a rate of 300 healthpoints / second
- can eat 400 food / second
- can spawn new creatures of type 0. Needs 5000 food (at a rate of 2500 food / second) and 20% Health (4000 healthpoints).

### type 2:

![](http://infon.dividuum.de/d/type2.png)

- fastest bot type (800 units / second) and also able to fly (over water and also over walls)
- can hold 5.000 units of food
- 5.000 hitpoints
- can't attack
- can convert to type 0 (using 5000 food)
- looses 50 healthpoints / second
- can heal at a rate of 600 healthpoints / second
- can eat 600 units / second
- can feed other creatures at a rate of 400 food / second
