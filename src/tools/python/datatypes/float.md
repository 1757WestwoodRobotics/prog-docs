# Float

Floating point numbers, or floats, in python is anything that has a decimal. Most of the time, types will "upgrade" to float if doing anything where that data is important
```py
print(1.1 + 2.2)   # => 3.3000000000000003 (floats have tiny binary rounding!)
print(10.0 / 3)    # => 3.3333333333333335
print(10 / 3.0)    # => 3.3333333333333335 note: float division will always return a float
print(10 / 3)      # => 3.3333333333333335 regardless of what types were used
print(6.6 * 5.4)   # => 35.64
```


{{#authors lmaxwell24}}