
# Randomness Utilities Tutorial

This tutorial explains how to use the **randomness utilities** provided in the `thalesians.adiutor.randomness` module. These utilities simplify working with random number generation and ensure consistent behavior across applications.

---

## Table of Contents

1. [Setting and Getting Random States](#setting-and-getting-random-states)
2. [Generating Exponentially Distributed Random Numbers](#generating-exponentially-distributed-random-numbers)

---

## 1. Setting and Getting Random States

To ensure consistent randomness across your application, the `random_state` utility lets you set and retrieve the random state for all random number generation.

### Setting a Random State

You can set a `numpy` random state using the `random_state` function:

```python
import numpy as np
import thalesians.adiutor.randomness as rnd

# Create a random state with a specific seed
rs = np.random.RandomState(seed=42)

# Set it as the global random state
rnd.random_state(rs, force=True)
```

### Getting the Current Random State

Retrieve the currently active random state:

```python
current_rs = rnd.random_state()
print(current_rs)
```

### Safety Checks

If you attempt to set the random state without forcing (`force=True`) and a state is already set, a `NumericError` will be raised:

```python
import thalesians.adiutor.exceptions as exc

try:
    rnd.random_state(rs)
except exc.NumericError:
    print("Random state is already set.")
```

---

## 2. Generating Exponentially Distributed Random Numbers

The `exponential` function generates numbers from an exponential distribution.

### Generating Exponential Numbers

#### Example 1: Scalar Scale Parameter

```python
values = rnd.exponential(0.25, size=5)
print(values)  # Output: [0.117317, 0.7525304, 0.3291864, 0.2282356, 0.0424062]
```

#### Example 2: Mean Validation

To validate that the generated numbers have the correct mean, increase the sample size:

```python
values = rnd.exponential(0.25, size=1000000)
print(np.mean(values))  # Output: ~0.25
```

#### Example 3: Using `datetime.timedelta` as Scale

You can also use `datetime.timedelta` objects for the scale:

```python
import datetime as dt

values = rnd.exponential(dt.timedelta(minutes=25), size=5)
values_in_seconds = [v.total_seconds() for v in values]
print(values_in_seconds)  # Output: [1138.023383, 2274.520394, ...]
```

#### Example 4: Validation with Large Sample Size

Ensure the mean aligns with expectations when using large sample sizes:

```python
values = rnd.exponential(dt.timedelta(minutes=25), size=1000000)
mean_in_seconds = np.mean([v.total_seconds() for v in values])
print(mean_in_seconds)  # Output: ~1497.68
```

---

## Notes and Best Practices

1. **Use `random_state` Consistently**: Always set the random state at the start of your application for reproducibility.
2. **Timeliness with `datetime.timedelta`**: When using time-based scales, always validate the results in the context of seconds, minutes, or hours as needed.
3. **Avoid Overwriting States**: Use `force=True` cautiously when setting a new random state.

---

## Conclusion

The `randomness` utilities make it easy to manage random state consistency and generate random numbers with flexibility. Using the `random_state` method ensures reproducibility, and the `exponential` function simplifies generating exponentially distributed numbers.

For more detailed explanations, refer to the [API documentation](#).
