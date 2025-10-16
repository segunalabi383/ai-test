# Pseudo Code for No-Code Automation (Zapier/Make)

## Email to Case (Zap 1)
```
Trigger: New email to ingestion address
Actions:
  - Extract sender, subject, body, timestamp
  - Generate unique case ID
  - Create new row in Google Sheets (Case DB)
  - Post message to #customer-support-demo Slack channel
```

## Slack to Case (Zap 2)
```
Trigger: New message in #customer-support-demo
Actions:
  - Extract sender, message, timestamp
  - Generate unique case ID
  - Create new row in Google Sheets (Case DB)
  - Post message to #customer-support-demo Slack channel
```

## Escalation Monitor (Zap 3)
```
Trigger: Scheduled (every hour)
Actions:
  - For each open case in Google Sheets:
      - If >48h since last admin response, post escalation to #alerting-demo
      - If >3 follow-ups from customer without admin response, post escalation
      - If message contains "urgent" or "immediately", post escalation
```

## Case Closure (Zap 4)
```
Trigger: New message from admin (email or Slack)
Actions:
  - If message contains "I’m closing this case.", mark case as closed in Google Sheets
  - Post log to #logging-demo Slack channel
  - New messages from same customer after closure start a new case
```
