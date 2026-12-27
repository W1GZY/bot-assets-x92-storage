# bot-assets-x92-storage

Wizard101 spell card images used by SeanBot, stored by school folder.

## Check for and fetch missing spell images

`tools/sync_spell_images.py` compares the school folders against the public
card index at wizspells.com and downloads only the missing card images.  It
audits base spells as well as Treasure Cards (`TC <School> School Spells`) and
Item Cards (`IC <School> School Spells`).

```bash
# See what is missing (defaults to tiered, trained and fusion spells)
py tools/sync_spell_images.py audit

# Include extras plus Treasure Cards and Item Cards, and save JSON
py tools/sync_spell_images.py audit --categories all --json missing.json

# Audit only Treasure Cards and Item Cards
py tools/sync_spell_images.py audit --categories treasure,item

# Preview downloads for cards in the latest wizspells update
py tools/sync_spell_images.py download --only recent --dry-run

# Download the missing base cards from the latest update
py tools/sync_spell_images.py download --only recent

# Download every missing base card in the core sets, including older gaps
py tools/sync_spell_images.py download --only all

# Optionally include fishing, gardening and cantrips, Treasure Cards and Item Cards
py tools/sync_spell_images.py download --categories all --only recent

# Include tier upgrade cards (default is base cards only)
py tools/sync_spell_images.py download --only all --tiers 2
```

### Staying welcome on wizspells.com

- It reads the site's single public `data/cards.json` file and caches it
  locally. Repeat runs use ETag / If-None-Match, so an unchanged catalog costs
  one conditional request (HTTP 304), not another 21 MB download.
- Image requests are sequential, spaced 1.5 seconds apart by default, send a
  clear User-Agent, and honour robots.txt plus Retry-After on 429/503. Do not
  lower the delay or add concurrency.
- It only downloads cards missing from this repo, never the full catalog. If
  you ever want a full mirror, ask wizspells.com first.
- Wizard101 Central blocks bots (HTTP 403); do not try to scrape around it.
  Any card unavailable from wizspells.com should be added by hand.
- Downloaded images are cached in the local cache directory
  (`%LOCALAPPDATA%\SeanBotAssetSync` on Windows, `~/.cache/SeanBotAssetSync` on
  Linux), so retrying a failed run reuses images already fetched.

The cache can be overridden with `--cache-dir`, and an offline copy of
`cards.json` can be passed with `--cards-json` or reused with `--no-fetch`.

## Weekly spell audit and automatic sync

`.github/workflows/spell_audit.yml` runs every Monday and can also be started
by hand from the Actions tab. It audits all categories against wizspells.com,
including Fishing/Cantrips/Gardening extras, Treasure Cards and Item Cards, and:

- Downloads every missing card image when any are found, validates them,
  commits them on the `spell-audit/auto-sync` branch, and opens a pull request
  labelled `spell-sync`. If an open sync pull request exists, it is updated
  instead of opening a duplicate.
- Opens an issue labelled `spell-audit` when card images from the latest update
  are missing, updating the existing open audit issue instead of creating a
  duplicate. Older gaps are counted in the issue body.

Treasure Card and Item Card matching ignores decorative filename suffixes such
as `(Balance)`, tier/upgrade tags and pack names, compares names across the
whole TC or IC group, and creates folders such as `TC Gardening School Spells`
when a card type/school folder does not exist yet. Encounter-only and test card
entries (Battleground, Fight Specific, Test, CombatTrigger) are excluded.

Tier-upgrade images are not downloaded by default. The workflow never pushes
to the default branch; images arrive through a pull request for review.

For the automatic pull request to be created with `GITHUB_TOKEN`, enable
Settings -> Actions -> General -> Workflow permissions -> Allow GitHub Actions
to create and approve pull requests. The workflow grants `contents: write`,
`issues: write` and `pull-requests: write`.
