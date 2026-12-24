[![Linux CI](https://github.com/crystallabs/virtualdate/workflows/Linux%20CI/badge.svg)](https://github.com/crystallabs/virtualdate/actions?query=workflow%3A%22Linux+CI%22+event%3Apush+branch%3Amaster)
[![Version](https://img.shields.io/github/tag/crystallabs/virtualdate.svg?maxAge=360)](https://github.com/crystallabs/virtualdate/releases/latest)
[![License](https://img.shields.io/github/license/crystallabs/virtualdate.svg)](https://github.com/crystallabs/virtualdate/blob/master/LICENSE)

## Installation

Add the following to your application's "shard.yml":

```
 dependencies:
   virtualdate:
     github: crystallabs/virtualdate
     version: ~> 1.0
```

And run `shards install` or just `shards`.

## Introduction

VirtualDate is a companion project to [virtualtime](https://github.com/crystallabs/virtualtime).

VirtualDate implements the high-level part, the actual items one might want to schedule, with
additional options and fields, and with the support for complex and flexible, and often recurring,
time/event scheduling.

The class is intentionally called `VirtualDate` not to imply a particular type or purpose
(i.e. it can be a task, event, recurring appointment, reminder, etc.)

Likewise, it does not contain any task/event-specific properties -- it only concerns itself with
the scheduling aspect.

## Usage

Comments in the code hopefully show how to use it:

```crystal
vd = VirtualDate.new

# Create a VirtualTime that matches every other day from Mar 10 to Mar 20:
march = VirtualTime.new
march.month = 3
march.day = (10..20).step 2

# Add this VirtualTime as a due date to our VirtualDate:
vd.due << march

# Create a VirtualTime that matches Mar 20 specifically, and omit the event
# on that particular day:
march_20 = VirtualTime.new
march_20.month = 3
march_20.day = 20
vd.omit << march_20

# If event falls on an omitted date, try rescheduling it for 2 days later:
vd.shift = 2.days
```

Now we can check when the VD is due and when it is not (ignore the `Time[]` syntax):

```crystal
# VirtualDate is not due on Feb 15, 2017 because that's not in March:
p vd.on?( Time["2017-02-15"]) # ==> false

# VirtualDate is not due on Mar 15, 2017 because that's not a day of
# March 10, 12, 14, 16, 18, or 20:
p vd.on?( Time["2017-03-15"]) # ==> false

# VirtualDate is due on Mar 16, 2017:
p vd.on?( Time["2017-03-16"]) # ==> true

# VirtualDate is due on Mar 18, 2017:
p vd.on?( Time["2017-03-18"]) # ==> true

# And it is due on any Mar 18, doesn't need to be in 2017:
p vd.on?( Time["2023-03-18"]) # ==> true

# But it is not on on Mar 20, 2017, because that date is omitted. Based on our reschedule
# settings above, it gets shifted to 2 days later:
p vd.on?( Time["2017-03-20"]) # ==> false

# And asking about the rescheduled date (Mar 22) tells us yes -- `on?` detects that the
# omitted Mar 20 occurrence resolves (shifts) to exactly this date:
p vd.on?( Time["2017-03-22"]) # ==> true
```

`on?` always returns a `Bool`. When you need the details behind that answer, use:

```crystal
# `strict_on?` reports the raw status at the asked time:
# nil (not due), true (due), false (due but omitted/unschedulable),
# or a Time::Span (due but omitted; add the span to reach the rescheduled time):
p vd.strict_on?( Time["2017-03-16"]) # ==> true
p vd.strict_on?( Time["2017-03-20"]) # ==> #<Time::Span @span=2.00:00:00>
p vd.strict_on?( Time["2017-03-22"]) # ==> nil

# `resolve` returns the effective scheduled time directly:
# a Time (rescheduled), true (scheduled as asked), false (unschedulable), or nil (not due):
p vd.resolve( Time["2017-03-20"]) # ==> 2017-03-22 00:00:00
```

To walk a VirtualDate's occurrences forward, `next_on` returns the start of the earliest
occurrence strictly after the asked time (shifts applied, omitted times passed over, `begin`/`end`
respected), or `nil` once the series is exhausted. An occurrence is a contiguous stretch of due
time, so a due time naming only a day is due for the whole of it and consecutive due days run
together; a rule meant to recur daily names a time of day as well (`hour: 0`):

```crystal
p vd.next_on( Time["2017-03-16"]) # ==> 2017-03-18 00:00:00
```

Here's another example of a VirtualDate that is due on every other day in March, but if it falls
on a weekend it is ignored:

```crystal
vd = VirtualDate.new

# Create a VirtualTime that matches every other (every even) day in March:
march = VirtualTime.new
march.month = 3
march.day = (2..31).step 2
vd.due << march

# But on weekends it should not be scheduled:
weekend = VirtualTime.new
weekend.day_of_week = [6,7]
vd.omit << weekend

# If item falls on an omitted day, consider it as not scheduled (don't
# try rescheduling):
vd.shift = nil # or 'false' to explicitly say it's omitted; false is the default value

# Now let's check when it is due and when not in March:
# (Do this by printing a list for days 1 - 31):
(1..31).each do |d|
  p "Mar-#{d} = #{vd.on?(Time.local(2023, 3, d))}"
end
```

## More Information

For a realistic, schedulable item it is not enough to have just one `VirtualTime` that controls
when that item is active/scheduled (or simply "on" in VT's terminology).

At a minimum, you might want to specify multiple `VirtualTimes` at which the item is on, and
specify an omit list when an item should not be on (e.g. on weekends or public holidays).

Also, if an item would fall on an omitted date or time, then it might be desired to automatically
reschedule it by shifting it by certain amount of time before or after the original time.

Thus, altogether class `VirtualDate` has the following properties:

- `begin`, an absolute start time, before which the VirtualDate is never on
- `end`, an absolute end time, after which the VirtualDate is never on
- `due`, a list of VirtualTimes on which the VirtualDate is on
- `omit`, a list of VirtualTimes on which the VirtualDate is omitted (not on)
- `shift`, governing whether, and by how much time, the VirtualDate should be shifted if it falls on an omitted date/time
- `max_shifts`, a maximum number of shift attempts to make in an attempt to find a suitable rescheduled date and time
- `max_shift`, a maximum Time::Span by which the VirtualDate can be shifted before being considered unschedulable
- `on`, a property which overrides all other VirtualDate's fields and calculations and directly sets VirtualDate's `on` status
- `duration`
- `flags`, i.e. categories/groups/tags
- `parallel`, how many vdates from the same `flag` group can be scheduled in parallel
- `stagger`, if scheduling in parallel, by how much time to stagger/sequence/order each parallel vdate
- `priority`, higher = schedule first
- `fixed`, whether this vdate is fixed/immovable
- `clamp_to_begin`, whether the Scheduler starts an occurrence already running at an absolute `begin` at that `begin` (default: such an occurrence is dropped)
- `id`, unique ID (string)
- `depends_on`, list of vdates it depends on. Each occurrence waits for the occurrences of those that are due no later than itself, or for their first one if there are none
- `deadline`, will fail to schedule if it can't complete before this. A VirtualTime naming a time of day (`hour: 17`) means the first such time once the vdate is due, 17:00 sharp; one naming only dates (`day: 15`) means the end of them

If the 's list of due dates is empty, it is considered as always "on".
If the item's list of omit dates is empty, it is considered as never omitted.

A value of `shift` can be nil, `Boolean`, or`Time::Span`.

- Nil instructs that event should not be rescheduled, and to simply treat it as not scheduled on a particular date
- A `Boolean` explicitly marks the item as scheduled or rejected when it falls on an omitted time
- A `Time::Span` implies that rescheduling should be attempted and controls by how much time the item should be shifted (into the past or future) on every attempt

If there are multiple `VirtualTime`s set for a field, e.g. for `due` date, the matches are logically OR-ed;
one match is enough for the field to match.

### Start and End Dates

In addition to absolute `Time` values, `begin` and `end` can be `VirtualTime`s. When they are set to those types,
they don't act like usual to confine VD's scheduling to the from-to period, but the actual times asked must
`match?` both of them (if they are specified) in the usual, VT's sense.

In other words, to have a VD active during say, summer months, you could define `begin = VirtualTime.new month: 4..10`,
and would not need any `end` value.

This functionality is quite redundant with the usual `due` and `omit` dates, is highly experimental,
and probably not something to be used.

## Scheduling

`VirtualDate::Scheduler` places the occurrences of a set of vdates in a window, resolving
conflicts by `duration`, `flags`, `parallel`, `priority`, `fixed` and `depends_on`. Vdates
load from and save to YAML through `VirtualDateFile`, and a built schedule exports to iCal:

```crystal
vdates = VirtualDate::VirtualDateFile.load(File.read("vdates.yml"))

scheduled = VirtualDate::Scheduler.new(vdates).build(Time.local(2023, 5, 8), Time.local(2023, 5, 15))
scheduled.each { |s| puts "#{s.start} - #{s.finish}  #{s.vdate.id}" }

File.write("vdates.ics", VirtualDate::ICS.export(scheduled))
File.write("vdates.yml", VirtualDate::VirtualDateFile.new(vdates).to_yaml)
```

See `example/` for a complete program.

## Tests

Run `crystal spec`. Longer-running scheduler oracles and fuzzers live in
`fuzz/`; run them all with `fuzz/run.sh` (see `fuzz/README.md`). They are
suited for release checks or a nightly CI job rather than every test run.


# Other Projects

List of interesting or similar projects in no particular order:

- https://dianne.skoll.ca/projects/remind/ - a sophisticated calendar and alarm program
