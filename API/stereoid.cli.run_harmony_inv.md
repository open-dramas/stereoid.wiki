[API](API) / [stereoid.cli](stereoid.cli)

*function* · **Workflows:** Inversion

```python
def run_harmony_inv()
```

Defined in [`stereoid/cli.py`, line 103](https://github.com/open-dramas/stereoid/blob/master/stereoid/cli.py#L103)

Parse the inversion command line and run the Harmony workbench.

#### Parameters

- **None**

#### Returns

- **None**: The function exits the process after the inversion completes.

The command reads the inversion configuration path and delegates the retrieval workflow to [`run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion).

## Calls

- [`stereoid.cli.setup_arg_parser`](stereoid.cli.setup_arg_parser) — Create the argument parser shared by the workbench command-line tools.
- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def run_harmony_inv():
    """
    Parse the inversion command line and run the Harmony workbench.

    Parameters
    ----------
    None

    Returns
    -------
    None
        The function exits the process after the inversion completes.

    The command reads the inversion configuration path and delegates the
    retrieval workflow to ``run_scenario.run_inversion``.
    """
    main_logger = logging.getLogger()
    main_logger.handlers = []
    handler = logging.StreamHandler()
    handler.setLevel(logging.DEBUG)
    main_logger.addHandler(handler)
    main_logger.setLevel(logging.INFO)

    parser = setup_arg_parser()
    args = parser.parse_args()
    if args.params_file is None:
        main_logger.error("Please specify a parameter file")
        sys.exit(1)
    if args.debug is True:
        main_logger.setLevel(logging.DEBUG)

    file_param = args.params_file
    #p = tools.load_python_file(file_param)
    try:
        run_scenario.run_inversion(file_param)  # , args.die_on_error)
    except KeyboardInterrupt:
        main_logger.error("\nInterrupted by user (Ctrl+C)")
        sys.exit(1)
    sys.exit(0)
```

</details>
