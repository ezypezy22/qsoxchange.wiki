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
| `number_rules` | a fixed shape for the number: `plain`, `cq_zone`, `arrl_dx`, `sweepstakes`, `jidx`, `age`, `iaru`, `field_day`, `cwt`, `iota`, `yudx`, `cq_ww_rtty`, `commonwealth`, `home` (see `[home]`), `naqp` (name and location), `alara` (name and ALARA, YL or OM) |
| `[home]` | the contest's home countries: `dxcc` (their DXCC numbers) and `name` (what their stations are called in messages). Without `number_rules = "home"` they send no code of their own (SAC). With it, the stations that send a code instead of a serial. `dxcc` (their DXCC numbers), `label`, and the codes as `codes = [...]`, `arrl_states = true` or `sections = true` (any letters and digits if none); `others_send_nothing` (ARRL 160), `home_sends_serial` (UBA), `mult_chars` (WAG counts a DOK's first letter), `not_mult` (codes that aren't multipliers) |
| `one_station_on` / `one_station_on_also` | a continent one of the two stations must be on, and countries counted as on it too (NAQP: `"NA"` and Hawaii, `[110]`) |
| `max_on_minutes` / `min_off_minutes` | a single operator's limit on time on the air, and how long a gap must be to count as off time (30 minutes if not given); Contest info shows the time used against it |
| `one_station_in` | one of the two stations must be here: DXCC numbers as text, or a number and call area (`"15:0"`, Asiatic Russia's 0 district) |
| `number_list` | a file of valid codes (as VK Shires uses), which also lets the number take letters |
| `[rework] kind` | `never`, `off` (no dupes), `block` (time blocks), `interval` (minutes between contacts) |
| `[rework] per` | `band`, `mode`, `block` |
| `[scoring] formula` | `sum_points`, `points_times_mults`, `block_points_times_mults` |
| `[scoring]` extras | `best_days` (the best N UTC days, Ross Hull), `area_bonus` and `area_bonus_first` (bonus points for the first contacts with each call area on each band, Commonwealth), `no_score_dxcc` (countries that score nothing) |
| `[scoring.points] kind` | `fixed`, `region` (by country or continent), distance, `home_away` and others; for `distance`, `max_locator_chars = 4` measures between grid squares and takes 4-character locators (WW Digi), and `step_km` with `step_base`, `step_up`, `step_min` and `step_band` scores in steps of distance (Stew Perry, Russian DX); `home_away` gives points by whether each station is in the home country, with `group_dxcc` for a group scored apart (King of Spain, UBA); `sac` and `alara` score as those contests do |
| `[multiplier] kind` | `prefix`, `number`, `country`, `cq_zone`, `state`, `section`, `prefecture`, `itu_zone`, `society`, `callsign`, `iota`, `county`, `grid_field` (the received locator's first two letters), `home_area` (the home station's code) |
| multipliers | several are allowed; `band_value` weights one by band (WAE); a country multiplier can take `only_dxcc` (only these count), `only_cont` (only countries on these continents), and `call_areas` (these count by call area, as PACC counts W1, W2…), with `first_digit_area` taking the prefix's first digit and counting a call with none as area 0 (SAC) |
| `qtc_points` | points for each QTC (WAE) |
| `[[categories]]` | the Cabrillo categories offered in the log setup |

The full list, with every option, is in
[`src-tauri/src/contest/def.rs`](https://github.com/ezypezy22/qsoxchange/blob/main/src-tauri/src/contest/def.rs).

If a file has a mistake, the start screen (where you choose a database and log) lists it, and that contest is left out. Check your scoring against a few contacts worked out by hand before
the contest.

Made a contest others could use? Open a pull request adding it to `src-tauri/contests`.
