It is possible to define custom entity groups by composing already existing groups in different ways. The way you compose two groups is by using _group operations_:

## Group operations
A group operation is a function that takes two groups as arguments and gives you another group as an output. There are three group operations that are built into the plugin. They are as follows:
### Conjunction '&'
* An entity is a member only if it is a member of _both_ input groups.
* A collection of entities is considered a group if it satisfies the conditions of _both_ input groups.

### Weak conjunction '^'
* An entity is a member only if it is a member of _at least one_ of the input groups.
* A collection of entities is considered a group if for each of the input groups there is a sub-collection which satisfies the condition of that group.

### Disjunction '|'
* An entity is a member only if it is a member of _at least one_ of the input groups.
* A collection of entities is considered a group if it contains a sub-collection that satisfies the conditions of _at least one_ of the input groups.

These operations can act on any groups, but there are a special class of groups that can only be used to construct other groups. These are called helper groups (find a list of default helper groups [here](https://github.com/froobynooby/Simple-Anti-Mob-Lag/wiki/Default-helper-groups)).

## Defining custom groups
You can define custom groups in the `custom_groups.yml` file in the plugin's directory. Under the `group` section (or `helper` section if you want to define a custom helper group) use the following format:
```YAML
custom_group_name:
  definition: |-
    <group name>[group arguments]
    <group operation name>[(] <group name>[group arguments]
    [)]<group operation name>[(] <group name>[group arguments]
    .
    .
    .
    [)]<group operation name> <group name>[group arguments]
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