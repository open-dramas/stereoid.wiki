[API](API) / [stereoid.cli](stereoid.cli)

*function* · **Workflows:** Forward model

```python
def run_harmony_fwd()
```

Defined in [`stereoid/cli.py`, line 36](https://github.com/open-dramas/stereoid/blob/master/stereoid/cli.py#L36)

Parse the forward-model command line and run the Harmony workbench.

#### Parameters

- **None**

#### Returns

- **None**: The function exits the process with status 0 after a successful run.

## Calls

- [`stereoid.cli.setup_arg_parser`](stereoid.cli.setup_arg_parser) — Create the argument parser shared by the workbench command-line tools.
- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def run_harmony_fwd():
    """
    Parse the forward-model command line and run the Harmony workbench.

    Parameters
    ----------
    None

    Returns
    -------
    None
        The function exits the process with status 0 after a successful run.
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
        run_scenario.run_stereoid_fwd(file_param)  # , args.die_on_error)
    except KeyboardInterrupt:
        main_logger.error("\nInterrupted by user (Ctrl+C)")
        sys.exit(1)
    sys.exit(0)
```

</details>
