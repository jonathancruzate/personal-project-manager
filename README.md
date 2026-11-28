# Personal Project Manager

A Muse skill that teaches a personal AI assistant to run a person's
goals, projects, and requests with real project-management discipline,
scaled to the stakes.

Most of what a person hands an assistant over more than one sitting is
a project or a program: a job hunt, a trip, a move, a health effort, a
party, a savings objective, learning a skill. This skill classifies
every effort first (portfolio, program, project, operations), charters
it in one structured record, and then runs it with honest estimates,
critical-path schedules, earned value, a living risk register, change
control on settled plans, and a benefit sustain check at closure.

The method is an original synthesis distilled from PMI's PMBOK Guide
(7th and 8th editions) and the PMP Examination Content Outline,
paraphrased into assistant practice. It is not PMI text and is not
affiliated with PMI.

## Contents

- `SKILL.md`: the playbook itself, in Muse skill format.
- `bin/pmrecord.py`: initialize, validate, and roll up `charter.yaml`
  project records across a workspace of project folders.
- `bin/pmcalc.py`: critical path (CPM), PERT Monte Carlo, and earned
  value (EVM) calculations, wrapping the open source
  [pmcontrols](https://pypi.org/project/pmcontrols/) library, so the
  math is computed, never hand-waved.
- `charter-template.yaml`: the starter charter record.

## The charter record

One `charter.yaml` per project. Required: level, outcome, benefit,
benefit_owner, done_evidence, deadline_or_constraints, stakeholders,
status. Optional: budget_category, risks, sustain, estimates. The
validator refuses to close a project that has a persisting benefit but
no sustain check recorded, because unchecked benefits evaporate
silently.

## Install

Copy the skill folder into your Muse skills directory. For the
scripts:

```bash
pip install pmcontrols pyyaml
python3 bin/pmrecord.py --root ./projects init my-trip
python3 bin/pmrecord.py --root ./projects validate --all
echo '{"activities":[{"id":"a","duration":3,"predecessors":[]},{"id":"b","duration":2,"predecessors":["a"]}]}' | python3 bin/pmcalc.py cpm
```

## Why not a project management app

The skill's position: keep the system of record you already have
(goals, tracked items, budget, calendar) and add structure and math,
not a second platform. Commercial suites demand becoming that second
system of record, and their agent integrations are often plan-gated or
interactive-auth only, which breaks unattended assistant work.

## License

MIT. See LICENSE.
