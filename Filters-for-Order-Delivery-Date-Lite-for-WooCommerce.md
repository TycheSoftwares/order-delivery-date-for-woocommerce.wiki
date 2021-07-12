1. `orddd_is_holidays_excluded_from_dates_to_choose`: It will check if the below filter returns true then it will show the exact number of dates added in the `Number of dates to choose` option even if there are holidays present within the date range.

**Usage**

```
add_filter( 'orddd_is_holidays_excluded_from_dates_to_choose', '__return true' );
```