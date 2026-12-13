---
title: Understanding Python's date class
shortTitle: Python Date
language: python
tags: [date, datetime]
cover: calendar
excerpt: Learn how to create, compare and manipulate date objects using Python's datetime module.
listed: false
dateModified: 2026-12-13
---


There is an in-built date class available in Python within the `datetime` module for dealing with calendar dates. This makes it possible for developers to work with dates using Python without working with strings directly.

## Creating a date object

The `date()` constructor accepts three arguments: `year`, `month` and `day`. These arguments are used to create a date object.

```py
from datetime import date
today_date = date(2026, 12, 13)
print(today_date)
```

Output:
```text
2026-12-13
```

The resulting date is displayed in the ISO format (`YYYY-MM-DD`). Unlike a regular string, this value is a date object, which can be used for date comparisons and calculations.

## Minimum and maximum dates

The `date` class provides several useful class attributes. Among them, `min`, `max` and `resolution` describe the supported range and precision of date objects.

```py
from datetime import date

print("Minimum Date:", date.min)
print("Maximum Date:", date.max)
print("Resolution:", date.resolution)
```

These attributes represent:

- `date.min`: The earliest supported date, `0001-01-01`.
- `date.max`: The latest supported date, `9999-12-31`.
- `date.resolution`: The smallest possible difference between two date objects, which is one day.

These attributes are particularly useful when working with date boundaries or validating date ranges.

## Understanding date objects

In Python, dates can be compared to each other; hence, developers can find out whether a certain date precedes, succeeds, or matches another particular date.
Also, the developer can gain access to the year, month, and day of a particular date. Therefore, calendar information becomes easy to manipulate since there will be no need to split any string manually.

One important distinction is that a `date` object represents a calendar date, whereas a `datetime` object can represent both a date and a specific time.

The `datetime` module therefore provides different tools depending on whether an application needs to work with dates alone or with both dates and times.

## Getting today's date

The `date.today()` method returns the current local date according to the system clock. Unlike manually specifying a date with the `date()` constructor, this method retrieves the date automatically.

```py
from datetime import date

today = date.today()

print(today)
print("Year:", today.year)
print("Month:", today.month)
print("Day:", today.day)
```

The `year`, `month` and `day` attributes allow you to access individual components of a date object.

## Accessing date components

A date object provides several attributes for retrieving calendar information. The `year`, `month` and `day` attributes return their respective integer values.

```py
from datetime import date

d = date(2026, 12, 13)

print(d.year)   # 2026
print(d.month)  # 12
print(d.day)    # 13
print(d.weekday())  # 6
```

The `weekday()` method returns the day of the week as an integer, where Monday is `0` and Sunday is `6`.

## Comparing dates

Python date objects support comparison operators such as `==`, `!=`, `<` and `>`. This makes it straightforward to determine the chronological order of two dates.

```py
from datetime import date

date1 = date(2026, 12, 13)
date2 = date(2026, 12, 20)

print(date1 == date2)  # False
print(date1 < date2)   # True
print(date1 > date2)   # False
```

These comparisons are useful for validating deadlines, checking expiration dates and determining whether an event is upcoming or has already passed.

## Adding and subtracting days

The `timedelta` class from the `datetime` module represents a duration. It can be used with date objects to calculate dates in the past or future.

```py
from datetime import date, timedelta

today = date(2026, 12, 13)

next_week = today + timedelta(days=7)
last_week = today - timedelta(days=7)

print("Next week:", next_week)  # 2026-12-20
print("Last week:", last_week)  # 2026-12-06
```

You can also subtract two date objects to calculate the duration between them. The result is a `timedelta` object.

```py
from datetime import date

start = date(2026, 12, 13)
end = date(2026, 12, 20)

difference = end - start

print(difference.days)  # 7
```

This is useful for calculating durations, scheduling events and working with date ranges.
