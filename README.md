# RaftScope

RaftScope is an interactive visualization of the Raft consensus algorithm with five servers. This repository publishes it with GitHub Pages at <https://jangrau13.github.io/raftscope-exercise/>, together with exercises on Raft logs.

**Import challenge** lists the exercises in [exercises/](exercises/). To add an exercise, create it in RaftScope with **Create exercise**: **Export challenge** downloads it as `<name>.json`. Commit that file to `exercises/` and push to `main`. The workflow in [.github/workflows/pages.yml](.github/workflows/pages.yml) then rebuilds the list (`exercises/index.json`) and deploys the site.

## Origin

This site is based on [JeremyLemee/raftscope](https://github.com/JeremyLemee/raftscope) at commit `341cd7f`, a fork of [ongardie/raftscope](https://github.com/ongardie/raftscope), the original RaftScope by Diego Ongaro (copyright 2014 Stanford University, see [LICENSE](LICENSE)).

The original provides the Raft simulation and its visualization. The fork adds network partitions, implemented with [Codex](https://openai.com/codex/). For this course, we added the keyboard legend, the creation and solving of exercises, the download of the logs as images, the layout of the page and the **Client value** field. The simulation also gained 2 rules: every new leader appends a no-op entry (Raft paper, section 8), and a leader that no longer hears from a majority steps down (Ongaro's dissertation, section 6.2).

## Bundled libraries

RaftScope loads its libraries from this folder, so it works without an internet connection: Bootstrap 3.1.1 (MIT), jQuery 2.0.3 (MIT), [bootstrap-slider](https://github.com/seiyria/bootstrap-slider) 3.1.0 (Apache 2.0) and [bootstrap-contextmenu](https://github.com/sydcanem/bootstrap-contextmenu) 0.2.0 (MIT). Of bootstrap-slider and bootstrap-contextmenu, only the files the page loads are kept.
