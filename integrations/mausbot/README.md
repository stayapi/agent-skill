# OpenMausBot community template

`teams/stayapi/` is a StayAPI bot template in the folder format of [milind-soni/openmausbot-teams](https://github.com/milind-soni/openmausbot-teams) (BotMRR Markdown v2, see its `FORMAT.md`). Upstream allows only `bot.md`, `README.md`, `skills/<name>/SKILL.md` and `avatars/` in a template folder, so the skill copy has no `references/` folder; its reference links point at this repo's `main`.

Refresh the skill copy before each upstream submission:

```bash
sed 's#](references/#](https://github.com/stayapi/agent-skill/blob/main/skills/stayapi/references/#g' \
  skills/stayapi/SKILL.md > integrations/mausbot/teams/stayapi/skills/stayapi/SKILL.md
```

Submit by copying `teams/stayapi/` to `teams/stayapi/` in a fork of the upstream repo, running `npm install && npm test` there, and opening a pull request. Don't commit the generated `catalog.json`, `packages/stayapi.md` or `team.mausteam.json`.
