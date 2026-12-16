# JavaScript — Living Reference

CSE 6242 preparation | Day 1 | December 15, 2026

A compact reference for syntax encountered in practice. Examples are independent unless stated otherwise. Run them in the browser console on `about:blank`; refreshing clears temporary page changes and console variables.

## 1. Console and debugging

| Syntax | Purpose | Example / result |
|---|---|---|
| `console.log(value)` | Explicitly display a value | `console.log("Hello World!")` |
| `console.table(data)` | Display arrays or objects as a table | `console.table(pokemon)` |
| Expression alone | Console automatically displays its value (REPL) | `5 + 5` → `10` |
| `// comment` | Single-line comment | `// Calculate HP` |

`console.log()` itself returns `undefined`. Page warnings may be unrelated to your code. An expression ending with an operator may prompt for more input. Press Escape or cancel/clear the input if you enter an unfinished expression.

## 2. Variables and data types

| Syntax | Purpose | Example |
|---|---|---|
| `let` | Declare a reassignable variable | `let currentHP = 100;` |
| `const` | Declare a binding that cannot be reassigned | `const maxHP = 100;` |
| `var` | Older declaration syntax; generally prefer `let` or `const` | `var x = 10;` |
| `=` | Assign a value | `currentHP = 65;` |
| Number | Numerical value | `85`, `0.85` |
| String | Text in quotes | `"85%"` |
| Boolean | True or false | `true`, `false` |

`const` does not make the contents of an array or object immutable. Use separate variables for original stats and changing battle stats when the rules require both.

## 3. Arithmetic and assignment operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition (or string concatenation) | `5 + 5` → `10` |
| `-` | Subtraction | `100 - 35` → `65` |
| `*` | Multiplication | `25 * 3` → `75` |
| `/` | Division | `85 / 100` → `0.85` |
| `%` | Remainder after division | `10 % 3` → `1` |
| `()` | Group expressions | `(85 / 100) * 100` → `85` |
| `+=` | Add and assign | `hp += 20` |
| `-=` | Subtract and assign | `hp -= 35` |
| `*=` | Multiply and assign | `hp *= 2` |
| `/=` | Divide and assign | `hp /= 2` |
| `%=` | Calculate remainder and assign | `x %= 3` |
| `x++` | Increment, expression returns old value | If `x = 0`, `x++` returns `0`; `x` is now `1` |
| `++x` | Increment, expression returns new value | If `x = 0`, `++x` returns `1`; `x` is now `1` |
| `x--` / `--x` | Decrement; postfix returns old, prefix returns new | Subtracts one |

## 4. Comparisons and Boolean logic

| Operator | Meaning | Example / result |
|---|---|---|
| `>` | Strictly greater than | `200 > 200` → `false` |
| `<` | Strictly less than | `65 < 50` → `false` |
| `>=` | Greater than or equal to | `200 >= 200` → `true` |
| `<=` | Less than or equal to | `50 <= 50` → `true` |
| `===` | Strict equality (no type coercion) | `3 % 3 === 0` → `true` |
| `!==` | Strict inequality (no type coercion) | `"Fire" !== "Water"` → `true` |
| `!=` | Loose inequality (may convert types); prefer `!==` | `5 != "5"` → `false` |
| `&&` | Logical AND (for Boolean conditions) | `100 >= 100 && 80 >= 80` → `true` |
| `\|\|` | Logical OR (for Boolean conditions) | `false \|\| true` → `true` |
| `!` | Logical NOT | `!true` → `false` |

`chargeTurns % 3` produces a number; `chargeTurns % 3 === 0` produces a Boolean answering whether the number of charge turns is divisible by three.

## 5. Percentages

```javascript
const maxHP = 100;
let currentHP = 85;
currentHP / maxHP;               // 0.85 (proportion)
(currentHP / maxHP) * 100;       // 85 (numeric percentage)
(currentHP / maxHP) * 100 + "%"; // "85%" (formatted string)
```

Keep numeric values for calculations; format them for display. `%` outside quotes is the remainder operator, not a percentage suffix.

## 6. Derived values versus accumulation

```javascript
const basePower = 100;
let chargeTurns = 3;
let movePower = basePower + chargeTurns * (basePower / 4); // 175
```

Simplified Pokémon battle example (hypothetical move, not an official game mechanic): each charge turn adds 25% of the original move power. Recalculating with `=` is safe to repeat with unchanged inputs. Using `+=` with the cumulative charge-turn count adds the full bonus again and can double-count it. For incremental updates, add only one turn's bonus each time.

## 7. Browser DOM and CSS

```javascript
document.body.innerHTML = "<h1>Pokémon Stat Explorer</h1>";
document.body.style.backgroundColor = "lightblue";
document.body.style.fontFamily = "Arial";
```

HTML provides structure; CSS controls presentation; JavaScript can modify both and implement behavior. `innerHTML =` replaces the existing body content; use it with trusted, controlled text on a practice page. These DevTools changes are temporary.

## 8. Functions

```javascript
function calculateHealing(maxHP, healingProportion) {
    return maxHP * healingProportion;
}

calculateHealing(100, 0.5);   // 50
calculateHealing(200, 0.25);  // 50
calculateHealing(400, 0.75);  // 300
```

| Syntax | Purpose |
|---|---|
| `function name(parameters) { ... }` | Declare a reusable function |
| Parameters | Named inputs inside the function |
| Arguments | Actual values supplied when calling a function |
| `return value;` | End the function and return a value |
| `return;` | End the function without returning a meaningful value |
| `name(arguments)` | Call a function |

Functions can call other functions, make decisions, transform data, or modify webpages. Use distinct names for different functions; JavaScript does not automatically overload functions by parameter count.

```javascript
function addHealing(currentHP, healAmount) {
    return currentHP + healAmount;
}

addHealing(60, calculateHealing(200, 0.5)); // 160 (before applying battle limits)
```

## 9. Conditional statements and guard clauses

```javascript
if (condition) {
    // Runs when the condition is truthy
} else {
    // Runs otherwise
}
```

A guard clause uses an early return to stop a function when a requirement is not met. Subsequent instructions do not execute after a return.

```javascript
function healPokemon(currentHP, maxHP, healingProportion) {
    if (currentHP <= 0 || currentHP >= maxHP) {
        return currentHP;
    }

    const healAmount = maxHP * healingProportion;
    return Math.min(currentHP + healAmount, maxHP);
}
```

This simplified example assumes valid HP values and a nonnegative healing proportion. It prevents reviving fainted Pokémon and healing above maximum HP.

| Function call | Expected result |
|---|---:|
| `healPokemon(60, 200, 0.5)` | 160 |
| `healPokemon(170, 200, 0.5)` | 200 |
| `healPokemon(200, 200, 0.5)` | 200 |
| `healPokemon(0, 200, 0.5)` | 0 |
| `healPokemon(40, 100, 0.25)` | 65 |

## 10. Built-in Math functions

| Function | Purpose | Example / result |
|---|---|---|
| `Math.min(...numbers)` | Smallest supplied number | `Math.min(130, 100)` → `100` |
| `Math.max(...numbers)` | Largest supplied number | `Math.max(-35, 0)` → `0` |
| `Math.round(x)` | Round to nearest integer (ties toward positive infinity) | `Math.round(2.6)` → `3` |
| `Math.floor(x)` | Round toward negative infinity | `Math.floor(2.9)` → `2` |
| `Math.ceil(x)` | Round toward positive infinity | `Math.ceil(2.1)` → `3` |
| `Math.abs(x)` | Absolute value | `Math.abs(-35)` → `35` |

Use `Math.min()` to enforce upper limits and `Math.max()` to enforce lower limits.

## 11. Arrays, objects and filtering

```javascript
const pokemon = [
    {name: "Torterra", type: "Grass", attack: 109, defense: 105},
    {name: "Infernape", type: "Fire", attack: 104, defense: 71},
    {name: "Empoleon", type: "Water", attack: 86, defense: 88},
    {name: "Leafeon", type: "Grass", attack: 110, defense: 130},
    {name: "Flareon", type: "Fire", attack: 130, defense: 60},
    {name: "Vaporeon", type: "Water", attack: 65, defense: 60}
];

console.table(pokemon);
```

The dataset records primary types only.

| Syntax | Purpose | Example / result |
|---|---|---|
| `[]` | Create an array | `[10, 20, 30]` |
| `{}` | Create an object in an expression | `{name: "Torterra", attack: 109}` |
| `array[index]` | Access an element (zero-based) | `pokemon[0]` → Torterra object |
| `object.property` | Access a named property | `pokemon[0].attack` → `109` |
| `array.length` | Number of elements | `pokemon.length` → `6` |
| `array.filter(predicate)` | Return a new array of matching elements | `pokemon.filter(p => p.attack >= 100)` |
| `p => expression` | Arrow function with implicit return | `p => p.attack >= 100` |

An array of objects can represent tabular records. A filter tests each element, keeps those whose predicate is truthy, and does not mutate the original array. No matches produce an empty array (`[]`).

### Equivalent filtering across languages

```javascript
pokemon.filter(p => p.attack >= 100);
```

```r
pokemon %>% filter(attack >= 100)
```

```python
pokemon[pokemon["attack"] >= 100]
```

```sql
SELECT *
FROM pokemon
WHERE attack >= 100;
```

These examples assume the corresponding data structure in each language (JavaScript array, R data frame with dplyr, pandas DataFrame, or SQL table).

## 12. Preview: iteration and data transformation

Introduced briefly; further practice pending.

```javascript
const types = ["Grass", "Fire", "Water"];
types.forEach(type => {
    console.log(type);
});
```

`forEach()` executes a callback for each array element. Unlike `filter()`, it does not return a new array.

Future lessons: mapping, aggregation, sorting, nested datasets, reshaping, JSON and CSV, DOM events, fetching data and D3. Add new syntax only as it is introduced or practiced.
