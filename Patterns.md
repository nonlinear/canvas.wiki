Patterns are an extension of [patternbolt](http://buseca.github.io/patternbolt) project.

## Install
- stop running `gulp` on your canvas project
- run `gulp patterns`
- run `gulp` again

## Uninstall
- stop running `gulp` on your canvas project
- run `gulp no-patterns`
- run `gulp` again

|snippet|description|
|---|---|
|`pattern`|pattern mixin|
|`knockout`|Applies pattern effects on text|

Variables are, in order:
- `$pattern` (see below)
- `$size` (in px)
- `$background-color`
- `$foreground-color`
- `$background-alpha` (defaults to 1)
- `$foreground-alpha` (defaults to 1)

|type|pattern|
|---|---|
|lines|`lines-a`, `lines-b`, `lines-c`|
|lines-down|`lines-down-a`, `lines-down-b`, `lines-down-c`|
|lines-up|`lines-up-a`, `lines-up-b`, `lines-up-c`|
|lines-vert|`lines-vert-a`, `lines-vert-b`, `lines-vert-c`|
|cross|`cross-a`, `cross-b`, `cross-c`|
|cross-thin|`cross-thin-a`, `cross-thin-b`, `cross-thin-c`|
|candy|`candy-a`, `candy-b`, `candy-c`|
|dots|`dots-a`, `dots-b`, `dots-c`|
|noise|`noise-a`, `noise-b`, `noise-c`|
|grid|`grid-a`|
