**The plugin adds the ability to create cigarettes and vapes, as well as a nicotine addiction system that tracks the player's nicotine level, tolerance, and addiction.**

### **Why this plugin?**

The plugin allows you to create custom cigarettes, vapes, and additional items, with full configuration through configuration files.

Cigarettes have a limited lifetime and gradually disappear from the player's inventory. Each use decreases the cigarette's remaining lifetime. Vapes have a specific number of puffs, which can be refilled using items specified in the configuration. For both cigarettes and vapes, you can also configure model changes based on the remaining resource.

**Crafting and Items**

The plugin allows you to create custom recipes and additional items.

ItemsAdder is also supported, but it is completely optional. ItemsAdder items can be used, for example:

* as an item returned after using a cigarette (e.g. a cigarette butt);
* to refill vape puffs;
* to light cigarettes.

ItemsAdder items cannot be used directly in the plugin's recipes. However, there is a workaround described in the **Recipes** section.

**Nicotine Addiction System**

The plugin tracks several player parameters:

* Nicotine — the current amount of nicotine in the player's body;
* Tolerance — the level of adaptation to nicotine;
* Addiction — the level of developed addiction.

Based on these parameters, you can configure custom withdrawal levels.

For each level, you can specify conditions such as:

* `min_addiction: 90`
* `min_tolerance: 50`
* `max_nicotine: 10`

When withdrawal occurs, the plugin can:

* display a random message from a predefined list in the ActionBar;
* apply specified potion effects.

For more information about configuring nicotine, addiction, and withdrawal, see the corresponding sections of the wiki.

**Configuration**

Most of the plugin's features can be configured through configuration files. This allows you to create custom cigarettes, vapes, recipes, additional items, and nicotine withdrawal levels without modifying the source code.
