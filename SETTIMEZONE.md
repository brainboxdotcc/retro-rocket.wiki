#### SETTIMEZONE
```basic
SETTIMEZONE string-expression
```
Sets the system timezone to the one provided in the string expression. The string should contain a timezone name as per the *IANA tzdb*. For example `Europe/London` or `America/New_York`.

These time zone expressions will be used to calculate the correct DST offset when you pass `TRUE` as the parameter to date/time functions such as `TIME$`, `DATE$`, `HOUR`, `MINUTE`, `DAY` etc.