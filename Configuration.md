Note, this is in-progress on the dev branch, and as a result many features are still being worked on.

There are two levels of configuration, the first being global configuration that applies to all decorators, and the second being decorator arguments that override global configuration.

## Configuration Options

These are tentatively as follows.

* `recursion_depth`
    * For iterables, how deep to recurse into nested structures.
    * `-1` means unlimited recursion
    * `0` just checks that some iterable is of that type, for instance `foo: List[str]` is just checked that it's a list.
    * `1` checks that the item is of the corresponding type (as `0` does) and also that every element matches its signature
    * etc.
* `iterable_size`
    * For iterables, how many items to check
    * `-1` means check no items (as with recursion depth, `foo: List[str]` with `-1` just checks that it is of type `List`
    * `0` means check the first item
    * `1` means check every item
* `group`
    * "Tag" decorators and then disable or enable groups of function checks.
* `enable`
    * Turn on or off individual decorators or groups of decorators.
    * This and `group` are still in planning phase.

## Global Configuration

So some notes with this.
* `enable` is a tricky one. It is technically documented here: https://wrapt.readthedocs.io/en/latest/decorators.html#dynamically-disabling-decorators, but I'm having trouble getting it to work. As of now it uses global override as functions are read into namespace, *not* as they are run.

Ideal behavior is the decorator being enabled or disabled based on when it's run.

Example:

```python
enforce.config(enable=False)
```

## Decorator Configuration

Example:
```python
@runtime_validation(recursion_depth=0, iterable_size=0, group='best group', enable=True)
def foo(a: List[str]):
    pass
```