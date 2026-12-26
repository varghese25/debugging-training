# Debugging Training

Daily debugging practice for Varghese Baby — Software Implementation Engineer (15 years).

Learn from realistic IT-company error logs. Find the root cause, reply with the fix.

## How to read a log

Reproduce → Timestamp → first WARNING → ERROR / CRITICAL → DEBUG values → Class → Fix → Re-test

In a log line, the class / service comes before `-`, the message after it.

## Log levels

- DEBUG — detail for developers
- INFO — normal flow
- WARNING — a problem may come
- ERROR — operation failed
- CRITICAL — system / service down, immediate action

## How to write a root cause

1. What happened
2. Why it happened
3. Evidence from log
4. Fix

Rule: log shows the truth, code gets the fix. DEBUG values are evidence — do not change them.

## Important Notes

4 traps from Tasks 1–4 — 2-minute revision:

1. Loop boundary: `<` stops before, `<=` includes the last number.
2. Null first: check `email != null` before `email.isEmpty()`. Skip that one customer, don't stop the batch.
3. `&&` = both true. `||` = any one true.
4. String text: use `.equals()`. Single `=` only assigns a value.

Method: first WARNING → DEBUG values → What → Why → Evidence → Fix. Try 10 minutes yourself, then refer online for syntax if stuck — that is revision, not cheating.

Root cause — where each part comes from (Task 6 example):
- What → from WARNING / ERROR in the log: loop running longer, report timed out.
- Evidence → from DEBUG values + code: `i=1, limit=3`, and no `i++` in the code.
- Why → your own analysis after reading the log: `i++` is missing inside the loop, so `i` stays 1 and `i <= 3` is always true.
- Fix → you write it: add `i++;` inside the loop.

Simple: log gives What and Evidence. You write Why and Fix. Make the Why line specific — name the exact cause, not only the result.

---

## Task 1 — Sat Dec 19, 2026 — Off-by-one

Expected numbers 1–5, actual 1–4.

Bug: `i < 5`
Fix: `i <= 5`

## Task 2 — Sun Dec 20, 2026 — NullPointerException

Log (InvoiceService):

```
INFO    InvoiceService - Starting invoice batch
DEBUG   InvoiceService - customerId=204, email=null
WARNING InvoiceService - Customer email is missing
ERROR   InvoiceService - NullPointerException at email.length()
CRITICAL InvoiceService - Invoice batch stopped
```

Bug: `email.length() > 0` without a null check.

Fix:

```java
if (email != null && !email.isEmpty()) {
    sendInvoice(email);
}
```

Business logic: if a customer's email is missing, skip that customer. The invoice batch must run for the other customers, not stop.

Null vs empty vs blank:
- `null` = no value
- `""` = empty string
- `isEmpty()` = length 0, `isBlank()` = empty or only spaces
- Safe check: `email != null && !email.isEmpty()`

## Task 3 — Mon Dec 21, 2026 — Wrong condition (OR vs AND)

Log (DiscountService):

```
INFO    DiscountService - Checking discount for customerId=317
DEBUG   DiscountService - age=65, isMember=false
WARNING DiscountService - Discount applied to non-member customer
ERROR   DiscountService - Wrong discount given, revenue loss
```

Business rule: discount only for age 60 or above AND a member.

Bug:

```java
if (age >= 60 || isMember) {
    applyDiscount();
}
```

Fix:

```java
if (age >= 60 && isMember) {
    applyDiscount();
}
```

Root cause:
- What happened: Discount was applied to a non-member customer.
- Why: The code used OR (`||`) instead of AND (`&&`), so age alone was enough to give the discount.
- Evidence from log: DEBUG age=65, isMember=false. WARNING: Discount applied to non-member customer.
- Fix: Changed the condition to `age >= 60 && isMember`, so both conditions must be true.

Rule: OR = one is enough, AND = both needed.

## Task 4 — Tue Dec 22, 2026 — String comparison (== vs .equals())

Log (LoginService):

```
INFO    LoginService - Checking login for userId=2041
DEBUG   LoginService - status=ACTIVE, expectedStatus=ACTIVE
WARNING LoginService - Status values look the same, but the status check failed
ERROR   LoginService - Login denied for userId=2041
```

Expected: login allowed, status is ACTIVE. Actual: login denied.

Bug:

```java
if (status == "ACTIVE") {
    System.out.println("Login allowed");
}
```

My attempt: WARNING and DEBUG values correct, root cause "equality operator used" correct, but fix `if (status = "ACTIVE")` was wrong — single `=` is assignment (put a value), not comparison.

Fix:

```java
if ("ACTIVE".equals(status)) {
    System.out.println("Login allowed");
}
```

Root cause:
- What happened: Login denied for an ACTIVE user.
- Why: `==` was used to compare a String. For String, `==` compares reference/address, not the text value.
- Evidence from log: DEBUG status=ACTIVE, expectedStatus=ACTIVE. WARNING: values look the same, but the status check failed.
- Fix: Use `"ACTIVE".equals(status)` — `.equals()` compares the text, and is safe if status is null.

Rule: numbers/boolean use `==`, String text use `.equals()`. `=` assign, `==` compare reference, `.equals()` compare String value.

Why `if (status = "ACTIVE")` is wrong:
- Single `=` is assigning, not checking. It puts `"ACTIVE"` into `status`. It does not ask "is status equal to ACTIVE?"
- `if` needs a true/false answer. `status = "ACTIVE"` gives a String, not true/false, so Java gives a compile error.
- `=` put value, `==` compare numbers, `.equals()` compare String text.

Explanation of the correct line:

```java
if ("ACTIVE".equals(status)) {
    System.out.println("Login allowed");
}
```

- This line asks: is the text in `status` equal to "ACTIVE"?
- `"ACTIVE"` is the fixed text.
- `.equals(status)` compares it with the value in `status`.
- If both text are same → true → login allowed. If different → false → login denied.
- Writing `"ACTIVE".equals(status)` is also safe if `status` is null — no crash.

## Task 7 — Fri Dec 25, 2026 — Integer division

Log (BillingService):

```
INFO    BillingService - Calculating discount for invoice id=2041
DEBUG   BillingService - total=1000, discountPercent=10, discountRate=0.0, discount=0.0
WARNING BillingService - Discount is 0, but discountPercent is 10
ERROR   BillingService - Discount not applied, payable amount is still 1000
```

Expected: discount = 100, payable = 900. Actual: discount = 0, payable = 1000.

Bug:

```java
int total = 1000;
int discountPercent = 10;
double discountRate = discountPercent / 100;
double discount = total * discountRate;
```

My attempt: WARNING, DEBUG values, What and Evidence correct. Why was too general ("payable is not properly calculated"). Fix idea close — `100.0` is needed, in the discountRate line.

Fix:

```java
double discountRate = discountPercent / 100.0; // 0.1
double discount = total * discountRate;         // 100
double payable = total - discount;              // 900
```

Root cause:
- What: Discount is 0, but discountPercent is 10.
- Why: `discountPercent` and `100` are both `int`, so `10 / 100 = 0` in Java. Decimal part is lost, so `discountRate` becomes `0.0`.
- Evidence: DEBUG total=1000, discountPercent=10, discountRate=0.0, discount=0.0.
- Fix: Divide by `100.0` for decimal division.

Rule: int / int = int — decimal lost. Use `100.0` for decimal division.

---

## Interview answer — How do you debug a production issue?

1. Reproduce the issue
2. Check the timestamp
3. Find the first WARNING
4. Find the ERROR / CRITICAL
5. Check the DEBUG values
6. Find the class / service
7. Fix it
8. Re-test

---

*Updated: Tue Dec 22, 2026. New tasks are added daily around 11:00am America/Toronto.*
