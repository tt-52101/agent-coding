# Cross-Cutting Templates

> **Skill:** SK-SPEC-CX | **Layer:** L2 Reference | **Load:** When generating changelogs, impact reports, or rollback plans
> **Principles:** P7 (Communication — structured output), P4 (Goal-Driven — verifiable)

---

## §1 Changelog Template (Keep a Changelog 1.1.0)

```markdown
# Changelog

## [Unreleased]
### Added
- [feature description] (REQ-XXX)

### Changed
- [change description] (CHG-XXX)

### Deprecated
- [what's deprecated] → [alternative] (Sunset: YYYY-MM-DD)

### Removed
- [what was removed] (since v{version})

### Fixed
- [bug fix description] (BUG-XXX)

### Security
- [security fix description]
```

---

## §2 Impact Analysis Template

```yaml
impact_analysis:
  id: IA-{NNN}
  change_id: CHG-{NNN}
  date: YYYY-MM-DD

  four_layer_analysis:
    code_layer:
      files_changed: [list]
      functions_affected: [list]
      dependencies_broken: [list]

    data_layer:
      tables_affected: [list]
      migrations_required: [list]
      data_integrity_risk: LOW|MEDIUM|HIGH

    api_layer:
      endpoints_changed: [list]
      breaking_changes: [list]
      consumers_affected: [list]

    infra_layer:
      config_changes: [list]
      deployment_changes: [list]
      monitoring_changes: [list]

  risk_score: 1-10
  recommendation: PROCEED|CONDITIONAL|REJECT
```

---

## §3 Rollback Plan Template

```yaml
rollback_plan:
  id: RB-{NNN}
  change_id: CHG-{NNN}

  trigger_conditions:
    - metric: [name]
      threshold: [value]
      window: [duration]

  rollback_steps:
    - step: 1
      action: [description]
      command: [shell/sql]
      timeout: [seconds]

    - step: 2
      action: [description]
      command: [shell/sql]
      timeout: [seconds]

  verification:
    - check: [description]
      expected: [result]

  contacts:
    oncall: [name + phone]
    escalation: [name + phone]

  sla_minutes: [max rollback time]
```

---

## Dependencies

→ **Used by:** stages/S2-change.md (impact analysis output)
→ **Used by:** stages/S8-audit.md (rollback verification)
→ **Related:** specs/change-control.md (rollback SLA requirements)
