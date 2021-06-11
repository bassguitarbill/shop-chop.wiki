A `Meal` is a collection of 1 or more `Recipe`s, plus a `name`.
A object that encapsulates "What should we have for dinner tonight?".
Roast chicken thighs + frozen broccoli + egg noodles

A `Recipe` is a `ShoppingRecipe`, plus an optional `CookingRecipe`, plus a `name`.
Some recipes don't need cooking ingredients (frozen broccoli), but everything needs to be shopped for.

A `CookingRecipe` is a list of ingredients (`string`), plus a list of steps (`string`), plus a URL.
This should be a human-readable recipe to be used during cooking.

A `ShoppingRecipe` is a list of `IngredientAmount`s.
This should be a list of ingredients that can be consolidated into a shopping list.

An `IngredientAmount` is an `Ingredient`, plus a quantity (`number`), plus an optional descriptor (`string`).

An `Ingredient` is a name (`string`), plus a unit (`string`), plus a `Category`, plus a staple indicator (`boolean`).
The staple indicator indicates something you probably won't need to specifically shop for (salt, pepper, oil).

A `Category` is a name (`string`), plus an order (`number`).
This indicates where in the supermarket an item can be found, and what order you tend to go through the supermarket.

A `MealList` is a list of `Meal`s.
Okay

A `ShoppingList` is a list of `ShoppingItems`.
This can be generated from a `MealList`, or it can be created manually, or it can be created by combining two different `ShoppingList`s.
This will be used during shopping.

A `ShoppingItem` is an `IngredientAmount`, plus a checked indicator (`boolean`).
What is it, and is it in the cart yet?