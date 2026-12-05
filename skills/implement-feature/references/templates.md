# Templates

## Spec rule

```markdown
### <One testable sentence>

`{#area::rule-name}`

<Two or three sentences: the rule, its formula, its scope.>
Origin: <measured | read in <source> | user decision D<n> | literature <ref>>.

#### Matrice ZOMBIES

| | Critère |
|---|---|
| **Z** | … |
| **O** | … |
| **M** | … |
| **B** | … |
| **I** | … |
| **E** | … |
| **S** | Comme **O**. |

Attaques : …
```

## Lot plan

```markdown
# Lot N — <user-facing outcome>

Scope, out of scope, user-facing commands.

## Les règles de spec du lot

| Règle | État |
|---|---|
| `area::rule-a` | faite |
| `area::rule-b` | en cours |
| `area::rule-c` | à faire |

### `area::rule-a` : <sentence>
<matrix copied from the spec>
Mutation (<date>) : <survivors and what was done>.

## Tests hors DSL
## Commits prévus
## Livraison (real data, review with the user)
```

## Test names

`test_<zombies letter>_<behaviour in the domain language>`; attacks: `test_attaque_<what is attempted>`.
