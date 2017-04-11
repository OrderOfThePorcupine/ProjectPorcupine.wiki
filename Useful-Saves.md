For testing purposes it can be useful to have a savegame to refer to. For example, to test the pathfinding system it can be useful to produce a maze map, and to make test reproducible the same maze should be used each time ([ref](https://github.com/TeamPorcupine/ProjectPorcupine/issues/369)). This is a place to collect any savegames you want to share for testing.

For each entry please include:
* your name on Github,
* a link to the save (probably best to use a [gist](https://gist.github.com/)),
* the date,
* a reference to the version of the game you used to make your save (e.g. either a SHA1 hash of a commit on master, commit number on master, or a link to a commit on your own fork),
* links to any relevant issues / pull requests,
* and a brief description.

Tracking the game version used is necessary because the game is still in a phase of rapid development which may unfortunately break savegame formats.

Example:

Save to test broken save/load code
-------------------------------------
  - Author: [@mikejbrown](https://github.com/mikejbrown)
  - Save file: https://gist.github.com/mikejbrown/4539f2730471fd106f124571c24f108d
  - Date: 26 Aug 2016
  - Game version: [ed1475df](https://github.com/TeamPorcupine/ProjectPorcupine/tree/ed1475df3e3934262c614c57e44be05c8a18f807) (I think -- unfortunately I did not record this at the time. Do as I say, not as I do!)
  - Relevant issues/PRs: [#813](https://github.com/TeamPorcupine/ProjectPorcupine/issues/813)
  - Description: There was a report of an exception thrown on saving. I made this save to show that saving works, but loading doesn't. Using the save others were able to find errors in the xml handling code and eventually fix the bug (see the PR).

StressTest, testing handling large amount of animating furniture (or any test that needs lots of fast updating furniture)
-------------------------------------
  - Author: [@koosemose](https://github.com/koosemose)
  - Save file: https://gist.github.com/koosemose/0fc1cd920af39b3b9fb8a7a6ee666d35
  - Date: 7 Dec 2016
  - Game version: [d05108872e7fbd9b605a256986992643c48b744b](https://github.com/TeamPorcupine/ProjectPorcupine/commit/d05108872e7fbd9b605a256986992643c48b744b)
  - Relevant issues/PRs: No particular issue, just general Stress Testing
  - Description: Save file has a large amount of O2 Generators, Power Generators (with power cells nearby to fill them) and enough rtgs to power all the O2 gens, along with power cable connections.