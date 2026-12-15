# Treasure Hunt Manager (Operating Systems project)

A treasure-hunt system written in C for Linux, built around the operating-system topics of the course: files and
directories, processes (`fork`, `exec`), signals and pipes.

Each hunt is a directory (here `1/` and `2/`) holding its treasures in `treasures.dat` and a log of every
operation in `logged_hunt`.

## The programs

| Program | What it does |
|---|---|
| `treasure_manager` | manages hunts from the command line: `--add <hunt>`, `--list <hunt>`, `--view <hunt> <treasure>`, `--remove_treasure <hunt> <treasure>`, `--remove_hunt <hunt>` |
| `treasure_hub` | the interactive interface: `start_monitor`, `list_hunts`, `list_treasures`, `view_treasure`, `calculate_score`, `stop_monitor`, `exit` |
| `treasure_monitor` | a background process started by the hub; it answers the hub's requests and sends results back through a pipe |
| `score_calculator` | computes the players' scores for one hunt (`score_calculator <hunt>`); the hub runs it for `calculate_score` |

```mermaid
flowchart LR
    U([you]) --> HUB[treasure_hub]
    HUB -- "fork + exec" --> MON[treasure_monitor]
    HUB -- "SIGUSR1 / SIGUSR2" --> MON
    MON -- pipe --> HUB
    HUB -- calculate_score --> SC[score_calculator]
    MON --> FILES[("hunt directories<br/>treasures.dat, logged_hunt")]
    MAN[treasure_manager] --> FILES
```

## Build and run

On Linux (or WSL on Windows):

```bash
./compile.sh
./treasure_hub              # interactive
./treasure_manager --list 1 # or manage a hunt directly
```

`compile.sh` builds all four programs with `gcc`.
