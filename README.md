# Computing-Numerical-Methods-
Numerical methods in Python and MATLAB: course exercises and implementations.
# Numerical Methods

Python and MATLAB code for my Advanced Computing and Numerical Methods course. Each topic has its own folder, with separate subfolders for the two languages.

## Topics
| Folder | What it covers | Methods |
|---|---|---|
| `root-finding/` | Solving f(x) = 0 | Bisection, Newton-Raphson, secant |
| `linear-systems/` | Solving Ax = b | Gaussian elimination, LU decomposition, Jacobi, Gauss-Seidel |
| `interpolation/` | Estimating values between known data points | Lagrange, Newton divided differences, cubic splines |
| `integration/` | Approximating definite integrals | Trapezoidal rule, Simpson's rules, Gaussian quadrature |
| `differential-equations/` | Solving ordinary differential equations | Euler, Heun, fourth-order Runge-Kutta |

## Structure
numerical-methods/
├── README.md
├── LICENSE
├── root-finding/
│   ├── python/
│   └── matlab/
├── linear-systems/
│   ├── python/
│   └── matlab/
├── interpolation/
│   ├── python/
│   └── matlab/
├── integration/
│   ├── python/
│   └── matlab/
└── differential-equations/
    ├── python/
    └── matlab/
```

## Running the code

### Python

Requires Python 3 with NumPy and Matplotlib:

```
pip install numpy matplotlib
```

Run a script from the main folder, for example:

```
python root-finding/python/bisection.py
```

### MATLAB

Open the topic's `matlab` folder in MATLAB, then run the script by name in the Command Window, for example:

```
bisection
```

## Author

Ababio John Ayi

## License

Released under the MIT License. See the `LICENSE` file for details.
