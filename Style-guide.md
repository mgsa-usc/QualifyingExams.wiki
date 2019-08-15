Note: This style guide has been seeded with two examples. Please feel free to add more examples via a pull request.

## Display style math mode.
### Delimeters
Use `\[` and `\]` instead of `$$`.
```latex
% Good
\[
  x = 2
\]
% Bad
$$
  x = 2
$$
```

## Conventions
Use `\colon` instead of `:` in function signatures.
```latex
% Good
$f \colon X \rightarrow Y$
% Bad
$f: X \rightarrow Y$
```