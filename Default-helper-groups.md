## default_distance
Group that requires members to be within a certain distance of the centre.

<details>
<summary>Arguments</summary>

* `separationDistance` - maximum distance allowed between any member and the centre
  * type: `double`
  * required: `true`
* `metric` - the metric used for calculating the distance between a member and the centre
  * type: `String`
  * required: `false`
  * default: `"euclidean"`
  * accepts: `"euclidean"` `"supremum"`
* `weightX` `weightY` `weightZ` - weight of the x, y and z coordinates respectively in the chosen metric
  * type: `double`
  * required: `false`
  * default: `1.0`
* `scaleToTps` - whether to scale `separationDistance` with respect to the TPS
  * type: `boolean`
  * required: `false`
  * default: `false`
* `maximumScaledSeparationDistance` - the maximum value `separationDistance` can be scaled up to
  * type: `double`
  * required: `false`
  * default: `POSITIVE_INFINITY`
* `minimumScaleTpsRatio` - the ratio of the current TPS to expected TPS at which `separationDistance` will be maximised
  * type: `double`
  * required: `false`
  * default: `0.0`
</details>

<details>
<summary>Examples</summary>

```JSON
default_distance{"separationDistance": 10}
```
```JSON
default_distance{"separationDistance": 5, "scaleToTps": true, "maximumScaledSeparationDistance": 20, "minimumScaleTpsRatio": 0.75}
```
```JSON
default_distance{"separationDistance": 8, "metric": "supremum", "weightY": 0.0}
```
</details>

## default_total_count
Group that requires a certain number of members.

<details>
<summary>Arguments</summary>

* `minimumSize` - minimum number of members required to be considered a group
  * type: `double`
  * required: `true`
* `scaleToTps` - whether to scale `minimumSize` with respect to the TPS
  * type: `boolean`
  * required: `false`
  * default: `false`
* `minimumScaledMinimumSize` - the minimum value `minimumSize` can be scaled down to
  * type: `double`
  * required: `false`
  * default: `0.0`
* `minimumScaleTpsRatio` - the ratio of the current TPS to expected TPS at which `minimumSize` will be minimised
  * type: `double`
  * required: `false`
  * default: `0.0`
</details>

<details>
<summary>Examples</summary>

```JSON
default_total_count{"minimumSize": 20}
```
```JSON
default_total_count{"minimumSize": 10, "scaleToTps": true, "minimumScaledMinimumSize": 5, "minimumScaleTpsRatio": 0.5}
```
</details>

## default_type_count
Group that requires a certain number of members of any given type.

<details>
<summary>Arguments</summary>

* `typedMinimumSize` - minimum number of members of any given `EntityType` required to be considered a group
  * type: `JsonObject` with `double` valued field for relevant values of `EntityType`
  * required: `false`
  * default: `0.0` for each value of `EntityType`
* `scaleToTps` - whether to scale `minimumSize` with respect to the TPS
  * type: `boolean`
  * required: `false`
  * default: `false`
* `minimumScaledMinimumSize` - the minimum value `typedMinimumSize` can be scaled down to
  * type: `JsonObject` with `double` valued field for relevant values of `EntityType`
  * required: `false`
  * default: `0.0` for each value of `EntityType`
* `minimumScaleTpsRatio` - the ratio of the current TPS to expected TPS at which `typedMinimumSize` will be minimised
  * type: `double`
  * required: `false`
  * default: `0.0`
</details>

<details>
<summary>Examples</summary>

```JSON
default_type_count{"typedMinimumSize": {"ENDERMAN": 20, "ENDERMITE": 1}, "scaleToTps": true}
```
```JSON
default_type_count{"typedMinimumSize": {"ENDERMAN": 20, "ENDERMITE": 1}, "scaleToTps": true, "minimumScaledMinimumSize": {"ENDERMAN": 10, "ENDERMITE": 1}, "minimumScaleTpsRatio": 0.75}
```
</details>

</details>

## default_specific_centre_type
Group that requires the centre to be of a specific type.

<details>
<summary>Arguments</summary>

* `acceptedTypes` - the allowable types for the centre of the group
  * type: `JsonArray` containing values of `String` type
  * required: `true`
</details>

<details>
<summary>Examples</summary>

```JSON
default_specific_centre_type{"acceptedTypes": ["COW", "PIG", "SHEEP", "CHICKEN"]}
```
</details>

## default_specific_type
Group that requires members to be of a specific type.

<details>
<summary>Arguments</summary>

* `acceptedTypes` - the allowable types for members of the group
  * type: `JsonArray` containing values of `String` type
  * required: `true`
</details>

<details>
<summary>Examples</summary>

```JSON
default_specific_type{"acceptedTypes": ["COW", "PIG", "SHEEP", "CHICKEN"]}
```
</details>

## default_same_type
Group that requires members to be the same type as the centre.

## default_chunk
Group that requires members to be in the same chunk as the centre.