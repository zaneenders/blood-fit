# blood-fit

A Blood library for decoding and encoding [`.fit` files](https://developer.garmin.com/fit/protocol/).

`fit.decode(bytes)` reads an activity. `fit.encode(activity)` writes one GPS session and lap from timestamped points. Both return `None` for invalid input.
