---
title: Dates and times
description: Format dates and times with :date, :time, and :datetime - date fields and styles, time precision, 12 and 24 hour clocks, ISO 8601 local text operands, calendars, and wall times.
group: Functions
order: 80
---

`:date`, `:time`, and `:datetime` format wall times in the message's locale: month and weekday names, field ordering, clock convention, and calendar. Provide `bintl.CalendarSystem` (such as `bintl.GregorianCalendar`) when formatting messages that use date/time functions.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let when: bintl.DateTime = bintl.DateTime.new(2026i32, 10u8, 27u8, 15u8, 45u8, 30u8)?
    let args: bi18n.Args = bi18n.Args.new().with_datetime("when", when)
    let message: bi18n.Message = bi18n.Message.parse(r"{$when :date style=long}, {$when :time}")?

    assert message.format(bintl.parse_locale("en-US")?, args) == "October 27, 2026, 3:45\u{202f}PM"
    assert message.format(bintl.parse_locale("de-DE")?, args) == "27. Oktober 2026, 15:45"
    assert message.format(bintl.parse_locale("ja")?, args) == "2026年10月27日, 15:45"
}
```

The `\u{202f}` before `PM` is the CLDR narrow no-break space.

## Operands: `bintl.DateTime` or ISO 8601 local text

A date operand is a `bintl.DateTime` on the ISO calendar. Build one with `bintl.DateTime.date(y, m, d)?` (midnight) or `bintl.DateTime.new(y, m, d, h, min, s)?`. String operands are parsed by `bintl.DateTime.parse_iso_local`:

| Text | Reads as |
|---|---|
| `2026-10-27` | Midnight at the start of that day. |
| `2026-10-27T15:45` | Date and time; seconds are optional. |
| `2026-10-27T15:45:30.5` | Date and time with fractional seconds. |

The separator must be `T` (or `t`). Strings with a zone suffix (`Z`, `+01:00`), a space instead of `T`, or invalid calendar dates fail with `BadOperand`. Literals work too: `{|2026-10-27T09:05| :time}`.

### There is no time zone

`bintl.DateTime` represents a wall clock with no time zone or offset. Convert instants to the user's local offset before formatting:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    // 2026-10-27T15:45:00Z, shown in UTC+1 (+3600 seconds).
    let local: bintl.DateTime = bintl.DateTime.from_unix_millis(1793115900000i64, 3600i32)?
    let message: bi18n.Message = bi18n.Message.parse(r"{$when :time}")?
    let args: bi18n.Args = bi18n.Args.new().with_datetime("when", local)
    assert message.format(bintl.parse_locale("de")?, args) == "16:45"
}
```

## `:date`

| Option | Values | Default |
|---|---|---|
| `style` | `full`, `long`, `medium`, `short` (`full` adds the weekday) | `medium` |
| `length` | Same values; `style` wins when both are supplied | |
| `fields` | `year-month-day`, `year-month-day-weekday`, `month-day`, `month-day-weekday`, `day`, `day-weekday`, `weekday`, `month`, `year-month`, `year` | `year-month-day` |

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let args: bi18n.Args = bi18n.Args.new().with_datetime("d", bintl.DateTime.new(2026i32, 10u8, 27u8, 15u8, 45u8, 30u8)?)
    let en: bintl.Locale = bintl.parse_locale("en-US")?

    assert bi18n.Message.parse(r"{$d :date}")?.format(en, args) == "Oct 27, 2026"
    assert bi18n.Message.parse(r"{$d :date style=full}")?.format(en, args) == "Tuesday, October 27, 2026"
    assert bi18n.Message.parse(r"{$d :date style=short}")?.format(en, args) == "10/27/26"
    assert bi18n.Message.parse(r"{$d :date fields=month-day length=long}")?.format(en, args) == "October 27"
    assert bi18n.Message.parse(r"{$d :date fields=year-month length=long}")?.format(en, args) == "October 2026"
    assert bi18n.Message.parse(r"{$d :date fields=weekday}")?.format(en, args) == "Tue"
}
```

## `:time`

| Option | Values | Default |
|---|---|---|
| `style` | `short` (minute precision), `medium`, `long`, `full` (second precision) | `short` |
| `precision` | `hour`, `minute`, `second` (overrides `style`) | `minute` |
| `hour12` | `true` (12-hour clock), `false` (24-hour clock) | locale's clock |
| `hourCycle` | `h11`, `h12`, `h23`, `h24` (overrides `hour12`) | locale's clock |

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let args: bi18n.Args = bi18n.Args.new().with_datetime("t", bintl.DateTime.new(2026i32, 10u8, 27u8, 15u8, 45u8, 30u8)?)

    assert bi18n.Message.parse(r"{$t :time}")?.format(bintl.parse_locale("en-US")?, args) == "3:45\u{202f}PM"
    assert bi18n.Message.parse(r"{$t :time precision=hour}")?.format(bintl.parse_locale("en-US")?, args) == "3\u{202f}PM"
    assert bi18n.Message.parse(r"{$t :time precision=second hour12=false}")?.format(bintl.parse_locale("en-US")?, args) == "15:45:30"
    assert bi18n.Message.parse(r"{$t :time}")?.format(bintl.parse_locale("en-GB")?, args) == "15:45"
    assert bi18n.Message.parse(r"{$t :time}")?.format(bintl.parse_locale("en-US-u-hc-h23")?, args) == "15:45"
}
```

A `-u-hc-` extension on the locale sets the default clock for every time in the message; `hour12` or `hourCycle` in the message overrides it.

## `:datetime`

`:datetime` combines date options (prefixed `date`) and time options (prefixed `time`):

| Option | Same as | Values |
|---|---|---|
| `dateStyle` | `:date style` | `full`, `long`, `medium`, `short` |
| `dateLength` | `:date length` | same as `dateStyle` |
| `dateFields` | `:date fields` | same as `:date fields` |
| `timeStyle` | `:time style` | `full`, `long`, `medium`, `short` |
| `timePrecision` | `:time precision` | `hour`, `minute`, `second` |
| `hour12`, `hourCycle` | same as `:time` | |

With neither date nor time options, `:datetime` outputs a medium date plus a minute-precision time. With only date options it formats only the date; with only time options only the time; with both, both:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let args: bi18n.Args = bi18n.Args.new().with_datetime("d", bintl.DateTime.new(2026i32, 10u8, 27u8, 15u8, 45u8, 30u8)?)

    assert bi18n.Message.parse(r"{$d :datetime}")?.format(bintl.parse_locale("en-US")?, args) == "Oct 27, 2026, 3:45\u{202f}PM"
    assert bi18n.Message.parse(r"{$d :datetime dateStyle=full}")?.format(bintl.parse_locale("en-US")?, args) == "Tuesday, October 27, 2026"
    assert bi18n.Message.parse(r"{$d :datetime timeStyle=long}")?.format(bintl.parse_locale("en-US")?, args) == "3:45:30\u{202f}PM"
    assert bi18n.Message.parse(r"{$d :datetime dateStyle=long timeStyle=short}")?.format(bintl.parse_locale("de-DE")?, args) == "27. Oktober 2026 um 15:45"
    assert bi18n.Message.parse(r"{$d :datetime dateStyle=full timeStyle=short}")?.format(bintl.parse_locale("hr")?, args) == "utorak, 27. listopada 2026. u 15:45"
}
```

A bare `{$when}` holding a `bintl.DateTime` behaves like `{$when :datetime}`.

:::warning Year and month fields cannot take a time
`dateFields` of `year`, `month`, or `year-month` cannot be combined with a time of day. `{$d :datetime dateFields=year timeStyle=short}` fails with a `FormatError.Function` error and shows the fallback `{$d}`.
:::

## Calendars and user preferences

The locale's own calendar is respected (for example, `th` uses Buddhist-era years) and `-u-ca-` extensions (such as `en-u-ca-buddhist`) override the calendar per user. The [Translator](./translator.md#user-preferences) preserves `-u-` preferences across fallback locales.

## What goes wrong

| Input | Result |
|---|---|
| A number or missing operand | `BadOperand`; placeholder shows its fallback. |
| Invalid ISO 8601 local text (`2026-13-01`, `...Z`) | `BadOperand`. |
| Unknown option value (`style=huge`) | `BadOption`; option ignored and value still formats. |
| `:time` on a date without time | Formats midnight (`12:00 AM` / `00:00`). |
| `:date` on a date with time | Ignores the time portion. |

Date functions never select variants: a matcher on them only matches `*`.

Next: [Bundles and JSON](./bundles.md) for organizing translations, or [Arguments and values](./arguments.md).
