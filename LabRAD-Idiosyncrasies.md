Here is a list of some common LabRAD idiosyncracsies that might catch a user off-guard.

#### Floats in the Registry
When a float is specified a number following the decimal point must be specified.

Valid:
```python
1.0
```

Invalid:
```python
1
```
The Registry editor will indicate here that there is a problem.