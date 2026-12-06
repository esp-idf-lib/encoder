# esp-idf-lib/encoder

[![Build examples](https://github.com/esp-idf-lib/encoder/actions/workflows/build.yml/badge.svg)](https://github.com/esp-idf-lib/encoder/actions/workflows/build.yml)
[![Build docs](https://github.com/esp-idf-lib/encoder/actions/workflows/build-docs.yml/badge.svg)](https://github.com/esp-idf-lib/encoder/actions/workflows/build-docs.yml)
[![Validation](https://github.com/esp-idf-lib/encoder/actions/workflows/validate-component.yml/badge.svg)](https://github.com/esp-idf-lib/encoder/actions/workflows/validate-component.yml)

Driver for incremental rotary encoders with an optional push button.

* [Documentation](https://esp-idf-lib.github.io/encoder/)
* [Repository](https://github.com/esp-idf-lib/encoder)
* [Issues](https://github.com/esp-idf-lib/encoder/issues)
* [Discussions and questions](https://github.com/esp-idf-lib/core/discussions)
* [Component page at the ESP Component Registry](https://components.espressif.com/components/esp-idf-lib/encoder)

The encoder is sampled by a periodic `esp_timer`, not by interrupts. That is a
deliberate choice, and it is what makes the driver pleasant to use:

- **Any pin works.** No interrupt-capable pins, no pin conflicts with the
  peripherals that want them, no `IRAM_ATTR` handlers.
- **As many encoders as you like.** Every encoder has its own timer and its own
  lock, and they do not disturb each other.
- **One code path on every chip.** ESP32, S2, S3, C3, C6, H2 — the same driver,
  the same behaviour, no per-target quirks.
- **Contact bounce is not your problem.** The dead time and the state machine
  hide the bounce of both the encoder and the button.
- **Nothing runs in interrupt context.** The callback is a normal task
  callback, so you can use FreeRTOS primitives, logs and the heap without the
  usual ISR gymnastics.

Events are delivered through a callback:

- `RE_ET_CHANGED` with `diff` of `+1` or `-1` for every detent;
- `RE_ET_BTN_PRESSED`, `RE_ET_BTN_RELEASED`, `RE_ET_BTN_CLICKED` and
  `RE_ET_BTN_LONG_PRESSED` for the button.

The driver does not keep the position for you: the callback gets the movement
as a delta, and the application adds it to its own counter, as the example
does. This keeps the driver free of decisions about what a position means.

## Installation

```sh
idf.py add-dependency esp-idf-lib/encoder
```

## Hardware

`pin_a` and `pin_b` are the two quadrature outputs, `pin_btn` is the push
button or `GPIO_NUM_NC` when the encoder has none. A common encoder pulls each
pin to ground in turn, so the pins need pull-ups: `enable_internal_pullup`
turns on the internal ones, or fit external resistors, which are more
forgiving with long wires.

`btn_pressed_level` says which level the pressed button produces: `0` for a
button to ground, `1` for a button to the supply. With `1` the button needs a
pull-down, either external or set with `gpio_set_pull_mode()` before the
encoder is created, because `enable_internal_pullup` only enables pull-ups.

## Usage

```c
#include <encoder.h>

static void on_event(const rotary_encoder_event_t *event, void *ctx)
{
    int32_t *position = ctx;

    if (event->type == RE_ET_CHANGED)
        *position += event->diff;
}

rotary_encoder_config_t config = ROTARY_ENCODER_DEFAULT_CONFIG();
config.pin_a = GPIO_NUM_16;
config.pin_b = GPIO_NUM_17;
config.pin_btn = GPIO_NUM_18;
config.callback = on_event;
config.callback_ctx = &position;

rotary_encoder_handle_t encoder;
ESP_ERROR_CHECK(rotary_encoder_create(&config, &encoder));
```

`ROTARY_ENCODER_DEFAULT_CONFIG()` fills the options from `menuconfig`: a 1 ms
polling interval, 10 ms button dead time, 500 ms long press threshold, and
acceleration threshold 200 ms with a 4 ms cap.

### The polling interval

`CONFIG_RE_INTERVAL_US` (default 1000 µs, range 100…10000) is the only tuning
knob that matters. A full detent takes four polls, and a human hand turns the
encoder at a few detents per second, so the default has a lot of headroom: it
resolves detents up to 250 per second, far beyond what a knob is turned to,
and a button press lasts tens of milliseconds, so it is sampled dozens of
times. Lower the interval only if the encoder is turned by something faster
than a hand, or if the pins are shared with a load that makes the sampling
jitter; raise it if the timer load matters.

The interval is fixed at build time rather than per encoder because the button
timings are counted in polls: a long press is a number of intervals, so the
value has to be the same for the whole run.

### The callback runs in the timer task

The callback is called from the `esp_timer` task with the lock of the encoder
held, so it has to return quickly: a slow callback delays every other timer in
the system, not only this encoder. Do not call `rotary_encoder_delete()`,
`rotary_encoder_enable_acceleration()` or
`rotary_encoder_disable_acceleration()` for the same encoder from inside the
callback — deleting frees the handle the callback is running on, the other two
try to take a lock that is already held, and both return
`ESP_ERR_INVALID_STATE`. Publish the event, for example through a queue, and do
the work in another task. The example uses a queue of 32 events and counts the
events that did not fit, because the callback cannot wait for space.

## Acceleration

`rotary_encoder_enable_acceleration(encoder, coeff)` turns the counter into an
accelerated one: when the time since the previous detent is below
`acceleration_threshold_ms`, `diff` is multiplied by `coeff / interval_ms`,
with the interval clamped to `acceleration_cap_ms`. A coefficient of 100 makes
a fast turn move the value much faster than a slow one, which is what a menu
wants. `0` and `1` disable the effect, and so does
`rotary_encoder_disable_acceleration()`.

## The button

The button is sampled like the encoder pins. After a press the driver ignores
the button for `btn_dead_time_us`, which hides the contact bounce. Holding it
for `btn_long_press_time_us` produces `RE_ET_BTN_LONG_PRESSED`. Releasing a
button that was pressed but not held long enough produces `RE_ET_BTN_RELEASED`
immediately followed by `RE_ET_BTN_CLICKED`; releasing after a long press
produces only `RE_ET_BTN_RELEASED`. So a menu can use a click for "select" and
a long press for "back" without any extra state in the application.

## Deleting the encoder

`rotary_encoder_delete()` stops the timer, frees the handle and returns the
GPIO pins to the floating input state. With ESP-IDF 6.1 and newer it also waits
for a callback that is already running, so the handle is never freed under it.
On older versions the timer stops dispatching and the lock orders the callbacks
that have started, but a callback dispatched by the timer task that has not
taken the lock yet can still run after the handle is freed; on those versions
delete the encoder when the events are no longer expected, for example after
the buttons have been idle for a polling interval.

## Example

`examples/default` creates one encoder with a button, forwards the events to a
queue and prints them from a task: the value on `RE_ET_CHANGED`, the button
events, and the events that were lost because the queue was full. A click
enables acceleration with coefficient 100, a long press disables it.

## Support

For questions and discussions about the component, please use
[Discussions](https://github.com/esp-idf-lib/core/discussions)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).

## Contributing

Please read [CONTRIBUTING.md](https://github.com/esp-idf-lib/core/blob/main/CONTRIBUTING.md)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).
