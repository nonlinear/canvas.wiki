[Animate.css](https://daneden.github.io/animate.css/) provides pre-made CSS animations and Transitions.

## Install
- stop running `gulp` on your canvas project
- run `gulp animation`
- run `gulp` again

## Uninstall
- stop running `gulp` on your canvas project
- run `gulp no-animation`
- run `gulp` again

## Transition Snippets

|snippet|variables|
|---|---|
|`transition`|smooth transitions|
|`rotate`|variable is the degree (just number)|
|`scale`|1 is normal, 1+ (1.2, 1.3) scales up, 1- (.5, .7) scales down|
|`skew`|variable is degree|
|`translate`|x, y|
|`translate 3d`|x, y, z|
|`animate`|create your own animation mixin|

## Animation Snippets

|type|snippets|
|---|---|
|bounces|`bounce`, `bounceIn`, `bounceInDown`, `bounceInLeft`, `bounceInRight`, `bounceInUp`, `bounceOut`, `bounceOutDown`, `bounceOutLeft`, `bounceOutRight`, `bounceOutUp`|
|fade|`fadeIn`, `fadeInDown`, `fadeInDownBig`, `fadeInLeft`, `fadeInLeftBig`, `fadeInRight`, `fadeInRightBig`, `fadeInUp`, `fadeInUpBig`, `fadeOut`, `fadeOutDown`, `fadeOutDownBig`, `fadeOutLeft`, `fadeOutLeftBig`, `fadeOutRight`, `fadeOutRightBig`, `fadeOutUp`, `fadeOutUpBig`|
|flips|`flip`, `flipInX`, `flipInY`, `flipOutX`, `flipOutY`|
|hinges|`hingeLeft`, `hingeRight`|
|lightspeed|`lightSpeedIn`, `lightSpeedOut`|
|rolls|`rollIn`, `rollOut`, `rotateIn`, `rotateInDownLeft`, `rotateInDownRight`, `rotateInUpLeft`, `rotateInUpRight`, `rotateOut`, `rotateOutDownLeft`, `rotateOutDownRight`, `rotateOutUpLeft`, `rotateOutUpRight`|
|slides|`slideInDown`, `slideInLeft`, `slideInRight`, `slideInUp`, `slideOutDown`, `slideOutLeft`, `slideOutRight`, `slideOutUp`|
|specials|`pulse`, `shake`, `swing`, `tada`, `wiggle`, `wobble`|

Variables are, in order:

- `$duration`
- `$function`
- `$delay`
- `$count`
- `$fill`
- `$visibility`

So if you want an object to bounce, `+bounce` will do it.

If you want it to bounce with a `300ms` delay, use `+bounce($delay: 300ms)`.

If you want it to also bounce 3 times, `+bounce($delay: 300ms, $count: 3)`, etc.