# Hearth

Hearth is my [Harnessy](https://github.com/geoberle/harnessy) configuration
for running Claude Code against a local model server. It keeps the profile in
`~/.claude-hearth` and registers it as **Hearth** in T3 Code.

The [profile](harnesses/hearth.yaml) selects `deepseek-v4.1-flash-stq2.5` and loads my
[engineering instructions](instructions.md) and 33 skills. Harnessy fetches
[Ponytail](https://github.com/DietrichGebert/ponytail) and 32 of
[Matt Pocock’s skills](https://github.com/mattpocock/skills) from the
[sources](catalog/sources.yaml) pinned in [harnessy.lock](harnessy.lock).

## Try it

Install [Harnessy](https://github.com/geoberle/harnessy#install), then edit
[the profile](harnesses/hearth.yaml) to match your server and model. The
endpoint `http://llm.hearth:8080` is specific to my network. The API key
`local-no-auth` is a placeholder.

From the repo root, validate the configuration and preview the changes.

```sh
harnessy check --config .
harnessy plan --config .
```

After reviewing the plan, run `harnessy apply --config .` to install the profile.
