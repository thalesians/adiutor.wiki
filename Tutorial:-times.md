# Time Constants Tutorial

This tutorial introduces the `thalesians.adiutor.times` module, which provides a comprehensive set of constants for time unit conversions.

---

## 1. Overview

### Functionality
The `thalesians.adiutor.times` module defines constants for converting between various time units, from nanoseconds to days. These constants simplify time-based calculations and ensure consistency across your codebase.

---

## 2. Available Constants

The module includes the following predefined constants:

### Basic Units
- **`NANOSECONDS_PER_MICROSECOND`**: Number of nanoseconds in a microsecond (`1000`).
- **`MICROSECONDS_PER_MILLISECOND`**: Number of microseconds in a millisecond (`1000`).
- **`MILLISECONDS_PER_SECOND`**: Number of milliseconds in a second (`1000`).
- **`SECONDS_PER_MINUTE`**: Number of seconds in a minute (`60`).
- **`MINUTES_PER_HOUR`**: Number of minutes in an hour (`60`).
- **`HOURS_PER_DAY`**: Number of hours in a day (`24`).

### Derived Units
- **`NANOSECONDS_PER_MILLISECOND`**: Nanoseconds in a millisecond (`1,000,000`).
- **`MICROSECONDS_PER_SECOND`**: Microseconds in a second (`1,000,000`).
- **`NANOSECONDS_PER_SECOND`**: Nanoseconds in a second (`1,000,000,000`).
- **`MILLISECONDS_PER_MINUTE`**: Milliseconds in a minute (`60,000`).
- **`MICROSECONDS_PER_MINUTE`**: Microseconds in a minute (`60,000,000`).
- **`NANOSECONDS_PER_MINUTE`**: Nanoseconds in a minute (`60,000,000,000`).
- **`SECONDS_PER_HOUR`**: Seconds in an hour (`3,600`).
- **`MILLISECONDS_PER_HOUR`**: Milliseconds in an hour (`3,600,000`).
- **`MICROSECONDS_PER_HOUR`**: Microseconds in an hour (`3,600,000,000`).
- **`NANOSECONDS_PER_HOUR`**: Nanoseconds in an hour (`3,600,000,000,000`).
- **`MINUTES_PER_DAY`**: Minutes in a day (`1,440`).
- **`SECONDS_PER_DAY`**: Seconds in a day (`86,400`).
- **`MILLISECONDS_PER_DAY`**: Milliseconds in a day (`86,400,000`).
- **`MICROSECONDS_PER_DAY`**: Microseconds in a day (`86,400,000,000`).
- **`NANOSECONDS_PER_DAY`**: Nanoseconds in a day (`86,400,000,000,000`).

---

## 3. Usage Example

Below is an example of how to use these constants for time calculations:

### Code Example
```python
from thalesians.adiutor.times import SECONDS_PER_MINUTE, MINUTES_PER_HOUR, SECONDS_PER_HOUR

# Calculate the number of seconds in an hour
seconds_in_hour = SECONDS_PER_MINUTE * MINUTES_PER_HOUR
print(f"Seconds in an hour: {seconds_in_hour}")

# Verify the predefined constant
assert seconds_in_hour == SECONDS_PER_HOUR
```

### Output
```
Seconds in an hour: 3600
```

---

## 4. Unit Test Example

The following unit tests validate the correctness of the constants in the `times` module:

```python
import unittest
import thalesians.adiutor.times as times

class TestTimes(unittest.TestCase):
    def test_units(self):
        # Basic Units
        self.assertEqual(times.NANOSECONDS_PER_MICROSECOND, 1000)
        self.assertEqual(times.MICROSECONDS_PER_MILLISECOND, 1000)
        self.assertEqual(times.MILLISECONDS_PER_SECOND, 1000)
        self.assertEqual(times.SECONDS_PER_MINUTE, 60)
        self.assertEqual(times.MINUTES_PER_HOUR, 60)
        self.assertEqual(times.HOURS_PER_DAY, 24)

        # Derived Units
        self.assertEqual(times.NANOSECONDS_PER_MILLISECOND, 1_000_000)
        self.assertEqual(times.MICROSECONDS_PER_SECOND, 1_000_000)
        self.assertEqual(times.NANOSECONDS_PER_SECOND, 1_000_000_000)
        self.assertEqual(times.MILLISECONDS_PER_MINUTE, 60_000)
        self.assertEqual(times.SECONDS_PER_HOUR, 3_600)
        self.assertEqual(times.NANOSECONDS_PER_HOUR, 3_600_000_000_000)
        self.assertEqual(times.SECONDS_PER_DAY, 86_400)
        self.assertEqual(times.MILLISECONDS_PER_DAY, 86_400_000)
        self.assertEqual(times.NANOSECONDS_PER_DAY, 86_400_000_000_000)

if __name__ == '__main__':
    unittest.main()
```

---

## 5. Conclusion

The `thalesians.adiutor.times` module provides a robust and easy-to-use collection of constants for handling time-based calculations. By using these constants, you can ensure accuracy and consistency in your time-related computations.
