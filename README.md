# bidama-fairu

fairu (ファイル): files — paths and the files they name: the path properties (`absolute`, `parts`, `stem`) and the home directory, with the file verbs that are runtime primitives named by the same space

fairu (ファイル): a blue bidama: files — paths and the files they name

## Use

In a project's Bluefile:

```
source("bidama-fairu", "github:pleme-io/bidama-fairu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("fairu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/fairu/fairu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/fairu` with its history.
