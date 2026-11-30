[API](API) / [stereoid.cli](stereoid.cli)

*function* · **Workflows:** Forward model · Inversion

```python
def setup_arg_parser()
```

Defined in [`stereoid/cli.py`, line 12](https://github.com/open-dramas/stereoid/blob/master/stereoid/cli.py#L12)

Create the argument parser shared by the workbench command-line tools.

#### Returns

- **argparse.ArgumentParser**: Parser with an optional positional `params_file` argument and a `--debug` flag that enables debug-level logging.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_harmony_fwd`](stereoid.cli.run_harmony_fwd) → [`setup_arg_parser`](stereoid.cli.setup_arg_parser)
- **Inversion:** [`run_harmony_inv`](stereoid.cli.run_harmony_inv) → [`setup_arg_parser`](stereoid.cli.setup_arg_parser)

## Called by

- [`stereoid.cli.run_harmony_fwd`](stereoid.cli.run_harmony_fwd) — Parse the forward-model command line and run the Harmony workbench.
- [`stereoid.cli.run_harmony_inv`](stereoid.cli.run_harmony_inv) — Parse the inversion command line and run the Harmony workbench.

<details><summary>Show source</summary>

```python
def setup_arg_parser():
    """Create the argument parser shared by the workbench command-line tools.

    Returns
    -------
    argparse.ArgumentParser
        Parser with an optional positional ``params_file`` argument and a
        ``--debug`` flag that enables debug-level logging.
    """
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "params_file",
        nargs="?",
        type=str,
        default=None,
        help="Path of the parameters file",
    )
    parser.add_argument(
        "--debug", action="store_true", default=False, help="Display debug log messages"
    )
    return parser
```

</details>
