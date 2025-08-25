# obsidian
My Obsidian Examples

# Todays Birthdays

Add a DOB property in a node with the users date of birth in it.

```base
filters:
  and:
    - file.hasProperty("DOB")
    - "!DOB.isEmpty()"
formulas:
  Days Since: date(this.file.name) - date(DOB)
  Is Today: date(this.file.name).month == date(DOB).month && date(this.file.name).day == date(DOB).day
views:
  - type: table
    name: Birthdays
    filters:
      and:
        - formula["Is Today"] == true
    order:
      - file.name
      - formula.Days Since
    sort:
      - property: formula.Is Today
        direction: ASC

```

# On this day

Pull up items tagged in daily notes under a timeline entry to view things that happeend on this day of the year in previous years

```base
filters:
  and:
    - file.hasProperty("timeline")
formulas:
  Days Since: date(this.file.name) - date(file.name)
  Is Today: date(file.name).month == date(this.file.name).month && date(file.name).day == date(this.file.name).day
views:
  - type: table
    name: On this day
    filters:
      and:
        - formula["Is Today"] == true
    order:
      - file.name
      - formula.Days Since
      - timeline

    sort:
      - property: formula.Is Today
        direction: ASC
    columnSize:


# Last haircut (or anything else)

Shows the last time (and how long ago) the last time a daily note was tagged with a specific property (in this example a haircut)

```base
filters:
  and:
    - file.hasProperty("haircut")
formulas:
  Days Since: today() - date(file.name)
views:
  - type: cards
    name: Haircut
    order:
      - file.name
      - formula.Days Since
    sort:
      - property: file.name
        direction: DESC
    limit: 1

```
      note.timeline: 495

```
