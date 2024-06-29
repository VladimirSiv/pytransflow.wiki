Evaluation of conditions in pytransflow is done using
[simpleeval](https://pypi.org/project/simpleeval/) library. This library allows
us to extend the list of available evaluation functions.

## Functions

For example, we can define our `custom()` function and use it in condition
expressions

```python
from pytransflow.core import Flow, SimpleEval


def custom():
    ...

SimpleEval.add_function(
    name="custom",
    function=custom
)

records = [...]    
flow = Flow(name="test")
flow.process(records)
```

and then use it in a transformation

```yaml
transformations:
  - add_field:
      name: b
      value: 1
      condition: "custom(@a/b/c) == 'A'"
```

> Note: `simpleeval` comes with a built-in set of functions, if you define
> the same function name, the built-in function will be overridden in runtime
