# App Blueprint · Start Here

Architecture & design conventions that make Claude Code (or a teammate) produce consistent, idiomatic code across your backend and frontend — plus the workflow for driving the agent against them.

## What's inside

```
docs/
  api/         backend conventions — pick your stack:
               typescript-nestjs · typescript-expressjs · typescript-nextjs ·
               python-fastapi · java-spring-boot · php-laravel · go-gin · csharp-aspnetcore
  web-ui/      web frontend (component-based + Tailwind)
  mobile-ui/   mobile frontend — react-native · kotlin-xml · kotlin-compose · swift-swiftui · dart-flutter
claude-code/   how to drive the agent: the prompting playbook + a CLAUDE.md template
```

## How to use it (5 minutes)

1. **Pick your stacks.** Open [`docs/api`](docs/api/README.md) and choose your backend; open [`docs/web-ui`](docs/web-ui/README.md) and/or [`docs/mobile-ui`](docs/mobile-ui/README.md) for the frontend. Ignore the stacks you don't use.
2. **Wire it into your agent.** Copy [`claude-code/CLAUDE.template.md`](claude-code/CLAUDE.template.md) into your repo as `CLAUDE.md`, fill in the paths to wherever you put these docs. Now every Claude Code session reads your conventions automatically.
3. **Work the loop.** Read [`claude-code/prompting.md`](claude-code/prompting.md): plan first → "align with the documented architecture" → interview when it's unclear.

## Notes

- **Slots:** every code example uses `<slots>` you replace with your real names. Each folder's `README.md` has its **Placeholders** legend — read it first.
- **One format:** every convention doc follows **Rule → Why → How to apply → Exceptions**.
- **License:** see [`LICENSE.md`](LICENSE.md).
