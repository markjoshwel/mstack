# samples

Mark's own code, written by hand, trimmed but not reworded. Read it for how
it is laid out. Do not copy it line for line: the docstring layout here is
older than the meadow format, and he would write some of it better now.

## a body in paragraphs (tomlantic, 2024)

```python
def set_toml_field(
    document: TOMLDocument,
    location: Union[str, Tuple[str, ...]],
    value: Any,
) -> None:
    """
    sets a toml documents field by it's location. not recommended for general use, but
    useful when setting fields programatically

    raises `KeyError` if the field does not exist, or a `LookupError` if attempting to
    set a field in a non-table

    if handling for errors, handle `KeyError` before `LookupError` as `LookupError` is
    the base class for `KeyError`
    """

    if isinstance(location, str):
        location = tuple(location.split("."))

    field: Union[tomlitems.Table, TOMLDocument] = document
    current_loc: List[str] = []

    for loc in location[:-1]:
        current_loc.append(loc)

        if loc not in field:
            field[loc] = table()
        target = field[loc]

        if not isinstance(target, (tomlitems.Table, TOMLDocument)):
            raise LookupError(
                f"attempting to set a field inside a non-table "
                f"at location '{'.'.join(current_loc)}'"
            )

        field = target

    field[location[-1]] = value
```

## a failure as a value, checked one step at a time (surplus, 2023)

```python
            # get latlong and handle result
            latlong_result = query.to_lat_long_coord(geocoder=behaviour.geocoder)

            if not latlong_result:
                return Result[str]("", error=latlong_result.error)

            if behaviour.debug:
                print(f"debug: {latlong_result.get()=}", file=behaviour.stderr)

            # perform operation
            return Result[str](str(latlong_result.get()))

        case _:
            return Result[str](
                "", error=f"unknown conversion result type '{behaviour.convert_to_type}'"
            )
```

## a default that fails loudly (surplus, 2023)

```python
        case _:
            raise NotImplementedError(
                f"unknown mode '{mode}' (expected a TextGenerationEnum)"
            )
```

## a docstring that says what the type cannot (sidestepper.py, 2024)

```python
def match_trytrytry(self, file: Path) -> Path | None:
    """
    same as match, but also checks if the gitignore files ignore any parent directories;
    horribly slow and dumb, thus the name 'trytrytry'

    returns the ignored parent path if the file is ignored, None otherwise
    """
```

## comments and logs in another language (c#, 2024)

```csharp
public enum FirebaseConnectionStatus
{
    NotConnected,
    Connected,
    UpdateRequired, // "a required system component is out of date"
    Updating, // "a required system component is updating, retrying in a bit..."
    ExternalError, // "a system component is disabled, invalid, missing, or permissions are insufficient"
    InternalError // "an unknown error occurred"
}
```

```csharp
throw new Exception("CommonMenu: Game not set (was base.OnEnable() or PostEnable() called?)");
```

The whole files, if you can reach them:

- https://github.com/markjoshwel/tomlantic/blob/v0.2.1/tomlantic/tomlantic.py
- https://github.com/markjoshwel/Depot/blob/main/ReStepper/restepper.py
- https://gist.github.com/markjoshwel/f4fca0427ef98dd4be397acd6c6086d9
