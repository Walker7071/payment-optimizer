# Payment Optimizer

[![CI](https://github.com/Walker7071/Payment-Optimizer/actions/workflows/ci.yml/badge.svg)](https://github.com/Walker7071/Payment-Optimizer/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![Maven](https://img.shields.io/badge/build-Maven-C71A36)
![JUnit 5](https://img.shields.io/badge/tests-JUnit%205-25A162)

A command-line application in **Java 21** that chooses how to pay for a set of orders so that the **total cost is as low as possible**,
taking into account payment-method discounts, per-order promotions and limits on every payment method.

## The problem

You get a list of orders and a list of payment methods:

- every **payment method** has a discount (in %) and a spending **limit**,
- one special method, **`PUNKTY` (loyalty points)**, can be used as a full or partial payment,
- every **order** has a value and may list the **promotions** (cards) it can be paid with.

The program decides, for each order, which method (or combination of methods) to use, so that no limit is exceeded
and the sum paid for all orders is the lowest possible.

## Rules implemented

| Way of paying | Condition | Discount |
|---|---|---|
| Whole order with **points** | the points limit covers the order value | discount of the points method |
| Whole order with a **card** | the card is on the order's promotion list and its limit covers the order | discount of that card |
| **Points + card** (`mZysk`) | the order has no promotions; at least 15.00 points are used for the first points payment | extra **10%** on the whole order |

## How it works

1. Orders and payment methods are read from JSON files (**Jackson**), money is handled with `BigDecimal` and rounded half-up to 2 places.
2. A recursive **backtracking** search generates every valid way of assigning a payment to each order.
3. Each combination is checked against the limits of all methods (`evaluateCombination`).
4. The best combination is selected by `compareCombinations`: combinations that respect the points limit win, then the lowest total cost.
5. The result is printed per order, followed by a summary of how much was spent with each method.

The search is exhaustive, so it always finds the optimum, but its running time grows exponentially with the number of orders.
That is fine for the small data sets this task is meant for, and for large inputs it would be replaced by dynamic programming
or a heuristic.

## Build

Requirements: **Java 21** and **Maven 3.9+**.

```bash
mvn clean package
```

This runs the tests and produces `target/app.jar` (a single executable jar with all dependencies).

## Run

```bash
java -jar target/app.jar data/orders.json data/paymentmethods.json
```

### Example

`data/orders.json` contains four orders and `data/paymentmethods.json` three methods (`PUNKTY` 15% / limit 100, `mZysk` 10% / limit 180,
`BosBankrut` 5% / limit 200). The program prints:

```
Loaded orders: 4
Loaded payment methods: 3
Found 8 possible combinations.
Processing order: ORDER1, Value: 100.00
Selected payment method for ORDER1: PUNKTY Amount: 85.00
Processing order: ORDER2, Value: 200.00
Selected payment method for ORDER2: BosBankrut Amount: 190.00
Processing order: ORDER3, Value: 150.00
Selected payment method for ORDER3: mZysk Amount: 135.00
Processing order: ORDER4, Value: 50.00
Selected payment method for ORDER4: PUNKTY Amount: 15.00
Selected payment method for ORDER4: mZysk Amount: 30.00
mZysk 165.00
BosBankrut 190.00
PUNKTY 100.00
```

### Input format

```jsonc
// orders.json
[{ "id": "ORDER1", "value": "100.00", "promotions": ["mZysk"] }]

// paymentmethods.json
[{ "id": "PUNKTY", "discount": "15", "limit": "100.00" }]
```

## Tests

**24 unit tests** (JUnit 5) cover loading and validating input, discount calculation (including edge cases such as zero and negative values),
limit checking, combination generation and the selection of the best combination.

```bash
mvn test
```

Tests also run on every push through GitHub Actions, together with a smoke run of the packaged jar on the sample data.

## Tech stack

Java 21, Maven (Shade plugin for the executable jar), Jackson, JUnit 5.
