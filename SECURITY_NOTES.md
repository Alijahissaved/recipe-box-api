# Security baseline

- 2026-12-22: Anonymous GET /recipes returned all recipes, including one with `"is_public": false` (id: 3, "Secret family hot sauce").
- 2026-12-22: Anonymous PATCH /recipes/3 successfully changed the "Secret family hot sauce" recipe to a public "Totally Not Secret Sauce" ketchup recipe.


