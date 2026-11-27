# kennily-open-data

Small open datasets and static tools for baby growth and sleep, with sources cited.

Maintained by Ken (Kennily), developer of the Deerly baby tracker app (disclosure: this repo is not independent of that product).

**Not medical advice.** Educational reference only. Ask your pediatrician about your child's growth and sleep.

## Datasets

| Path | Content | Rows |
|---|---|---|
| `who-child-growth/weight-for-age-{boys,girls}-0-24m.json` | WHO LMS, weight (kg), month 0-24 | 25 each |
| `who-child-growth/length-for-age-{boys,girls}-0-24m.json` | WHO LMS, length (cm), month 0-24 | 25 each |
| `who-child-growth/head-circumference-for-age-{boys,girls}-0-24m.json` | WHO LMS, head circumference (cm), month 0-24 | 25 each |
| `infant-sleep/sleep-duration-by-age.json` | Recommended total sleep per 24 h (AASM, NSF) | 3 age bands |

## Tools

- `tools/growth-percentile/` - WHO z-score and percentile calculator (needs http(s); it fetches the JSON files).
- `tools/wake-windows/` - commonly published wake-window ranges (there is no official standard) and cited sleep totals.

## Sources

- WHO Child Growth Standards, https://www.who.int/tools/child-growth-standards/standards. Values were downloaded from CDC's republication of the WHO tables, https://www.cdc.gov/growthcharts/who-data-files.htm (exact file URL is in each JSON's `source_url`).
- Paruthi S, et al. J Clin Sleep Med 2016;12(6):785-786, doi:10.5664/jcsm.5866 (AASM, endorsed by AAP).
- Hirshkowitz M, et al. Sleep Health 2015;1(1):40-43, doi:10.1016/j.sleh.2014.12.010 (National Sleep Foundation).
- Wake windows: Cleveland Clinic, https://health.clevelandclinic.org/wake-windows-by-age (accessed 2026-11-27); not a clinical standard.

## Use

```js
const d = await (await fetch("who-child-growth/weight-for-age-boys-0-24m.json")).json();
const {L, M, S} = d.rows[0];            // month 0
const z = L === 0 ? Math.log(x / M) / S : (Math.pow(x / M, L) - 1) / (L * S);
```

```python
import json
rows = json.load(open("who-child-growth/weight-for-age-boys-0-24m.json"))["rows"]
L, M, S = (rows[0][k] for k in "LMS")
z = ((x / M) ** L - 1) / (L * S)
```

## License

Data: see `DATA_LICENSE.md` (WHO data CC BY-NC-SA 3.0 IGO, non-commercial). Code: MIT, see `LICENSE`.
