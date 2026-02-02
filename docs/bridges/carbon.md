---
title: "Carbon Clock Bridge"
description: "PSR-20 Clock implementation using Carbon for powerful date/time handling."
---

# Carbon Clock Bridge

## Installation

```bash
composer require larafony/clock-carbon
```

## Configuration

```php
use Larafony\Clock\Carbon\ServiceProviders\CarbonServiceProvider;

$app->withServiceProviders([
CarbonServiceProvider::class
]);
```

## Basic Usage

```php
use Psr\Clock\ClockInterface;
use Larafony\Clock\Carbon\CarbonClock;

final class ReportController extends Controller
{
#[Route('/reports/daily', methods: ['GET'])]
public function daily(ClockInterface $clock): ResponseInterface
{
$now = $clock->now(); // Returns CarbonImmutable

$report = Report::query()
->whereDate('created_at', $now->toDateString())
->get();

return new ResponseFactory()->createJsonResponse($report);
}
}
```

## Date Manipulation

```php
use Larafony\Clock\Carbon\CarbonClock;

$clock = CarbonClock::fromTimezone('Europe/Warsaw');
$now = $clock->now();

// Add/subtract time
$tomorrow = $now->addDay();
$lastWeek = $now->subWeek();
$nextMonth = $now->addMonth();

// Human readable
$diff = $now->diffForHumans(); // "just now"

// Formatting
$formatted = $now->format('Y-m-d H:i:s');
$iso = $now->toIso8601String();
```

## Timezone Support

```php
// Create clock for specific timezone
$warsawClock = CarbonClock::fromTimezone('Europe/Warsaw');
$nyClock = CarbonClock::fromTimezone('America/New_York');

// Compare times
$warsawNow = $warsawClock->now();
$nyNow = $nyClock->now();

echo $warsawNow->diffInHours($nyNow); // 6
```

## Features

- **PSR-20 compatible** - Implements `ClockInterface`

- **Immutable by default** - Uses `CarbonImmutable`

- **Timezone aware** - Full timezone support

- **Human readable** - `diffForHumans()` and more

- **Rich API** - All Carbon methods available

## CarbonInstant

For ORM integration with Carbon's powerful features, use `CarbonInstant` - a Carbon-powered extension of the base `Instant` value object.

### Creating CarbonInstant

```php
use Larafony\Clock\Carbon\CarbonInstant;
use Larafony\Clock\Carbon\CarbonClock;
use Larafony\Framework\Clock\Instant;

// From string
$instant = CarbonInstant::parse('2024-06-15 14:30:00');

// From base Instant
$baseInstant = Instant::parse('2024-06-15 14:30:00');
$carbonInstant = CarbonInstant::fromInstant($baseInstant);

// From CarbonClock
$clock = new CarbonClock();
$instant = $clock->carbonInstant(); // Current time as CarbonInstant
$instant = $clock->instant();       // Current time as base Instant
```

### Human-Readable Differences

```php
$yesterday = CarbonInstant::parse('2024-06-14 12:00:00');
echo $yesterday->diffForHumans(); // "1 day ago"

$futureDate = CarbonInstant::parse('2024-06-20 12:00:00');
echo $futureDate->diffForHumans(); // "in 5 days"

// Compare to specific date
$date1 = CarbonInstant::parse('2024-06-15');
$date2 = CarbonInstant::parse('2024-06-18');
echo $date1->diffForHumans($date2->toDatetime()); // "3 days before"
```

### Localization

```php
$instant = CarbonInstant::parse('2024-06-14 12:00:00');

// Set locale
$polish = $instant->locale('pl');
echo $polish->diffForHumans(); // "1 dzień temu"

$german = $instant->locale('de');
echo $german->diffForHumans(); // "vor 1 Tag"
```

### ICU Formatting

```php
$instant = CarbonInstant::parse('2024-01-15 14:30:00');

// ICU format patterns
echo $instant->isoFormat('MMMM D, YYYY');  // "January 15, 2024"
echo $instant->isoFormat('dddd, MMMM D');  // "Monday, January 15"
echo $instant->isoFormat('LLL');           // "January 15, 2024 2:30 PM"

// Day and month names
echo $instant->dayName();   // "Monday"
echo $instant->monthName(); // "January"
```

### ORM Integration with CarbonInstant

```php
use Larafony\Clock\Carbon\CarbonInstant;
use Larafony\Framework\Database\ORM\Attributes\CastUsing;
use Larafony\Framework\Database\ORM\Model;

class Event extends Model
{
    protected static string $table = 'events';

    #[CastUsing(CarbonInstant::from(...), CarbonInstant::toDatetimeString(...))]
    public ?CarbonInstant $event_date {
        get => $this->getAttribute('event_date');
        set => $this->setAttribute('event_date', $value);
    }

    public function getFormattedDate(): string
    {
        return $this->event_date
            ?->locale('pl')
            ->isoFormat('dddd, D MMMM YYYY');
        // "poniedziałek, 15 stycznia 2024"
    }

    public function getTimeUntil(): string
    {
        return $this->event_date?->diffForHumans() ?? 'No date';
    }
}
```

### Converting Between Instant Types

```php
use Larafony\Clock\Carbon\CarbonInstant;
use Larafony\Framework\Clock\Instant;

// CarbonInstant -> Instant
$carbonInstant = CarbonInstant::parse('2024-06-15');
$baseInstant = $carbonInstant->toInstant();

// Instant -> CarbonInstant
$instant = Instant::parse('2024-06-15');
$carbonInstant = CarbonInstant::fromInstant($instant);

// Access underlying Carbon
$carbon = $carbonInstant->getCarbon();
```

### Arithmetic Returns CarbonInstant

All arithmetic operations return `CarbonInstant` instances, preserving Carbon features:

```php
$instant = CarbonInstant::parse('2024-06-15 10:00:00');

$tomorrow = $instant->addDays(1);
echo $tomorrow->diffForHumans(); // Works - it's still CarbonInstant

$nextWeek = $instant->addWeeks(1);
$lastMonth = $instant->subMonths(1);
```
