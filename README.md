# AI Council

AI Council is a reusable agent skill for pressure-testing ideas and decisions. It gives an AI assistant five complementary perspectives, so it can challenge assumptions, find opportunities, and recommend a practical next step instead of automatically agreeing.

## The five perspectives

| Perspective | Main question |
| --- | --- |
| Constraint | What could stop this from working? |
| First Principles | What do we actually know, and what are we assuming? |
| Expansionist | What worthwhile opportunity or alternative are we missing? |
| Outsider | How might someone with a different stake or background see this? |
| Executor | What is the smallest useful action to take next? |

The aim is constructive disagreement, not reflexive contrarianism. The assistant should agree when the evidence supports it and explain uncertainty when it does not know. The five perspectives can be simulated by one model; this skill does not itself launch five models or independent agents.

## Set up with Codex

Copy `SKILL.md` into a folder named `ai-council` under your Codex skills directory. For example, from a PowerShell terminal opened in this repository:

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\skills\ai-council"
Copy-Item .\SKILL.md "$HOME\.codex\skills\ai-council\SKILL.md"
```

On macOS or Linux, from this repository:

```bash
mkdir -p ~/.codex/skills/ai-council
cp SKILL.md ~/.codex/skills/ai-council/SKILL.md
```

Start a new Codex session if necessary, then invoke it explicitly:

```text
Use $ai-council to pressure-test my plan: [describe your idea, goal, and constraints].
```

Codex may also select the skill automatically when the request matches its description. Skill discovery and installation locations can vary with your Codex configuration.

## Use with other AI agents

For agents that support the `SKILL.md` convention, place the file in a skill directory recognized by that agent, using its documentation for the exact location and discovery steps. For agents without skill support, provide the contents of `SKILL.md` as task instructions or attach the file and ask the agent to follow it. Tool access, instruction priority, and automatic discovery vary by agent.

Try prompts such as:

- “Use the AI Council to challenge my business idea. My budget is $500 and I have one month.”
- “Run this product plan through the five perspectives and tell me the strongest reason it might fail.”
- “I have already decided to proceed. Use the council to find the biggest risk and a first experiment.”

The council works best when you include your goal, constraints, available evidence, and what decision you need to make.
