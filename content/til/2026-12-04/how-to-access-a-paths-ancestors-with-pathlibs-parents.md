---
title: "How to access a path’s ancestors with pathlib’s parents"
date: "2026-12-04T15:45:00+11:00"
---

In a few places in my project, I needed the path to the `src/` directory from inside a module. I’d been chaining `.parent` calls:

```python
import pathlib

# /Users/jamesbeith/project/src
_SRC_DIR = pathlib.Path(__file__).parent.parent.parent
```

It turns out there’s a [`parents`](https://docs.python.org/3/library/pathlib.html#pathlib.PurePath.parents) property, which returns an immutable sequence of the path’s logical ancestors, starting with the immediate parent:

```python
>>> list(pathlib.Path(__file__).parents)
[PosixPath('/Users/jamesbeith/project/src/project/settings'),
 PosixPath('/Users/jamesbeith/project/src/project'),
 PosixPath('/Users/jamesbeith/project/src'),
 PosixPath('/Users/jamesbeith/project'),
 PosixPath('/Users/jamesbeith'),
 PosixPath('/Users'),
 PosixPath('/')]
```

So the chain becomes a single index:

```python
# /Users/jamesbeith/project/src
_SRC_DIR = pathlib.Path(__file__).parents[2]
```

Since Python 3.10, `parents` also supports slicing and negative indexes, so `parents[-1]` gives you the root.

"Logical" means `pathlib` only works with the path’s components. It doesn’t touch the filesystem, so it won’t resolve symlinks or `..`. If either could appear in the path, call `.resolve()` first:

```python
_SRC_DIR = pathlib.Path(__file__).resolve().parents[2]
```
