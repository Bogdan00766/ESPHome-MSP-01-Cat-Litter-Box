# Telling cats apart by weight (in Home Assistant)

The litter box reports the cat's weight once per visit, at the moment the visit ends. This setup
matches that weight to the nearest of up to 3 reference weights and counts visits per cat.
It runs entirely in Home Assistant, so the ESPHome device and its entity names stay unchanged.

## How it works

- Each cat has a reference weight (an `input_number` in grams).
- After every visit the closest reference wins, if it is within the tolerance (default 600 g).
- A weight further than the tolerance from every cat becomes `Unknown` and is not counted.
  This also catches a person stepping on the box for a test.
- Weights below 1500 g are ignored.
- The visit is written to the logbook, for example `weight 4380 g -> Cat 1`. After a few days the
  logbook shows the real spread of your cats' weights.
- Daily counters per cat are reset at midnight.

References are not adapted automatically. If two cats are close in weight, a wrong match would pull
the references towards each other. Watch the logbook first and adjust the numbers by hand.

## Setup

1. Create the helpers from [`helpers.yaml`](helpers.yaml). In the UI use the same names, or use the file as a package.
2. Create the two automations from [`automations.yaml`](automations.yaml) (UI -> Edit in YAML).
3. Set the references to your cats' weights in grams. Weigh yourself, then yourself holding the cat,
   and subtract. About 10% accuracy is enough to start.
4. Do not set `initial:` on the helpers, or the values reset on every restart.
5. Rename the cats in the `cat_name` variable of the automation.
6. Optional: add the cards below to the dashboard.

```yaml
type: horizontal-stack
cards:
  - type: tile
    entity: input_text.cat_litter_box_last_cat
    name: Last cat
  - type: tile
    entity: counter.cat_litter_box_cat1_visits
    name: Cat 1
    vertical: true
  - type: tile
    entity: counter.cat_litter_box_cat2_visits
    name: Cat 2
    vertical: true
  - type: tile
    entity: counter.cat_litter_box_cat3_visits
    name: Cat 3
    vertical: true
```

## Limits

- Cats within about the tolerance of each other, or closer than the scale's own spread, will be mixed up.
  With references 500 g apart the boundaries fall halfway between them.
- The weight comes from the box's own scale. How accurate it is for light cats is not known.
- Tested: the matching template on sample weights. Not verified on real visits yet.
