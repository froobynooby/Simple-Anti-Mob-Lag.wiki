It is possible to define custom entity groups by composing already existing groups in different ways. The way you make new groups from other groups is with _group operations_ and _group modifiers_:

## Group operations
A group operation is a function that takes TWO groups as arguments and gives you another group as an output. There are three group operations that are built into the plugin, they are:
### Conjunction '&'
* An entity is a member only if it is a member of _both_ input groups.
* A collection of entities is considered a group if it satisfies the conditions of _both_ input groups.

### Weak conjunction '^'
* An entity is a member only if it is a member of _at least one_ of the input groups.
* A collection of entities is considered a group if for each of the input groups there is a sub-collection which satisfies the condition of that group.

### Disjunction '|'
* An entity is a member only if it is a member of _at least one_ of the input groups.
* A collection of entities is considered a group if it contains a sub-collection that satisfies the conditions of _at least one_ of the input groups.

## Group modifiers
A group modifier is a function which takes ONE group as an argument and gives you another group as an output. There are three group modifiers built into the plugin, they are:
### Conditionalisation '*'
* Any entity which would be a member of the input group will be a conditional member of the output group.
* A collection of entities is considered a group if it satisfies the conditions of the input group.

### Group status negation '!'
* An entity is a member only if it is also a member of the input group.
* A collection of entities is considered a group only if it does _not_ satisfy the conditions of the input group.

### Membership negation '~'
* An entity is considered a member only if it is _not_ a member of the input group.
* A collection of entities is considered a group if it satisfies the conditions of the input group.

These operations and modifiers can act on any groups, but there are a special class of groups that can only be used to construct other groups. These are called helper groups (find a list of default helper groups [here](https://github.com/froobynooby/Simple-Anti-Mob-Lag/wiki/Default-helper-groups)).

## Defining custom groups
You can define custom groups in the `custom_groups.yml` file in the plugin's directory. Under the `group` section (or `helper` section if you want to define a custom helper group) use the following format:
```YAML
custom_group_name:
  definition: |-
    <group definition>
  arguments:
    argument_1_name:
      required: <true/false>
      default: [default value]
    argument_2_name:
      required: <true/false>
      default: [default value] # <- must be specified if required is set to false
    .
    .
    .
```
Parts within <> braces are required whereas parts within [] braces are not. The way arguments work is quite simple: any occurrence of `%argument_name%` in the `[group arguments]` parts of the group's definition will be replaced verbatim for the value of that argument.

The <group definition> can extend over multiple lines. You can use parentheses to make sure there's no ambiguity. All group operations use infix notation and are left associative, e.g. `a & b & c` is interpreted as `(a & b) & c`. The precedence of the operations is `&`, `^`, `|`. This means `a & b | c & d ^ e`, for example, is interpreted as `(a & b) | ((c & d) ^ e)`. All group modifiers act to their right and have lower precedence than any operator, so `!a ^ b` would be interpreted as `(!a) ^ b`.

## Examples

```YAML
large_chunk:
  definition: |-
    default_chunk
    & default_total_count{"minimumSize": %count%}
  arguments:
    count:
      required: false
      default: 20
```
This group requires `count` many entities in one chunk. By default `count` is 20, but it can be set as an argument.


```YAML
fish_school:
  definition: |-
    default_specific_center_type{"acceptedTypes": ["COD", "SALMON", "TROPICAL_FISH"]}
    & default_same_type
    & default_distance{"separationDistance": 2}
    & default_total_count{"minimumSize": 4}
```
This group requires there to be four or more of ONE of cod, salmon or tropical fish all within a distance of 2 blocks of each other.


```YAML
1_14_iron_farm:
  definition: |-
    default_specific_center_type{"acceptedTypes": ["VILLAGER"]}
    & default_specific_type{"acceptedTypes": ["VILLAGER", "ZOMBIE"]}
    & default_distance{"separationDistance": 15}
    & default_type_count{"typedMinimumSize": {"VILLAGER": 2, "ZOMBIE": 1}}
    ^( default_specific_type*{"acceptedTypes": ["IRON_GOLEM"]}
    & default_distance*{"separationDistance": 20}
    & default_type_count*{"typedMinimumSize": {"IRON_GOLEM": 1}}
    )
```
This group requires there to be two villagers and a zombie within 15 blocks of eachother, and also for there to be at least one iron golem within 20 blocks. The iron golems will not be included in the group, but they are required to exist.