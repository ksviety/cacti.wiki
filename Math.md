### Number
**type** `Numeric`

Adapts primitive Kotlin numbers to `Numeric` type for use in the library

Example:
```kotlin
Number(20)
```

## Arithmetics

### Sum
**type** `Numeric`

Is sum of two `Numeric` objects passed in the constructor

Example:
```kotlin
Sum(
    Number(20),
    Number(10)
)
```

### Difference
**type** `Numeric`

Is difference of two `Numeric` objects passed in the constructor

Example:
```kotlin
Difference(
    Number(20),
    Number(10)
)
```