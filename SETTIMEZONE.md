#### SETTIMEZONE

```basic
SETTIMEZONE string-expression
```

Sets the system time zone to the value provided by `string-expression`.

The string must specify a valid [IANA time zone database](https://www.iana.org/time-zones) (tzdb) name, such as:

- `"Europe/London"`
- `"America/New_York"`
- `"Asia/Tokyo"`

Once set, this time zone will be used when evaluating time and date functions that require daylight saving time (DST) awareness. These include:

- `TIME$`
- `DATE$`
- `HOUR`, `MINUTE`, `SECOND`
- `DAY`, `MONTH`, `YEAR`

When these functions are called with the `TRUE` argument (e.g. `TIME$(TRUE)`), the returned values will be adjusted according to the selected time zone and any applicable DST rules.
