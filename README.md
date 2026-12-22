# jesex

Clock page CLK2612221530A, published 2026-12-22 15:30 UTC.

jesex tracks the conservation condition of objects in a museum collection and the environment around them. It keeps condition reports, humidity and light exposure, and loan history together, so a conservator can see at a glance which pieces need attention before a loan leaves the building.

## What it does

Each accession gets a record with its materials, dimensions, and a dated sequence of condition reports. Every report captures the surface state, any active deterioration such as flaking lacquer or efflorescence on ceramics, and the handling notes the conservator wants the registrar to see. jesex links those reports to the gallery where the object sits.

Environmental logs from the galleries and storage rooms are imported on a schedule. jesex compares the readings against the tolerance band set for each material class, and it marks objects whose recent exposure has drifted outside that band for longer than the allowed window.

## Installation

jesex is delivered as a package for the collections server. Install it with the system package manager, then initialise the database that holds the accession records. The database is kept separate from the public catalogue so that conservation notes never leak into an online listing.

    jesex init --database ./collections.db
    jesex sensors import --folder ./logger-exports

## Quick start

Open a record, add a condition report, and check the exposure summary for one gallery:

    jesex object show --accession 2019.44.7
    jesex report add --accession 2019.44.7 --state "lacquer lifting at left edge"
    jesex exposure --gallery east-wing --days 30

The exposure command lists each object in the gallery with the number of hours it spent outside its band. Objects with a long excursion are shown first, which is usually where the conservator wants to start the week.

## Tolerance bands

Each material class has a humidity band, a temperature band, and a maximum annual light dose measured in lux hours. Paper and textiles carry the tightest limits, while stone and bronze tolerate much wider swings. jesex keeps these bands in a single table that the conservation department controls, and changes to the table are recorded with the name of the person who approved them.

An excursion is only counted once the reading has stayed out of band for the full window. Brief spikes from a door opening are logged but do not raise a flag.

## Loans

Before an object can be placed on loan, jesex checks its most recent condition report and the exposure history for the period it will spend in transit. A loan request that would send a fragile object into a climate it has not been acclimatised to is held back with a note explaining the reason. The registrar can override the hold, but the override is recorded against their name.

## Commands

`jesex object show` prints an accession record. `jesex report add` appends a condition report. `jesex exposure` summarises excursions for a gallery or a single object. `jesex loan check` runs the pre-loan review. `jesex sensors import` loads new logger files from a folder.

## Troubleshooting

If the exposure summary shows every object as out of band, the logger clocks are probably set to the wrong time zone. Check the timestamp of the first row in one export against a known event, such as the opening hour of the galleries.

If a report fails to save, confirm that the accession number matches the registrar format exactly. Numbers are case sensitive and the year segment must be four digits.

## Design notes

jesex deliberately makes the conservator's judgement visible. It never decides that an object is damaged. It only shows the history, the readings, and the thresholds, and leaves the verdict to the person who has examined the surface. The record is meant to outlast any single staff member.

## Licence

Internal to the museum and its conservation partners. Condition data is confidential and is not released to lenders without the chief conservator's written consent.
