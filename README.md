# Python Default Argument Values

## Overview
This example demonstrates how to pre-define a value for a function argument using a default parameter.
When a value for that parameter is not provided during the call, Python uses the default.
If a value is provided, it replaces the default.

## Example Code
```python
def name(first_name, last_name="Smith"):
	print(first_name, last_name)

name("Andy")
name("Betty", "Johnson")
```

## Output
```text
Andy Smith
Betty Johnson
```

## How It Works
1. `last_name` has a default value of `"Smith"`.
2. `name("Andy")` passes only `first_name`, so Python uses the default `last_name`.
3. `name("Betty", "Johnson")` passes both values, so `"Johnson"` overrides the default.

## Key Rule
Default argument values make function calls shorter and clearer when a common value is used frequently, while still allowing callers to override that value when needed.
# Default_Function_Argument
