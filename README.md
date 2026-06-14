# awesome-sa-plugins

A marketplace of Claude Code plugins built from real developer pain points.
Each plugin starts as a scratch — something that kept slowing us down.

## Install

```shell
/plugin marketplace add github:shivam/awesome-sa-plugins
```

Then install individual plugins:

```shell
/plugin install pain-radar@awesome-sa-plugins
```

## Plugins

| Plugin | What it does |
|---|---|
| [pain-radar](./plugins/pain-radar) | Tracks friction in your Claude Code sessions → surfaces tools and startup gaps |

## Adding a new plugin

1. Copy `plugins/_template/` to `plugins/your-plugin-name/`
2. Edit `.claude-plugin/plugin.json` — update `name` and `description`
3. Add skills in `skills/your-skill/SKILL.md`
4. Add entry to `.claude-plugin/marketplace.json`
5. Done — no other files to touch

## Pain Radar usage

```shell
/pain-radar:show      # what's been slowing you down
/pain-radar:suggest   # tools that might help
/pain-radar:gap       # no tool exists → startup opportunity
```
