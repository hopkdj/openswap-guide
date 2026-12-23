---
title: "Swift Date Handling in 2026: Foundation vs SwiftDate vs DateTools vs Time"
date: "2026-12-23"
tags: ["swift", "datetime", "ios", "libraries", "swift-packages"]
draft: false
cover: "/img/screenshots/swiftdate-logo.jpg"
---

Every iOS team eventually ships a timezone bug. The classic version: a reminder scheduled for 9:00 AM quietly moves to 10:00 AM for users in a DST-observing region, because someone added `86_400` seconds instead of adding one calendar day. The second classic: a server sends UTC, the client formats it with `Calendar.current` in a user's region, and the app shows yesterday's date for anyone east of GMT+3.

Swift's `Date` is an instant, not a calendar value. That single mismatch is why the ecosystem has four credible answers in 2026 — Apple's own modern Foundation APIs, the veteran **SwiftDate**, the still-shipping **DateTools**, and the type-safe **Time** — and why picking the wrong one costs you months of bug reports rather than minutes of refactoring.

All GitHub numbers below were pulled live on December 23, 2026.

## TL;DR: Quick Verdict

- **New project, iOS 16+ / Swift 5.9+: use Foundation.** `Date.FormatStyle`, `Date.ParseStrategy` and `ISO8601FormatStyle` cover formatting, parsing and locale-aware display without a dependency. It is also the only option that is `Sendable`, which matters under Swift 6 concurrency.
- **Legacy codebase with heavy date math and timezone regions: SwiftDate works — but treat it as frozen.** 7,684 stars and 3M+ CocoaPods downloads, yet its latest release is **7.0.0 from September 2022** and its last commit was September 2023.
- **If you need "2 days ago" strings, DateTools still ships.** Version **5.1.2 was published October 27, 2026**, and 7,163 stars keep it relevant — but the i18n bundle requirement bites.
- **If calendar correctness is the whole point of your app (scheduling, billing, health), use Time.** 2,341 stars, 1.0.3 (August 2026), and a compiler-enforced `Absolute<Day>` type that makes "which day exactly?" impossible to fudge.

## The Comparison Table (Live GitHub Data)

| | **Foundation** | **SwiftDate** | **DateTools** | **Time** |
|---|---|---|---|---|
| Repo | Apple SDK | `malcommac/SwiftDate` | `MatthewYork/DateTools` | `davedelong/Time` |
| Stars | n/a (SDK) | **7,684** | 7,163 | 2,341 |
| Latest release | ships with Xcode | 7.0.0 (2022-09-12) | **5.1.2 (2026-10-27)** | 1.0.3 (2026-08-26) |
| Last commit | follows OS releases | 2023-09-19 | 2026-10-27 | 2026-09-05 |
| Language | Swift (SDK) | Swift | Swift + Objective-C | Swift |
| License | Apple SDK | MIT | MIT | MIT |
| Parsing | `ParseStrategy` | `"str".toDate()` auto-detect | `davedelong`-style no; formatters | explicit, typed |
| Formatting | `FormatStyle` | 140+ languages | "Time Ago" helpers | `.format(date: .full)` |
| Calendar math | `Calendar.date(byAdding:)` | `date + 3.hours - 2.days` | `dateByAddingYears:` | `difference(to:)` |
| Type safety | medium | low (implicit warnings) | low | **high** |
| Concurrency-ready | **yes (Sendable)** | not guaranteed | not guaranteed | yes (value types) |
| Verdict | **Default** | Frozen, still used | Active, legacy-shaped | Best for calendar logic |

## Decision Matrix: Pick in 10 Seconds

| Your situation | Use | Why |
|---|---|---|
| New app, format a date for a label | Foundation `.formatted()` | Zero dependencies, locale-aware |
| Parsing ISO 8601 from an API | Foundation `ISO8601FormatStyle` | Handles offsets and fractional seconds |
| App has 200 call sites of `.toDate()` and `+ 3.days` | SwiftDate | Rewriting is a quarter of work; keep it, pin the version |
| Need "3 hours ago" strings in many languages | DateTools | Ships the localized bundle, still releasing |
| Scheduling, billing cycles, recurring events | Time | Types prevent off-by-one-day errors |
| Swift 6 strict concurrency target | Foundation, then Time | `DateFormatter` and class-based wrappers are not `Sendable` |

## What Foundation Actually Gives You in 2026 (More Than You Think)

The biggest reason third-party date libraries existed was `DateFormatter`: expensive to allocate, stringly-typed format strings, mutable, not thread-safe, and not `Sendable`. Modern Foundation replaced the important parts.

**Formatting two ways.** The terse form is enough for most UI:

```swift
let now = Date.now

print(now.formatted(date: .abbreviated, time: .shortened))
// Dec 23, 2026 at 8:03 PM

print(now.formatted(.dateTime.year().month().day().hour().minute()))
// Dec 23, 2026 at 8:03 PM
```

The second form is a `Date.FormatStyle` — a value type, so it is `Sendable`, cheap, and safe to store in a static property:

```swift
enum Formats {
    static let invoice: Date.FormatStyle = Date.FormatStyle(
        date: .numeric,
        time: .omitted,
        timeZone: TimeZone(identifier: "UTC")!
    )
}
```

**Relative strings, previously the sole domain of third-party libraries:**

```swift
let yesterday = Calendar.current.date(byAdding: .day, value: -1, to: .now)!
print(yesterday.formatted(.relative(presentation: .named)))
// yesterday
```

**Parsing without a formatter instance:**

```swift
let iso = try Date("2026-12-23T14:30:00Z", strategy: .iso8601)
let withFraction = try Date("2026-12-23T14:30:00.250Z",
                            strategy: .iso8601(includingFractionalSeconds: true))
```

**Calendar arithmetic that gets DST right:**

```swift
// WRONG: 86_400 seconds is not always "tomorrow"
let bad = Date.now.addingTimeInterval(86_400)

// RIGHT: add one calendar day in the user's calendar
let good = Calendar.current.date(byAdding: .day, value: 1, to: .now)!
```

That last example is the whole argument for calendar-aware APIs. On a DST transition day, `addingTimeInterval(86_400)` lands an hour off; `Calendar.date(byAdding:.day,)` lands on the same wall-clock time, which is what users expect.

Foundation's remaining rough edge: parsing arbitrary custom formats still looks like a format mini-language rather than a plain string, and there is no auto-detection of the "15+ common formats" that SwiftDate advertises. If your input is a messy feed (RSS, `.NET`, SQL, HTTP dates), you will still write several strategies or reach for a library.

## SwiftDate: Comprehensive, Documented, and Effectively Frozen

SwiftDate was the answer to a decade of Foundation pain. Its pitch is breadth: auto-detection of 15+ date formats, ISO 8601 and RSS parsing, natural arithmetic (`date + 3.months - 2.days`), 30+ comparison predicates (`.isToday`, `.isNextWeek`), derived dates (`.dateAt(.endOfDay)`), and a `Region` concept that bundles timezone, calendar and locale so date arithmetic stops depending on process globals.

The parsing API is genuinely pleasant:

```swift
let _ = "2010-05-20 15:30:00".toDate()                 // auto-detected
let _ = "2010-05-20 15:30".toDate("yyyy-MM-dd HH:mm")  // explicit
let _ = "2017-09-17T11:59:29+02:00".toISODate()        // all ISO 8601 variants
let _ = "19 Nov 2015 22:20:40 +0100".toRSS(alt: true)  // RSS / HTTP / SQL / .NET
```

Regions remove the global-state problem:

```swift
let rome = Region(calendar: Calendars.gregorian, zone: Zones.europeRome, locale: Locales.italian)
let d = DateInRegion("2010-01-01 00:00:00", region: rome)!
let endOfDay = DateInRegion().dateAt(.endOfDay)
```

And the time-period machinery — chains, collections, relations — is the part no other library reproduces:

![SwiftDate time period relation diagram from the official documentation](/img/screenshots/swiftdate-timeperiod-diagram.jpg "SwiftDate's time period relations, from the official repository documentation")

So why the warning? **The release history is the problem.** The latest release is **7.0.0, published September 12, 2022**, and the repository's last commit is **September 19, 2023**. That means no fixes for whatever Xcode and Swift toolchains have shipped since — including the concurrency-checking changes that make class-based wrappers noisy under Swift 6.

My recommendation is not "rip it out". A codebase with hundreds of SwiftDate call sites is a bad candidate for a rewrite; the library is stable, well-tested (its README cites ~90% test coverage in the 5.x line), and still downloaded heavily (3M+ CocoaPods downloads per its README). Pin the exact version, isolate new date code in Foundation, and migrate file by file. Do not start a new module on it.

## DateTools: The Maintained One With the Legacy Shape

DateTools started in Objective-C, and that heritage is visible: `Date().year`, `dateByAddingYears:`, `isEarlierThanOrEqualTo` — convenience accessors over the verbose `NSCalendar` dance, plus two features teams still reach for.

**"Time Ago" strings, with localization:**

```swift
print(someDate.timeAgoSinceNow)        // "2 days ago"
print(someDate.shortTimeAgoSinceNow)   // "2d"
```

**Time periods** (`DTTimePeriod`, `DTTimePeriodCollection`, `DTTimePeriodChain`) for scheduling-like problems: relations between intervals, chains of contiguous periods, collections that sort and group.

It is genuinely maintained — **5.1.2 shipped October 27, 2026**, weeks before this article — and 7,163 stars is real usage.

Three caveats before adopting it for new code:

1. **The i18n bundle is mandatory for "Time Ago".** The README is explicit: add `DateTools.bundle` to your target's resources, otherwise the localized "ago" strings are missing. Teams hit this in TestFlight, not in local builds.
2. **Two pods, two languages.** `DateTools` is the Objective-C legacy pod; `DateToolsSwift` is the Swift version. Mixing examples from the docs is the most common integration mistake.
3. **The API surface is pre-`FormatStyle`.** You are opting back into a class-based, non-`Sendable` world at exactly the moment Foundation got rid of it.

Use it where it wins: relative-time strings and interval algebra in an app that already depends on it.

## Time: Type-Safe Calendar Math That Compiler-Checks Your Intent

Time (`davedelong/Time`) starts from a sharper premise than the others: an instant, a calendar day, and a time-of-day are *different types*. You cannot accidentally pass a "day" where a "minute" is expected, because the type system will not let you.

```swift
let clock = Clocks.system

let now = clock.thisInstant()   // an instantaneous point
let today = clock.today()       // an Absolute<Day>, defined by the user's region

let year = today.year           // 2026
let month = today.month         // 12
let day = today.day             // 23
```

Region conversion becomes an explicit object rather than an implicit global:

```swift
let nyc = TimeZone(identifier: "America/New_York")!
let nycClock = Clocks.system.converting(to: nyc)
let nycNow = nycClock.thisMinute()
```

Differences are typed by the unit they measure:

```swift
let diff: TimeDifference<Day, Era> = day1.difference(to: day2)
let days = day1.differenceInDays(to: day2)
```

Iteration is a first-class operation — the thing you actually need for billing cycles and recurring schedules:

```swift
let thisMonth = Clocks.system.thisMonth()
for day in thisMonth.days() {
    // each element is a day value, not a Date
}
```

Formatting and observation are included:

```swift
let full = today.format(date: .full)                       // "December 23, 2026"
let short = today.format(year: .twoDigits, month: .full)    // "December '26"

clock.chime(every: .seconds(5))
    .sink { (value: Absolute<Second>) in print("tick") }
    .store(in: &cancellables)
```

Version **1.0.3 shipped August 26, 2026**, and the project is at 2,341 stars — smaller than the incumbents because it asks you to learn a real mental model instead of sugar syntax. That is the point. If your bugs are "which day did we mean?", the type system is the fix. If your bugs are "the label says 2 hours ago and it should say 2小时前", Time is not the tool.

## Migration Notes: SwiftDate to Foundation, Done Incrementally

You do not need a big-bang rewrite. These four mappings cover most call sites:

| SwiftDate | Foundation equivalent |
|---|---|
| `"2026-12-23T14:30:00Z".toISODate()` | `try Date("2026-12-23T14:30:00Z", strategy: .iso8601)` |
| `date.formatted(.custom("yyyy-MM-dd"))` | `date.formatted(Date.FormatStyle(...))` or ICU pattern via `.formatted(.dateTime...)` |
| `date + 3.hours` | `Calendar.current.date(byAdding: .hour, value: 3, to: date)` |
| `date.compare(.isToday)` | `Calendar.current.isDateInToday(date)` |
| `date.timeInterval` | `date.timeIntervalSinceNow` (negative of it) |

Two practical rules: migrate **formatting first** (zero semantic change, easy to verify visually), then arithmetic (needs tests), and keep a thin wrapper layer so call sites do not depend on which library is behind them.

## Pitfalls That Cost Real Production Hours

- **`TimeZone(abbreviation:)` is not a timezone.** `"EST"` and `"CST"` are ambiguous and DST-blind. Always use identifiers such as `TimeZone(identifier: "America/New_York")`.
- **Store instants, render calendar values.** Persist UTC timestamps; convert with the user's calendar only at the UI boundary. Mixing the two is how "yesterday" appears on a receipt.
- **Never create a `DateFormatter` in a loop.** Allocation is expensive and the class is not `Sendable`. Use `FormatStyle`, or hoist one formatter to a static and guard access.
- **`86_400` is not a day.** DST days are 23 or 25 hours. Use `Calendar.date(byAdding:)` or a `TimePeriod`.
- **Auto-detected parsing is a lottery.** SwiftDate's `.toDate()` guesses among 15+ formats; ambiguous inputs like `01/02/2026` can flip month and day depending on locale. Pass an explicit format when it matters — and remember US/EU ambiguity exists in every library, including Foundation if you use a locale-sensitive strategy without an explicit `Locale`.
- **Pin SwiftDate exactly.** With no release since 7.0.0 (2022), a floating version constraint gives you no upgrades and no fixes — you want reproducibility, not hope.
- **Add `DateTools.bundle` or lose the "ago" strings.** The failure shows up as plain English strings in a localized app.
- **Test at a DST boundary.** Any calendar logic deserves a test pinned to a specific `TimeZone` around a transition date. If your test suite always runs in UTC, you are not testing timezones at all.

For the rest of the Swift stack we have already compared: [Swift testing frameworks: XCTest vs Quick vs Nimble vs SnapshotTesting](../2026-07-23-swift-testing-frameworks-xctest-quick-nimble-snapshottesting/), [Swift JSON libraries: Codable vs SwiftyJSON vs HandyJSON vs ObjectMapper](../2026-07-26-swift-json-libraries-codable-swiftyjson-handyjson-objectmapper/), and [Swift CLI frameworks: ArgumentParser vs SwiftCLI vs ConsoleKit](../2026-08-21-swift-cli-frameworks-argument-parser-swiftcli-consolekit-comparison/).

## FAQ

**Is SwiftDate still maintained in 2026?**
Not actively. Its latest release is 7.0.0 from September 12, 2022, and the repository's last commit is September 19, 2023. It remains stable and widely used (7,684 stars, 3M+ CocoaPods downloads), but it receives no fixes for newer Swift toolchains.

**Can Foundation replace SwiftDate completely?**
For formatting, parsing ISO 8601 and RSS-style dates, relative strings and calendar arithmetic, yes — `FormatStyle`, `ParseStrategy` and `Calendar` cover it. Foundation does not auto-detect "15+ formats" the way SwiftDate does, so messy inputs may still need explicit strategies.

**Why is `Calendar` arithmetic better than adding seconds?**
Because a day is not always 86,400 seconds. On daylight-saving transitions it is 23 or 25 hours, so `addingTimeInterval(86_400)` lands an hour off while `Calendar.date(byAdding: .day, value: 1, to:)` keeps the same wall-clock time.

**Is DateTools dead?**
No — version 5.1.2 was published October 27, 2026. It has 7,163 stars and still ships localized "Time Ago" helpers plus time-period collections. Its API is pre-`FormatStyle` though, and the `DateTools.bundle` resource is required for localization.

**When is Time the right choice over Foundation?**
When calendar semantics are the product: scheduling, recurring billing, availability, health tracking. `Absolute<Day>` and `TimeDifference<Day, Era>` make unit confusion a compile error instead of a runtime bug.

**Which library works under Swift 6 strict concurrency?**
Prefer Foundation's value types (`Date.FormatStyle`, `ISO8601FormatStyle`) and Time's value types. Class-based wrappers and `DateFormatter` are not `Sendable`, so they need isolation or a wrapper you manage yourself.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Swift Date Handling in 2026: Foundation vs SwiftDate vs DateTools vs Time",
  "description": "A 2026 comparison of Swift date and time libraries: Foundation FormatStyle, SwiftDate 7.0.0, DateTools 5.1.2 and Time 1.0.3, with live GitHub statistics, code examples and migration pitfalls.",
  "datePublished": "2026-12-23",
  "dateModified": "2026-12-23",
  "author": {
    "@type": "Organization",
    "name": "OpenSwap Guide"
  },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": {
      "@type": "ImageObject",
      "url": "https://hopkdj.github.io/openswap-guide/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
