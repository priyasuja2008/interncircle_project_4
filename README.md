# interncircle_project_4
dartpad link:https://dartpad.dev/?gist=e198af9479ac07f451112343241de08f&s=13

# Project 04 – Unit Converter with Navigation

## 3. Assertions Used

Assertions were used to test the accuracy of the conversion functions.

### 1. Length Conversion
```dart
assert(
  (convert(1, 'Kilometre (km)', 'Metre (m)', lengthUnits) - 1000)
      .abs() < 0.0001,
);
```
Expected Result: 1 kilometre = 1000 metres.

### 2. Weight Conversion
```dart
assert(
  (convert(1, 'Kilogram (kg)', 'Gram (g)', weightUnits) - 1000)
      .abs() < 0.0001,
);
```
Expected Result: 1 kilogram = 1000 grams.

### 3. Temperature Conversion
```dart
assert(
  (convertTemperature(100, 'Celsius', 'Fahrenheit') - 212)
      .abs() < 0.0001,
);
```
Expected Result: 100°C = 212°F.

## 4. Explanation of Assertions

- `assert()` checks whether a condition is true.
- If the condition is true, the test passes.
- If the condition is false, an assertion error occurs.
- `.abs()` calculates the absolute difference.
- `0.0001` allows a small floating-point calculation difference.

## Result

All three conversion functions were tested using assertions to verify the accuracy of their calculations.
