encoder: HW timer-based driver for incremental rotary encoders
==============================================================

The pins of an incremental encoder are sampled by a periodic ``esp_timer``.
That is a deliberate design choice, not a compromise:

- any GPIO works, because nothing has to be interrupt capable;
- every encoder has its own timer and its own lock, so several encoders work at
  the same time and do not disturb each other;
- the same code runs on every supported chip, with no per-target quirks;
- contact bounce of the encoder and of the button is filtered out by the state
  machine and the dead time;
- the callback runs in a normal task, so FreeRTOS primitives, logs and the heap
  are available without the usual interrupt restrictions.

The events are reported from the timer task. The callback has to return
quickly, because every other timer of the system waits for it, and it must not
call back into the driver: ``rotary_encoder_delete()``,
``rotary_encoder_enable_acceleration()`` and
``rotary_encoder_disable_acceleration()`` refuse to run inside the callback
with ``ESP_ERR_INVALID_STATE``. Pass the events to another task through a
queue or a task notification instead.

The driver does not keep the position. ``RE_ET_CHANGED`` carries ``diff`` of
``+1`` or ``-1`` for one detent and the application adds it to its own counter.
The sign follows the order of the pins, so swapping ``pin_a`` and ``pin_b``
reverses the direction.

With ESP-IDF 6.1 and newer, ``rotary_encoder_delete()`` waits for a callback
that is already running before it frees the handle. Older versions have no way
to wait: the timer stops dispatching events and the lock orders the callbacks
that have started, but a callback that the timer task has dispatched and that
has not taken the lock yet can still run after the handle is freed, so on those
versions delete the encoder when the events are no longer expected.

Wiring
------

``pin_a`` and ``pin_b`` are the quadrature outputs, ``pin_btn`` is the push
button or ``GPIO_NUM_NC`` when the encoder has none. A common encoder pulls
each output to ground in turn, so the inputs need pull-ups:
``enable_internal_pullup`` enables the internal ones, and external resistors
are a better choice for long wires.

``btn_pressed_level`` is the level of the pressed button: ``0`` for a button
wired to ground, ``1`` for a button wired to the supply. With ``1`` the button
needs a pull-down, because ``enable_internal_pullup`` only enables pull-ups;
fit an external resistor or call ``gpio_set_pull_mode()`` before creating the
encoder.

Choosing the polling interval
-----------------------------

The interval is ``CONFIG_RE_INTERVAL_US``, 1000 µs by default, adjustable from
100 to 10000 µs. One detent takes four polls, so the default resolves turns up
to 250 detents per second, far beyond what a hand does, and a button press of
tens of milliseconds is sampled dozens of times. Lower the value when the
encoder is driven by something faster than a hand or when the sampling jitter
of a loaded system matters; raise it when the timer load matters.

The interval is fixed at build time and is not a part of the per-encoder
configuration: the button timings are counted in polls, so a long press is a
number of intervals and the value has to be the same for the whole run.

Button events
-------------

The button produces ``RE_ET_BTN_PRESSED`` on the press, ignores the contact for
``btn_dead_time_us``, produces ``RE_ET_BTN_LONG_PRESSED`` when the button is
held longer than ``btn_long_press_time_us``, and ``RE_ET_BTN_RELEASED`` on the
release. A release before the long press threshold adds
``RE_ET_BTN_CLICKED`` right after ``RE_ET_BTN_RELEASED``; a release after a
long press does not produce a click, so a menu can use the click for "select"
and the long press for "back" without extra state.

Acceleration
------------

``rotary_encoder_enable_acceleration()`` multiplies ``diff`` when the detents
come faster than ``acceleration_threshold_ms``: the multiplier is
``coeff / interval_ms``, with the interval clamped to
``acceleration_cap_ms``. The coefficient sets the strength; a coefficient of
100 makes a fast turn advance the value much faster than a slow one. ``0`` and
``1`` disable the effect, and so does
``rotary_encoder_disable_acceleration()``.

 .. doxygenfile:: encoder.h
