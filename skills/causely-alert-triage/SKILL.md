---
name: causely-alert-triage
description: >
  Use this skill when the user is starting from an alert or problem — they received a PagerDuty page, Datadog alert, Dynatrace problem, Prometheus/Alertmanager notification, Slack alert, or OpsGenie notification and want to understand what it means or what is causing it. Trigger for questions like "I got paged for KubeContainerWaiting", "what does this alert mean?", "what is causing Dynatrace problem P-2611144662?", "PagerDuty woke me up for high error rate on checkout", "what alerts are firing?", "how many unmapped alerts do we have?", "is this alert noise or real?", or "audit alert noise". Also trigger when the user pastes an alert name, alert or problem ID (such as a Dynatrace `P-` ID), or payload.
---

# Causely Alert Triage Skill


Use `name_lookup(name_mention=)` to resolve names.

---

## Core tools

| Tool | Use when |
|---|---|
| `get_alerts(alert_name_expr=)` | **Search by name or alert ID — no entity IDs needed.** Alerts carry `issues[]` with linked issues. |
| `get_issue_details(issue_id=)` | **Primary follow-up when the alert lists linked issues.** Returns entity_causal_chain, impact_service_graph and all diagnoses for one issue. Works even when the alert's entity no longer exists. |
| `investigate_alert(alert=)` | Linked issues **plus** the alert entity's current health snapshot, in one call. Use only when you need that health snapshot. Fails with not-found when the alert's entity no longer exists (common for deleted or replaced pods). |
| `get_service_summary(service=)` | Full health check when service name is known (alternative entry point) |
| `get_integration_status(cluster_names=)` | Alert rule counts per Prometheus scraper (`alert_rules_configured`, `alerts_active`) |

---

## Decision tree

**Alert received — search by name or alert ID (issues first, usually 2 calls):**
```
get_alerts(alert_name_expr="<alert name or ID>", active_only=true)
  → nothing returned: retry once with active_only=false
    (the alert may have resolved while its Causely issue is still open)
  → alert.issues not empty (any mapping_state):
       get_issue_details(issue_id=) on each alert.issues[].id, most severe first
         → entity_causal_chain (WHY), impact_service_graph (blast radius), all diagnoses
       do NOT call investigate_alert for issues you already have, unless the user also
       wants the alert entity's current health
  → alert.issues empty and mapping_state is unmapped_*: surface the unmapped state and stop;
    do not infer entities
  → alert.issues empty and mapped: no diagnosis explains this alert yet. Report the mapping
    state and symptom. Call investigate_alert(alert=<alert_object>) only if the user wants
    the entity's current health
  → evidence logs: if logs is empty or logs_truncated=true AND has_stored_logs=true,
    fetch with get_logs(diagnosis_id=)
```

**If you did call `investigate_alert`:**
```
  → not-found error: the alert's entity no longer exists (deleted or replaced pod).
    Fall back to get_issue_details on each alert.issues[].id; the issues live on other
    entities (e.g. the controller) and still resolve
  → issues empty but alert.issues not: the linked issues are inactive (incident cleared);
    call get_issue_details(issue_id=) on each alert.issues[].id
  → issue_errors: linked issues whose detail failed to load; retry with get_issue_details
  → health_error set: the health snapshot failed to load; the issues are still valid
```

**Alert received — service name known:** `get_service_summary(service=)`

**"No alerts are firing. Is that real?"** `get_alerts` only returns alerts that have fired. Check `get_integration_status` to tell a cluster with quiet rules (`alert_rules_configured` > 0, `alerts_active` 0) from one with no rules (0). A missing count means the rules sync has not completed, not zero.

**Alert noise audit:** `get_alerts(mapping_state_filters=["unmapped_insufficient_labels","unmapped_entity_not_found","unmapped"])`

---

## Alert mapping states

| Value | Meaning |
|---|---|
| `mapped_entity_symptom` | Mapped to a schema symptom |
| `mapped_entity_only` | Entity found, no schema symptom matched |
| `unmapped_insufficient_labels` | Alert lacks entity-identifying labels |
| `unmapped_entity_not_found` | Entity no longer exists (pod deleted?) |
| `unmapped` | Legacy state |

---

## Severity and state

The alert's `severity` is the alerting tool's rating. The linked issue's `severity` is Causely's. They often disagree, and that disagreement is the point: a Critical alert explained by a Low issue does not need the urgency the alert implies.

- **Lead with the Causely issue's current `severity`.** Report the alert's severity as context, labelled with its source ("Dynatrace: Critical").
- **When they disagree, say so in the verdict**, e.g. "Dynatrace rates this Critical; Causely rates the issue Low." Do not leave the two side by side for the reader to reconcile.
- **Report `peak_severity` when it differs from current** ("Low now, peaked at High").
- **Issue active, primary diagnosis ended:** the issue is recovering; it stays open until its diagnoses have been inactive for a while. Say "recovering", not "active".
- **No linked issue:** there is no Causely severity. Report the alert's severity, say Causely has no diagnosis for it yet, and do not supply one of your own.
- **Recurrence:** when `diagnosis_count` shows the same diagnosis repeating, say so; a recurring Low issue is worth a different next step than a one-off.

---

## Output format

### 🔔 Alert triage: [alert name]

**Verdict:** [one line: what Causely says is causing this, at what Causely issue severity; if the alert's severity disagrees, say so here]
**Severity:** Causely issue [current] (peak [peak_severity] if different) · [source] alert [severity]
**Alert:** [alert_name] · **Source:** [source] · **Status:** [firing / resolved]
**Causely mapping:** ✅ `mapped_entity_symptom` "[symptom_name]" / ⚠️ `mapped_entity_only` / ❌ unmapped ([reason])
**Issue:** [issue name, state (active / recovering / resolved), diagnosis_count, since started_at]
**Primary diagnosis:** [from primary_diagnosis_detail — name + entity]
**Evidence:** [from primary_diagnosis_detail symptoms, events, exceptions; from entity_causal_chain for WHY Causely diagnosed this]
**Blast radius:** [from impact_service_graph — affected services count + names]
**Responsible:** [from responsible_context or causely.ai/team label]
**Suggested next steps:** [your suggestions based on the evidence; Causely returns no remediation text]

---

## Closeout

- Load `submit_feedback` via `tool_search` at the start of an investigation. The tool description has the rest.
