[API](API) / [stereoid.oceans.io.write_tools](stereoid.oceans.io.write_tools)

*function* · **Workflows:** Forward model

```python
def _format_cfg_value(value, name)
```

Defined in [`stereoid/oceans/io/write_tools.py`, line 848](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/write_tools.py#L848)

Format a value as text that `drama.io.cfg.ConfigFile` can read back.

#### Parameters

- **value** (object): Value to format: None, bool, number, string, path, or a 1-D or two-row list, tuple or array.
- **name** (str): Parameter name, used in error messages.

#### Returns

- **str**: Text representation of `value`.

#### Raises

- **TypeError**: If the type, or the element type of an array, is not supported.
- **ValueError**: If a string contains unsupported characters or an array is empty or has an unsupported shape.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`save_config`](stereoid.oceans.io.write_tools.save_config) → [`_format_cfg_value`](stereoid.oceans.io.write_tools._format_cfg_value)

## Called by

- [`stereoid.oceans.io.write_tools.save_config`](stereoid.oceans.io.write_tools.save_config) — Save a forward-model configuration alongside its run outputs.

<details><summary>Show source</summary>

```python
def _format_cfg_value(value, name):
    """Format a value as text that ``drama.io.cfg.ConfigFile`` can read back.

    Parameters
    ----------
    value : object
        Value to format: None, bool, number, string, path, or a 1-D or two-row
        list, tuple or array.
    name : str
        Parameter name, used in error messages.

    Returns
    -------
    str
        Text representation of ``value``.

    Raises
    ------
    TypeError
        If the type, or the element type of an array, is not supported.
    ValueError
        If a string contains unsupported characters or an array is empty or has
        an unsupported shape.
    """
    if isinstance(value, os.PathLike):
        value = os.fspath(value)
    if isinstance(value, np.generic):
        value = value.item()
    if isinstance(value, np.ndarray):
        if value.ndim > 2:
            raise TypeError(
                f"Cannot write {name}: arrays with more than 2 dimensions are unsupported."
            )
        value = value.tolist()

    if value is None:
        return "None"
    if isinstance(value, bool):
        return "True" if value else "False"
    if isinstance(value, (int, float)):
        return repr(value)
    if isinstance(value, str):
        if not re.fullmatch(r"[ \w\s\\:.,/'\-\[\]]+", value):
            raise ValueError(
                f"Cannot write {name}: string contains characters unsupported by ConfigFile."
            )
        return value
    if isinstance(value, (list, tuple)):
        if not value:
            raise ValueError(f"Cannot write {name}: empty arrays are unsupported by ConfigFile.")
        if all(isinstance(item, str) for item in value):
            for item in value:
                if (
                    not re.fullmatch(r"[ \w\s\\:.,/'\-\[\]]+", item)
                    or "," in item
                    or "'" in item
                ):
                    raise ValueError(f"Cannot write {name}: unsupported character in string array value.")
            return "[" + ",".join(f"'{item}'" for item in value) + "]"
        if all(isinstance(item, (list, tuple)) for item in value):
            if len(value) != 2 or any(not row for row in value):
                raise ValueError(
                    f"Cannot write {name}: ConfigFile only supports 2-row numeric arrays."
                )
            if any(
                not all(isinstance(item, (int, float)) and not isinstance(item, bool) for item in row)
                for row in value
            ):
                raise TypeError(f"Cannot write {name}: 2D arrays must contain numeric values.")
            return "[" + ",".join(
                "[" + ",".join(repr(item) for item in row) + "]" for row in value
            ) + "]"
        if all(isinstance(item, bool) for item in value):
            return "[" + ",".join("True" if item else "False" for item in value) + "]"
        if all(isinstance(item, (int, float)) and not isinstance(item, bool) for item in value):
            return "[" + ",".join(repr(item) for item in value) + "]"

    raise TypeError(
        f"Cannot write {name}: unsupported config value type {type(value).__name__}."
    )
```

</details>
