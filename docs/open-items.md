# Open items

State on 2026-12-21 (`main` after v0.5.1, foundation 0.13.0). Delete an item when it is done.

- [ ] Python docstrings: the foundation gives them the `comment` slot from 0.14.0 on (merged, not released yet). After updating, drop the whole "Python docstring" rule and adapt its tests.
- [ ] `overrides` in `package.json` lifts vsce's `minimatch` to 11.x (GHSA-c859-jr93-m5j4, GHSA-g3hv-75wg-m249). Remove it once a stable vsce asks for 11.x itself; 4.1.2 prereleases already do.
