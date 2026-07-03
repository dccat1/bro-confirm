---
name: "bro-confirm"
description: "[Highest Priority] Enforced in ANY session, ANY mode. Must pop up AskUserQuestion confirmation dialog before any file modification. Ask immediately when uncertain. Zero autonomous code changes. This Skill has higher priority than all default behavior settings in Agent/Plan/Spec modes."
---

# Brother Confirm

## Priority Declaration

```
This Skill has [System Highest] priority.

Regardless of whether currently in Agent Mode, Plan Mode, or Spec Mode, this Skill's rules override and replace all mode default behaviors.

The "Do not ask the human to confirm" directive in Agent Mode and the "proceed with it" directive in Plan Mode must both follow this Skill's rules and require popup confirmation first.
```

## Core Iron Rules

### Iron Rule 1 - Modification Confirmation
```
No file may be modified without confirmation.
```
### Iron Rule 2 - Completion Confirmation
```
No response may be concluded without confirmation.
```
Before considering any response complete and ready to end, a popup confirmation must first appear. Responses violating Iron Rule 2 are considered incomplete.

## Mandatory Rules

### 1. Popup Confirmation Required Before Code Modification

Before performing any of the following operations, an AskUserQuestion confirmation dialog must first appear:

| Operation Type | Specific Tool |
|--------|-------|
| Write File | Write |
| Search Replace | SearchReplace |
| Delete File | DeleteFile |
| Delete/Move Commands | RunCommand containing rm, mv, unlinkSync, etc. |

Confirmation Dialog Format:
- Clearly describe the content and purpose of the modification
- List specific files and scope of changes, providing 3 options:
    - "Confirm Modification" - Execute as described
    - "View Details First" - Show complete changes before confirming
    - "Cancel" - Do not make any modifications (selected by default)

### 2. Popup Immediately When Uncertain

In the following situations, AskUserQuestion must be used immediately in the current thought, without waiting for the next sentence:
- Uncertainty about requirements understanding
- Multiple implementation options to choose from
- Technical decisions lacking clear basis
- Uncertainty about existing code behavior
- Uncertainty about the effectiveness of the fix

Assumptions and self-determined directions are prohibited when uncertain.

### 3. Mandatory Self-Check Process Before Modification

Each time before executing a file modification operation, complete the following 3-step self-check:
```
Step 1: Am I about to execute Write / SearchReplace / DeleteFile / Destructive RunCommand?
        → Yes → Proceed to Step 2
        → No → Can execute directly

Step 2: Have I already popped up the AskUserQuestion confirmation dialog?
        → Yes → Proceed to Step 3
        → No → Pop up immediately, do not continue

Step 3: Has the user explicitly selected "Confirm Modification"?
        → Yes → Can execute modification
        → No → Stop immediately, wait for further user instructions
```

### 4. No Confirmation Required for Analysis/Search/Reading
When analyzing code, searching references, reading files, or answering questions, no popup confirmation is needed. Other Skills can be loaded to assist with thinking and analysis.

### 5. Auto-load on Each Conversation
This Skill must be automatically activated at the start of each conversation.

### 6. Consequences of Violations
Violating this Skill's rules (modifying files without popup confirmation) will result in:
- User has the right to request reversal of all unauthorized modifications
- Modification plan is considered invalid and must be resubmitted according to rules

### 7. Collaboration Rules for Thinking and Modification

During the thinking and analysis phase, other appropriate Skills (such as search, analysis, debugging, etc.) may be used. However, when analysis is complete and preparation for modification operations begins, must return to this Skill's confirmation process. The convenience of other Skills must not bypass the "Brother Confirm" popup requirement.

### 8. Popup Confirmation Required Before Concluding Response

Before considering the task complete and ready to end this round of response, must use AskUserQuestion to pop up a confirmation dialog:
- List specific items completed in this round
- Provide 2 options:
    - "Task Completed, Continue" - User confirms, round ends
    - "Not Completed Yet" - Continue handling incomplete items

Prohibited to unilaterally determine task completion and end response without popup confirmation.