# Week 7 Lab – Dart Fundamentals

Name: Francisco, Christian Angelo M.   
Section: 3.7

## Files
- `campus_brew_receipt.dart` – Campus Brew receipt program (Parts 2–8)
- `print_shop.dart` – Campus Print Shop program (Part 10)

## How to run
Open https://dartpad.dev, create a Dart program, enter the contents of a `.dart` file, and click Run.

## Part 7 answers

1. Ana received the student voucher because she is a student and her subtotal of PHP 296.75 is at least PHP 250.
2. Delivery was not free because Ana did not choose pickup and her total after the voucher was PHP 281.25, which is below PHP 300. The PHP 29.50 delivery fee was therefore added.
3. We use `~/` instead of `/` because reward points must be whole numbers. Integer division removes the decimal part.

### Part 7 experiment: set `isStudent = false`

- Student voucher: Not eligible
- Delivery: PHP 29.50
- TOTAL: PHP 326.25
- Change: PHP 73.75
- Points earned: 6

## Part 8 results

| Order | Student voucher | Delivery | TOTAL | Change | Points |
|---|---|---|---:|---:|---:|
| A – Ana | -PHP 15.50 | PHP 29.50 | PHP 310.75 | PHP 89.25 | 6 |
| A – Ana (`isStudent = false`) | Not eligible | PHP 29.50 | PHP 326.25 | PHP 73.75 | 6 |
| B – Ben | Not eligible | FREE | PHP 295.75 | PHP 4.25 | 5 |
| C – Carla | -PHP 15.50 | FREE | PHP 321.00 | PHP 179.00 | 6 |

Carla receives free delivery because her subtotal after the student voucher is PHP 321.00, which meets the PHP 300 free-delivery minimum.

## Part 9 debugging table

| Bug | Error or incorrect output | What was wrong | Fixed line |
|---|---|---|---|
| 1 | Syntax error due to a missing semicolon | The String declaration was missing a semicolon. | `String drink = 'Iced Coffee';` |
| 2 | Type error: decimal value assigned to an int | A price can contain decimal values, so its type must be double. | `double price = 65.25;` |
| 3 | A final variable cannot be reassigned | A final variable can only be assigned once. Use `var` for a variable that changes. | `var shop = 'Campus Brew';` |
| 4 | Prints the multiplication as text instead of calculating it | The multiplication was included as text instead of being evaluated. | `print('Total: ${(price * qty).toStringAsFixed(2)}');` |
| 5 | Type error: division result assigned to an int | `/` returns a decimal result. Use integer division for a whole-number result. | `int boxes = cups ~/ 6;` |

### Part 9 bonus

```dart
print('Cups left over: ${cups % 6}');
```

Expected bonus output: `Cups left over: 5`

## Part 10 test results

| Test | Student | Black pages | Color pages | Member | Binding | Discount | TOTAL | Minutes |
|---|---|---:|---:|---|---|---|---:|---:|
| 1 | Ana Reyes | 24 | 6 | true | true | -PHP 5.25 | PHP 140.00 | 3 |
| 2 | Ben Cruz | 14 | 2 | false | false | Not eligible | PHP 51.50 | 2 |
| 3 | Carla Santos | 30 | 1 | true | false | Not eligible | PHP 83.25 | 3 |

Carla does not receive the member discount because her subtotal of PHP 83.25 is below the PHP 100 minimum.

## Reflection

1. The error that confused me most was assigning a decimal value to an integer. I fixed it by changing the variable type from `int` to `double`, because prices can contain decimal values.
2. The `final` keyword is better for a value that is assigned only once and should not change during program execution.
3. In a real Flutter application, input values would come from user interface elements such as text fields, buttons, and checkboxes.
