## CSS Snippets

([check installation rules](snippets))

|Useful CSS Snippets||
|---|---|
|`find`|adds ugly border on object, good to ensure you are touching the right object|
|`border-box`|reverts borderbox so margin and padding counts in, not out|
|`disable`|prevents link, drag or select|
|`placeholder`|allows styling of form placeholders|
|`radius`|normal or custom radius|
|`shadow`|box or text shadow|
|`opacity`|0 to 100|
|`reset`|all, margin, padding, border, bg, list, select, shadow, outline, shadow-text, number|
|`clearfix`|adds latest clearfix hack on object|
|`scroll-hint`|adds shadow on scrolls|
|`if`|if/else SASS rules|


|Responsive Snippets||
|---|---|
|`media`|media query for major devices, or pixels (min/max)|
|`orientation`|media query for orientation|
|`for`|quick media query for major devices|

### Media Mixin as numbers

`+media(200px, max)` outputs as `@media screen and (max-width: 200px)`

|Scopes||
|---|---|
|`max`|from number to smaller|
|`min`|until number|

### Media Mixin as device names

First variable can be `ipad`, `iphone6`, `iphone5`, `iphone4`.

|Scopes||
|---|---|
|`strict`|apply __only__ to device|
|`landscape`|from landscape breakpoint to smaller|
|`portrait`|from portrait breakpoint to smaller|

[Family](https://lukyvj.github.io/family.scss/) simplifies selection of objects on a list.

To use it, type `family` and choose from the following options:
`after-first`, `all-but-first-last`, `all-but`, `at-least`, `at-most`, `between`, `even-between`, `even`, `every`, `first-child`, `first-last`, `first-of`, `first`, `from-end`, `from-first-last`, `in-between`, `last-child`, `last-of`, `last`, `middle`, `n-between`, `not-unique`, `odd-between`, `odd`, `unique`

|Color Snippets||
|---|---|
|`analogous`|gets color analogous to variable|
|`complementary`|gets color complementary to variable|
|`split`|gets color split to variable|
|`triad`|gets color triad to variable|
|`darken`|darken color (by percent)|
|`lighten`|lighten color (by percent)|

|Typography Snippets||
|---|---|
|`ellipsis`|adds ...|
|`font-face`|assigns font to CSS (default position is `app/fonts`, check [fontgen](fontgen) for more|
|`hide-text`|hides text|
|`monospace-01`|default monospace fonts|
|`sans`|default sans-serif fonts|
|`serif`|default serif fonts|
|`slab`|default slab fonts|
|`word-wrap`|wraps text|