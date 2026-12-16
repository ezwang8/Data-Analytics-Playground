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
| `===` | Strict equality | `3 % 3 === 0` → `true` |
| `&&` | Logical AND (for Boolean conditions) | `100 >= 100 && 80 >= 80` → `true` |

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

## 8. Arrays, objects and filtering (introduced; practice pending)

```javascript
const pokemon = [
    {name: "Torterra", attack: 109, defense: 105},
    {name: "Infernape", attack: 104, defense: 71},
    {name: "Empoleon", attack: 86, defense: 88}
];
console.table(pokemon);
pokemon.filter(p => p.attack >= 100);
```

- `[]` creates an array; `{}` creates an object.
- `p.attack` accesses an object's property.
- `.filter()` returns a new array containing elements that pass a condition.
- `p => ...` is an arrow function; here it tests one object at a time.

## Day 1 — error log

| Trap | Correction |
|---|---|
| Writing `100%` in arithmetic | Use a proportion or multiply by `100`; append `"%"` for display. |
| Reading `chargeTurns++` output as the new value | Postfix returns the old value, even though the variable increases. |
| Using `>` for “at least” | Use `>=` to include the boundary. |
| Returning a remainder instead of a Boolean | Compare the remainder with zero using `=== 0`. |
| Adding a cumulative bonus using `+=` repeatedly | Assign the full derived total using `=` or add only the incremental bonus. |

Future lessons: functions, conditional statements, arrays and objects in depth, loops, data transformations, DOM events and D3. Add new syntax only as it is introduced or practiced.
