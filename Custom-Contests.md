# Custom contests

Each contest is defined by a TOML file. The built-in ones are in
[`src-tauri/contests`](https://github.com/ezypezy22/qsoxchange/tree/main/src-tauri/contests). To change a rule without waiting for a
new release, or to add a contest, put a `.toml` file in QSOXchange's `contests` folder:

| Platform | Folder |
| --- | --- |
| Windows | `%APPDATA%\com.qsoxchange.app\contests\` |
| macOS | `~/Library/Application Support/com.qsoxchange.app/contests/` |
| Linux | `~/.config/com.qsoxchange.app/contests/` |

**A file with the same `id` as a built-in contest replaces it.** Restart QSOXchange to pick up a change. For a one-off event, the
built-in **Generic contest** may be all you need (see [Contests](Contests#the-generic-contest)).

## The easiest way

Copy the built-in contest closest to yours, give it a new `id` and `name`, and change what differs. Each built-in file starts with a
comment summing up the rules it follows.

## An example

The Harry Angel Sprint: 106 minutes on 80 m, RST and a serial, VK and ZL stations only, 2 points on CW and 1 on phone, each station
once per mode.

```toml
id = "wia-ha"
name = "Harry Angel Memorial 80m Sprint"
region = "Australia & Oceania"          # where it's listed in New log
cabrillo_name = "WIA-HARRY ANGEL"       # the CONTEST: line in Cabrillo
rules_url = "https://www.wia.org.au/members/contests/harryangel/"
duration_minutes = 106
default_start_utc = "10:00"
bands = ["80m"]
modes = ["PH", "CW"]
exchange = ["rst", "serial"]
workable = ["VK", "VL", "VJ", "VI", "AX", "VH", "VM", "VN", "VZ", "ZL", "ZM"]

[rework]
kind = "never"        # each station once…
per = ["mode"]        # …per mode

[scoring]
formula = "sum_points"

[scoring.points]
kind = "fixed"
mode = { CW = 2 }     # 2 on CW; other modes take the default of 1

[[categories]]
key = "CATEGORY-OPERATOR"
options = ["SINGLE-OP", "MULTI-OP", "CHECKLOG"]
default = "SINGLE-OP"
```

## What can be set

| Setting | Values |
| --- | --- |
| `exchange` | any of `rst`, `serial`, `number`, `locator`, `text` |
| `number_label` | the label on the number box, such as `"Name and number"` |
| `number_rules` | a fixed shape for the number: `plain`, `cq_zone`, `arrl_dx`, `sweepstakes`, `jidx`, `age`, `iaru`, `field_day`, `cwt`, `iota`, `yudx` |
| `number_list` | a file of valid codes (as VK Shires uses), which also lets the number take letters |
| `[rework] kind` | `never`, `off` (no dupes), `block` (time blocks), `interval` (minutes between contacts) |
| `[rework] per` | `band`, `mode`, `block` |
| `[scoring] formula` | `sum_points`, `points_times_mults`, `block_points_times_mults` |
| `[scoring.points] kind` | `fixed`, `region` (by country or continent), distance and others; for `distance`, `max_locator_chars = 4` measures between grid squares and takes 4-character locators (WW Digi) |
| `[multiplier] kind` | `prefix`, `number`, `country`, `cq_zone`, `state`, `section`, `prefecture`, `itu_zone`, `society`, `callsign`, `iota`, `county`, `grid_field` (the received locator's first two letters) |
| multipliers | several are allowed; `band_value` weights one by band (WAE) |
| `qtc_points` | points for each QTC (WAE) |
| `[[categories]]` | the Cabrillo categories offered in the log setup |

The full list, with every option, is in
[`src-tauri/src/contest/def.rs`](https://github.com/ezypezy22/qsoxchange/blob/main/src-tauri/src/contest/def.rs).

If a file has a mistake, the start screen (where you choose a database and log) lists it, and that contest is left out. Check your scoring against a few contacts worked out by hand before
the contest.

Made a contest others could use? Open a pull request adding it to `src-tauri/contests`.
