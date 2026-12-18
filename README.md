# portfolio-maga-homes

## Diagnose the missing motion transition

In [styles.css](styles.css), the image rule declares `transform: bottom 1s, left 1s`. That value is not a valid transform or a transition, so it does not animate the position changes. Inspect computed `transition` values when comparing the current hover behavior with the intended one.
