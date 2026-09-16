# Module Class Naming Convention

Module class names follow the pattern:

```
[Domain][Object][Capability]Module
```

## Segments

| Segment | Description | Required |
|---|---|---|
| `[Domain]` | The business domain or product line (e.g. SSSW, StarTrack). Omit when the module applies to all record types on that object. | Optional |
| `[Object]` | The SObject the module is triggered by (e.g. Case, Contact, Account). | Required |
| `[Capability]` | What the module does — the specific automation concern (e.g. Milestone, DefaultFields, SkillRouting, Escalation). | Required |

## Examples

| Class Name | Domain | Object | Capability |
|---|---|---|---|
| `CaseDefaultFieldsModule` | *(none — all record types)* | Case | DefaultFields |
| `CaseStatusUpdateModule` | *(none — all record types)* | Case | StatusUpdate |
| `SSSWCaseMilestoneModule` | SSSW | Case | Milestone |
| `StarTrackCaseDepotModule` | StarTrack | Case | Depot |
| `SSSWContactAuthorisationModule` | SSSW | Contact | Authorisation |

This mirrors the selector naming convention: `CasesSelector` (core) vs. `SSSWCasesSelector` (domain-specific).
