Welcome to the AntiAirRandomFire wiki!

***
# **How to use it**
1. Go to mission folder and paste the sqf there.
2. In the init of the Anti-Air turret and paste:

`null = [aa, Condition , spray, wait] execVM "randomfire.sqf";`

**"aa"** = is the anti-air, if you made what say in 2. just write `this`.

**condition :** condition to start script ej. radar destroyed, if you want it starts with the mission: `true`


**spray:** gives more spray (moves target what the gunner is fire at) ideal is arround 20 or 30.

**wait:** time between shots, its random generated but this number is the most probable. it goes from 1 to 2 times this value.

***

**exaple:**
    `null = [this, true, 20, 5] execVM "randomfire.sqf";`


