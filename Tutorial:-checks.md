
# Tutorial for thalesians.adiutor.checks Library

This tutorial provides practical usage examples for the `thalesians.adiutor.checks` library, highlighting its utility in validating and asserting various conditions within Python programs.

---

## Overview

The `thalesians.adiutor.checks` library is a robust utility for asserting conditions and performing validation checks in Python. It provides functionalities for:

- Checking boolean conditions
- Validating `None` and non-`None` values
- Ensuring iterable properties
- Validating data types, including strings, numbers, dates, and more
- Verifying callable objects

---

## Examples of Usage

### 1. Checking Boolean Conditions

```python
import thalesians.adiutor.checks as checks

# Check conditions
checks.check(True is True)
checks.check(1 < 3)

# This will raise an AssertionError
checks.check(True is False)
```

### 2. Validating `None` and Non-`None` Values

```python
# Check if a value is None
checks.check_none(None)

# Check if a value is not None
checks.check_not_none(3)
```

### 3. Validating Iterables

```python
# Check if an object is iterable
checks.check_iterable([1, 2, 3])

# Check if an iterable is non-empty and contains only instances of a specific type
checks.check_iterable_over_instances([1, 2, 3], int)
```

### 4. Validating Data Types

#### Strings
```python
# Check if a value is a string
checks.check_string("hello")
```

#### Numbers
```python
import numpy as np

# Check if a value is an integer
checks.check_int(5)

# Check if a value is a float
checks.check_float(5.5)

# Check if a value is some kind of number
checks.check_some_number(np.float64(5.5))
```

#### Dates and Times
```python
import datetime as dt

# Check if a value is a date
checks.check_date(dt.date.today())

# Check if a value is a datetime
checks.check_datetime(dt.datetime.now())
```

---

## Error Handling

Most methods in `thalesians.adiutor.checks` will raise an `AssertionError` if a condition is not met. For instance:

```python
# This will raise an AssertionError
checks.check(None is not None)
```

---

## Conclusion

The `thalesians.adiutor.checks` library simplifies validation and assertion tasks, making it an essential tool for writing robust Python code.
