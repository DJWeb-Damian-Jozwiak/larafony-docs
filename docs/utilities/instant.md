---
title: "Instant Value Object"
description: "Immutable date/time value object with rich API for comparisons, arithmetic, and ORM integration"
---

# Instant Value Object

> **Info:** Part of the Larafony Framework - A modern PHP 8.5 framework built from scratch. Full implementation details with tests available at [masterphp.eu](https://masterphp.eu)

## Overview

The `Instant` class provides an immutable value object for representing specific moments in time. Unlike `Clock` which represents a service for getting the current time, `Instant` represents a frozen point in time with a rich API for date/time operations.

Key features include:
- **Immutable** - all operations return new instances
- **Castable** - integrates seamlessly with ORM for database column casting
- **Rich comparisons** - isBefore, isAfter, isBetween, isPast, isFuture, isToday
- **Arithmetic** - add/subtract seconds, minutes, hours, days, weeks, months, years
- **Boundaries** - startOfDay, endOfWeek, startOfMonth, endOfYear
- **Formatting** - TimeFormat enum support and custom format strings

## Creating Instants

### Factory Methods

```php
use Larafony\Framework\Clock\Instant;
use Larafony\Framework\Clock\ClockFactory;
use Larafony\Framework\Clock\Enums\Timezone;

// Current time via ClockFactory
$now = Instant::now();
$now = ClockFactory::instant();

// Parse from string
$instant = Instant::parse('2024-06-15 14:30:00');
$instant = Instant::from('2024-06-15 14:30:00'); // Castable interface

// From DateTimeInterface
$instant = Instant::fromDateTime(new \DateTimeImmutable('2024-06-15'));
$instant = Instant::fromDateTime(new \DateTime('2024-06-15'));

// From Unix timestamp
$instant = Instant::fromTimestamp(1718453400);
$instant = Instant::fromTimestamp(1718453400, Timezone::EUROPE_WARSAW);

// From components
$instant = Instant::create(2024, 6, 15, 14, 30, 0, 0, Timezone::UTC);
$instant = Instant::create(2024); // defaults to Jan 1st 00:00:00 UTC
```

## Comparisons

### Basic Comparisons

```php
$earlier = Instant::parse('2024-01-01 10:00:00');
$later = Instant::parse('2024-01-01 14:00:00');

$earlier->isBefore($later);      // true
$later->isAfter($earlier);       // true
$earlier->isBeforeOrEqual($later); // true
$later->isAfterOrEqual($earlier);  // true
$earlier->equals($earlier);      // true

// Works with DateTimeInterface too
$earlier->isBefore(new \DateTimeImmutable('2024-01-01 12:00:00')); // true
```

### Range Checks

```php
$start = Instant::parse('2024-01-01');
$end = Instant::parse('2024-12-31');
$date = Instant::parse('2024-06-15');

// Inclusive by default
$date->isBetween($start, $end);            // true
$start->isBetween($start, $end);           // true (inclusive)

// Exclusive
$start->isBetween($start, $end, false);    // false (exclusive)
```

### Temporal Checks

```php
$instant = Instant::parse('2024-01-15 10:00:00');

$instant->isPast();     // depends on current time
$instant->isFuture();   // depends on current time
$instant->isToday();    // true if same date as now
$instant->isTomorrow(); // true if tomorrow
$instant->isYesterday(); // true if yesterday
```

## Arithmetic

All arithmetic operations return new `Instant` instances - the original is never modified.

### Adding Time

```php
$instant = Instant::parse('2024-01-15 10:00:00');

$instant->addSeconds(30);  // 2024-01-15 10:00:30
$instant->addMinutes(45);  // 2024-01-15 10:45:00
$instant->addHours(6);     // 2024-01-15 16:00:00
$instant->addDays(7);      // 2024-01-22 10:00:00
$instant->addWeeks(2);     // 2024-01-29 10:00:00
$instant->addMonths(3);    // 2024-04-15 10:00:00
$instant->addYears(1);     // 2025-01-15 10:00:00

// DateInterval
$instant->add(new \DateInterval('P1DT2H30M')); // +1 day, 2 hours, 30 minutes
```

### Subtracting Time

```php
$instant = Instant::parse('2024-01-15 10:00:00');

$instant->subSeconds(30);
$instant->subMinutes(15);
$instant->subHours(2);
$instant->subDays(7);
$instant->subWeeks(1);
$instant->subMonths(3);
$instant->subYears(1);

// DateInterval
$instant->sub(new \DateInterval('P1M'));
```

### Relative Modifications

```php
$instant = Instant::parse('2024-01-15 10:00:00');

$instant->modify('+1 day');
$instant->modify('next monday');
$instant->modify('last day of this month');
```

### Immutability

```php
$original = Instant::parse('2024-01-15 10:00:00');
$modified = $original->addDays(7);

// Original unchanged
echo $original->format('Y-m-d'); // 2024-01-15
echo $modified->format('Y-m-d'); // 2024-01-22
```

## Differences

### DateInterval

```php
$instant1 = Instant::parse('2024-01-01 10:00:00');
$instant2 = Instant::parse('2024-01-03 12:30:45');

$diff = $instant1->diff($instant2);
// $diff->d = 2, $diff->h = 2, $diff->i = 30, $diff->s = 45

// Absolute (always positive)
$diff = $instant1->diff($instant2, absolute: true);
```

### Numeric Differences

```php
$instant1 = Instant::parse('2024-01-01 10:00:00');
$instant2 = Instant::parse('2024-01-08 10:00:00');

$instant1->diffInSeconds($instant2); // -604800 (negative = instant2 is later)
$instant2->diffInSeconds($instant1); // 604800 (positive = instant1 is earlier)

$instant1->diffInMinutes($instant2); // -10080
$instant1->diffInHours($instant2);   // -168
$instant1->diffInDays($instant2);    // -7
```

## Boundaries

Get the start or end of time units.

### Day

```php
$instant = Instant::parse('2024-01-15 14:30:45');

$instant->startOfDay(); // 2024-01-15 00:00:00
$instant->endOfDay();   // 2024-01-15 23:59:59.999999
```

### Week

```php
$instant = Instant::parse('2024-01-17 14:30:45'); // Wednesday

$instant->startOfWeek(); // 2024-01-15 00:00:00 (Monday)
$instant->endOfWeek();   // 2024-01-21 23:59:59.999999 (Sunday)
```

### Month

```php
$instant = Instant::parse('2024-02-15 14:30:45');

$instant->startOfMonth(); // 2024-02-01 00:00:00
$instant->endOfMonth();   // 2024-02-29 23:59:59.999999 (leap year)
```

### Year

```php
$instant = Instant::parse('2024-06-15 14:30:45');

$instant->startOfYear(); // 2024-01-01 00:00:00
$instant->endOfYear();   // 2024-12-31 23:59:59.999999
```

## Formatting

### TimeFormat Enum

```php
use Larafony\Framework\Clock\Enums\TimeFormat;

$instant = Instant::parse('2024-01-15 14:30:45');

$instant->format(TimeFormat::DATE);     // 2024-01-15
$instant->format(TimeFormat::TIME);     // 14:30:45
$instant->format(TimeFormat::DATETIME); // 2024-01-15 14:30:45
$instant->format(TimeFormat::ISO8601);  // 2024-01-15T14:30:45+0000
$instant->format(TimeFormat::TIME_12H); // 2:30 PM
$instant->format(TimeFormat::DATE_LONG); // Monday, January 15, 2024
```

### Custom Formats

```php
$instant->format('d/m/Y');           // 15/01/2024
$instant->format('F j, Y g:i A');    // January 15, 2024 2:30 PM
$instant->format('l');               // Monday
```

### Conversions

```php
$instant = Instant::parse('2024-01-15 14:30:45');

// To DateTimeImmutable
$datetime = $instant->toDatetime();

// To timestamp
$timestamp = $instant->toTimestamp();

// To string (ISO 8601 ATOM format)
$string = (string) $instant; // 2024-01-15T14:30:45+00:00
```

## ORM Integration

The `Instant` class implements `Castable` for seamless ORM integration.

### Using CastUsing Attribute

```php
use Larafony\Framework\Clock\Instant;
use Larafony\Framework\Database\ORM\Attributes\CastUsing;
use Larafony\Framework\Database\ORM\Model;

class Subscription extends Model
{
    #[CastUsing(Instant::from(...), Instant::toDatetimeString(...))]
    public ?Instant $valid_from {
        get => $this->valid_from;
        set {
            $this->valid_from = $value;
             $this->markPropertyAsChanged('valid_from');
        };
    }

    #[CastUsing(Instant::from(...), Instant::toDatetimeString(...))]
    public ?Instant $valid_to {
        get => $this->valid_to;
        set {
            $this->valid_to = $value;
            $this->markPropertyAsChanged('valid_to');
        }
    }

    public function isValidForDate(Instant $date): bool
    {
        if ($this->valid_from === null || $this->valid_to === null) {
            return false;
        }

        return $date->isBetween($this->valid_from, $this->valid_to);
    }

    public function isActive(): bool
    {
        return $this->isValidForDate(Instant::now());
    }

    public function daysRemaining(): int
    {
        return max(0, Instant::now()->diffInDays($this->valid_to));
    }
}
```

### Usage

```php
$subscription = Subscription::find(1);

// Properties are automatically cast to Instant
echo $subscription->valid_from->format(TimeFormat::DATE);

// Rich comparisons
if ($subscription->isActive()) {
    echo "Subscription is active";
}

// Arithmetic
$renewalDate = $subscription->valid_to->addYears(1);
```

## DateTime Interoperability

While `Instant` doesn't implement `DateTimeInterface` (PHP doesn't allow user classes to implement it), you can easily convert to `DateTimeImmutable`:

```php
$instant = Instant::parse('2024-01-15 10:00:00');

// Convert for functions requiring DateTimeInterface
$datetime = $instant->toDatetime();
someFunction($datetime);

// Or inline
someFunction(Instant::now()->toDatetime());
```

## Testing with Frozen Time

Use `ClockFactory::freeze()` to control time in tests:

```php
use Larafony\Framework\Clock\ClockFactory;
use Larafony\Framework\Clock\Instant;

public function testSubscriptionExpiry(): void
{
    // Freeze time
    ClockFactory::freeze('2024-06-15 12:00:00');

    $subscription = new Subscription();
    $subscription->valid_to = Instant::parse('2024-06-14'); // yesterday

    $this->assertFalse($subscription->isActive());

    // Clean up
    ClockFactory::reset();
}
```

## Instant vs Clock

| Feature | Clock | Instant |
|---------|-------|---------|
| Purpose | Service for getting current time | Value object for a point in time |
| Mutable | Some implementations | Never (readonly) |
| ORM Casting | Possible but awkward | Native support via Castable |
| Comparisons | Limited | Rich API |
| Arithmetic | Limited | Full API |
| Use case | Getting "now" | Storing/manipulating dates |

**Rule of thumb:**
- Use `Clock`/`ClockFactory` to get the current time
- Use `Instant` to store, compare, and manipulate dates
