# decompose-tasks

A lightweight [Agent Skill](https://agentskills.io/) that turns a request, a specification, or an architecture document into implementation tasks for coding agents.

Each task describes a verifiable outcome and gives a fresh agent the context it needs. Closely related changes can stay together, even when they span several layers.

## Install

Run this in your project with the [skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add Dankosik/decompose-tasks
```

## Use in Codex

Invoke the skill directly with a request or point it to an existing document.

```text
$decompose-tasks
Our export command should support inventory shortages as CSV and shipping
totals as JSON. Both reports already exist. Keep the current default when
the caller omits the format.
```

## Example breakdown

1. Export inventory shortages as CSV. Check the rows against the existing report.
2. Export shipping totals as JSON. Check the totals against the existing report.
3. Connect both exporters to the command. Run it for each report, parse the resulting CSV and JSON, and compare the contents with the source reports. Omit the format and verify the previous default still works.

The exporters can be built independently. Both could pass their checks while the command silently ignores the requested format. Task 3 needs both exporters and stays open until the files a caller receives pass those checks.

The [skill](SKILL.md) stops at the task list. To implement it, you can pass the result to [implement-tasks](https://github.com/Dankosik/implement-tasks). The [Codex configuration](agents/openai.yaml) keeps invocation explicit.

## License

[MIT](LICENSE)
