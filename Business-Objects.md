A `Meal` is a collection of 1 or more `Recipe`s, plus a `name`.

A `Recipe` is a `ShoppingRecipe`, plus an optional `CookingRecipe`, plus a `name`.

A `CookingRecipe` is a list of ingredients (`string`), plus a list of steps (`string`), plus a URL.

A `ShoppingRecipe` is a list of `IngredientAmount`s.

An `IngredientAmount` is an `Ingredient`, plus a quantity (`number`), plus an optional descriptor (`string`).

An `Ingredient` is a name (`string`), plus a unit (`string`), plus a category (`string`), plus a staple indicator (`boolean`).

A `MealList` is a list of `Meal`s
.
A `ShoppingList` is a list of `ShoppingItems`.

A `ShoppingItem` is an `IngredientAmount`, plus a checked indicator (`boolean`).