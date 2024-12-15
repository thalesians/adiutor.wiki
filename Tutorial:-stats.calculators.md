
# Incremental Calculators Tutorial

This tutorial provides an overview of incremental calculators available in the `thalesians.adiutor.stats.calculators` module, with examples and descriptions for their usage in statistical computations.

---

## 1. Overview

### Purpose
The `thalesians.adiutor.stats.calculators` module offers a collection of incremental calculators for performing statistical computations on streaming or batch data. Incremental calculators allow for efficient computation of statistics without requiring the entire dataset to be stored in memory.

---

## 2. Supported Calculators

### Arithmetic Mean Incremental Calculator
Computes the arithmetic mean of the data incrementally.

#### Example:
```python
from thalesians.adiutor.stats.calculators import ArithmeticMeanIncrementalCalculator

data = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
calculator = ArithmeticMeanIncrementalCalculator()

for datum in data:
    calculator.append(datum)

mean = calculator.get_statistic()
print(mean)  # Outputs the arithmetic mean
```

---

### Geometric Mean Incremental Calculator
Computes the geometric mean of the data incrementally.

#### Example:
```python
from thalesians.adiutor.stats.calculators import GeometricMeanIncrementalCalculator
import scipy.stats.mstats

data = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
calculator = GeometricMeanIncrementalCalculator()

for datum in data:
    calculator.append(datum)

gmean = calculator.get_statistic()
print(gmean)  # Outputs the geometric mean
```

---

### Harmonic Mean Incremental Calculator
Computes the harmonic mean of the data incrementally.

#### Example:
```python
from thalesians.adiutor.stats.calculators import HarmonicMeanIncrementalCalculator

data = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
calculator = HarmonicMeanIncrementalCalculator()

for datum in data:
    calculator.append(datum)

hmean = calculator.get_statistic()
print(hmean)  # Outputs the harmonic mean
```

---

### Variance Incremental Calculator
Computes the variance of the data incrementally.

#### Example:
```python
from thalesians.adiutor.stats.calculators import VarianceIncrementalCalculator

data = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
calculator = VarianceIncrementalCalculator()

for datum in data:
    calculator.append(datum)

variance = calculator.get_statistic()
print(variance)  # Outputs the variance
```

---

### Covariance Incremental Calculator
Computes the covariance between two datasets incrementally.

#### Example:
```python
from thalesians.adiutor.stats.calculators import CovarianceIncrementalCalculator
import numpy as np

data_1 = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
data_2 = [.78, .90, .32, .32, .32, .12, .65, .90, .09, .10]
calculator = CovarianceIncrementalCalculator(ddof=1)

for datum_1, datum_2 in zip(data_1, data_2):
    calculator.append((datum_1, datum_2))

covariance = calculator.get_statistic()
print(covariance)  # Outputs the covariance
```

---

### Window Calculator
Applies a specified calculator over a fixed-size sliding window.

#### Example:
```python
from thalesians.adiutor.stats.calculators import WindowCalculator, ArithmeticMeanIncrementalCalculator

data = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
window_size = 3
calculator = WindowCalculator(ArithmeticMeanIncrementalCalculator(), window_size=window_size)

for datum in data:
    calculator.append(datum)

window_mean = calculator.get_statistic()
print(window_mean)  # Outputs the mean over the last `window_size` elements
```

---

## 3. Unit Tests

Below is a sample unit test for validating the functionality of the calculators:

```python
import unittest
import numpy as np
import numpy.testing as npt
import scipy.stats.mstats
from thalesians.adiutor.stats.calculators import *

class TestBasicStatistics(unittest.TestCase):
    def setUp(self):
        self.data_1 = [.34, .65, .21, .43, .23, .23, .12, .54, .98, .32]
        self.data_2 = [.78, .90, .32, .32, .32, .12, .65, .90, .09, .10]
    
    def test_arithmetic_mean_incremental_calculator(self):
        calculator = ArithmeticMeanIncrementalCalculator()
        for datum in self.data_1:
            calculator.append(datum)
        actual = calculator.get_statistic()
        expected = np.mean(self.data_1)
        npt.assert_almost_equal(actual, expected)

    def test_geometric_mean_incremental_calculator(self):
        calculator = GeometricMeanIncrementalCalculator()
        for datum in self.data_1:
            calculator.append(datum)
        actual = calculator.get_statistic()
        expected = scipy.stats.mstats.gmean(self.data_1)
        npt.assert_almost_equal(actual, expected)

    # Additional unit tests for other calculators...
        
if __name__ == '__main__':
    unittest.main()
```

---

## 4. Conclusion

Incremental calculators in `thalesians.adiutor.stats.calculators` are highly useful for efficient statistical computations on streaming data. With support for various means, deviations, variance, and covariance, they offer robust solutions for real-time analytics.

For more detailed usage, refer to the official documentation.
