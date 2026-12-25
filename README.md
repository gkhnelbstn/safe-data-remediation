# Safe data remediation

<p>
<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/hero-tall-dark.svg"><source media="(max-width: 600px)" srcset="docs/img/hero-tall-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/img/hero-wide-dark.svg"><img src="docs/img/hero-wide-light.svg" width="100%" alt="A table drawn three times. Before the fix 293,147 of 2,000,000 rows are wrong, after the fix none are, and after the rollback the same rows are back with the same checksum, 47b1e119."></picture>
</p>

`safe-fix` is a small Python tool that runs one bulk `UPDATE` in PostgreSQL so that it can be checked before it commits and undone after. It is a public version, on generated data, of how I fixed 652,513 production ERP records at work.

On 2,000,000 rows it fixed 293,147 in **4.0 s** and rolled them back in **3.4 s**. The table checksum after the rollback is the one from before the fix.

## How a fix runs

1. **Lock.** The rows are locked once, and every later step works on exactly those rows.
2. **Count.** The number of rows must match what you expected, or nothing happens.
3. **Back up.** The old rows and a rollback script are on disk before anything changes.
4. **Update and verify.** A query of your own must return zero, or the whole fix is undone.
5. **Roll back, if you need to.** It is all or nothing, and it stops if somebody has edited a fixed row since.

Every run is recorded, including the ones that were stopped.

## A fix is a small file

Two carriers started to send weights in grams instead of kilograms:

```toml
name = "shipment-weights-in-grams"
table = "public.shipments"
where = "carrier_id in (3, 5) and shipped_on >= date '2025-06-01' and weight_kg > 5000"
set = { weight_kg = "round(weight_kg / 1000, 3)" }
expect_rows = 293147
verify = """
select count(*) from public.shipments
where carrier_id in (3, 5) and shipped_on >= date '2025-06-01' and weight_kg > 5000
"""
```

## Run it

You need Docker and [uv](https://docs.astral.sh/uv/).

```sh
cp .env.example .env        # set a password
docker compose up -d --wait # PostgreSQL 17
uv sync
set -a; . ./.env; set +a
uv run safe-fix demo --rows 2000000
uv run safe-fix apply examples/shipment-weights-in-grams.toml --dry-run
uv run safe-fix apply examples/shipment-weights-in-grams.toml
uv run safe-fix rollback runs/<the folder it printed>
```

## Read more

- [The whole example, with the output of each step](docs/details.md#a-fix-end-to-end)
- [The decisions that make it safe](docs/details.md#the-design-decisions-that-make-it-safe)
- [What it does not do](docs/details.md#scope-and-limits): updates only, PostgreSQL only
- [`tests/test_fix.py`](tests/test_fix.py) checks each claim against a real PostgreSQL

MIT licensed.
