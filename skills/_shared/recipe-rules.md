# Shared recipe rules

Rules every recipe skill in this repo follows. Each skill's `SKILL.md` links here and adds only what is specific to it. Change a shared rule here, once.

## Reading the source

- Read the whole source, including a URL or attachment. When a blog post and its recipe card disagree (times, quantities), follow the card, and use the printable version when there is one (`/wprm_print/...` on WordPress recipe sites).
- If the source is a URL, keep it for the page's source link.
- Omit any time, yield or note the source does not give, unless the skill says you may judge it.

## Ingredients and units

- **Ingredients stay as the source gives them.** Layout skills never change an ingredient. The one hand-off: if the source calls for a gluten-free flour blend without naming a brand or giving its composition, run `/gluten-free-recipe` on it first (it swaps in Cris's homemade blend) and lay out its result.
- **Never convert units.** Give only the quantities and temperatures the source gives, in its units (both when it gives both). Do not estimate grams from cups or cups from grams, and do not add a weight to a teaspoon amount. A conversion skill applies each change to every unit the source gives.
- **Lengths are the one exception.** Write inches as centimetres first with the inches in parentheses (`2.5 cm (1 in)`), and round pan and tray sizes to the nearest standard metric size (`20 cm (8 in) round`, `23 × 33 cm (9 × 13 in)`, `22 × 11 cm (8½ × 4½ in) loaf`).

## Types of bake (conversion skills)

`gluten-free-recipe` and `dairy-free-recipe` pick one rule set from their `rules.md` by the type of bake:

| Recipe | Rule set |
| --- | --- |
| Banana bread | Butter cakes |
| Cake with melted chocolate in the batter | Chocolate cakes |
| Cake with lots of butter or oil, loaf cake, pound cake (same weight of each), cupcakes, muffins | Butter cakes |
| Swiss roll, or a sponge built on whipped egg whites | Swiss rolls and sponge cakes |
| Brownies | Brownies |
| Cookies that hold their shape (cut-out, shortbread) | Cookies that hold their shape |
| Cookies that spread (chocolate chip, drop cookies) | Cookies that spread |
| Soft, cake-like cookies (madeleines, soft-baked) | Cake-like cookies |
| Shortcrust (tart and pie dough) | Shortcrust pastry |
| Puff or rough-puff pastry | Puff and flaky pastry |
| Thick pancakes | Thick pancakes |
| Fluffy pancakes | Fluffy pancakes |
| Baked cheesecake | Baked cheesecake |

- Check the chocolate question first for cakes: a cake with melted chocolate in the batter takes the chocolate rules even if it is also rich in butter.
- If the recipe fits none, or sits between two, ask instead of picking.
- A recipe with several components (a tart: shortcrust plus filling) gets the matching rule set for each component.
- **Bread and other yeasted doughs are never converted.** They don't adapt reliably by rules, so there is no rule set for them by design. Say so and leave the recipe as it is.

## Parts

- **One part per component.** A recipe made of several components (dough, filling, frosting; crust and filling; cake, syrup and buttercream) is split into numbered, titled parts in the order they are made: `1 · Dough`, `2 · Filling`, `3 · Frosting`. Each part holds its own ingredients and the steps that use them.
- **Shaping and baking is its own part** when it comes after the components are made and adds nothing new (cut, roll, rise, bake, brush): `3 · Shaping and baking`. Don't fold it into the last component's part. A glaze or frosting made after baking stays its own part, after it.
- **Carry-overs.** A part works on an earlier part's result ("The dough", "The filled dough", "The baked rolls"); each layout skill says where that name goes.
- A recipe with one component (brownies, a purée) has no parts. A recipe whose only extra is a dusting or a garnish doesn't either.

## Steps and wording

- **Keep every detail.** Every technique, time, temperature, visual cue and "why" tip from the source survives. Tips go under their step in `<span class="tip">...</span>`.
- **Reword**; do not copy the source's sentences. Numbers and cues ("amber, nutty smell, dark specks") stay exact.
- **Say only what the step needs.** Equipment and setup go in the step that uses them, not the one before: whisking the dry ingredients is just "Whisk together until evenly mixed", and "in a stand mixer fitted with the dough hook" goes in the kneading step.
- **No step hides in another group.** A step that adds no ingredient (turn the dough out, knead briefly, rest) doesn't sit with the previous group's ingredients, where it reads as part of that mix. Join it to the next step that uses an ingredient ("Brush the pan lightly with some of the butter. Turn the dough onto a floured surface…"), or start the next part with it.
- **Notes that change how you start go at the top.** An alternative that changes the first steps (another kind of yeast, a no-mixer method) is a short note above the first part, not under a later one. It says everything that changes, and names the step a borrowed ingredient comes from ("the warm milk from step 3").
- **Let the layout name the ingredients.** The rows beside a step already show what goes in, so the step names the action and what the layout can't show (technique, time, temperature, cues): "Stir into the potatoes", not "Stir the butter into the potatoes". Name an ingredient only when the step handles it differently from the others (one at a time, part now, part later).

## Output

- One self-contained `.html` file named after the recipe (`potato-puree.html`). If the session is attached to the "Recipes" project, it goes to `recipes/<slug>.html` there with project_write; otherwise use the skill's example in `examples/` as the reference. If Artifact is available, load its design guidance and publish the page; otherwise send the file.
- Before delivering, re-read the page against the source: every ingredient, quantity, step and tip present and correct.
- Reply in one or two sentences, flagging assumptions (missing times, judged values). Do not recap the steps, and do not name the conversion rules that were applied.
