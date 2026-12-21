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

*Updated: Mon Dec 21, 2026. New tasks are added daily around 11:00am America/Toronto.*
