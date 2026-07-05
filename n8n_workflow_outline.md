# Optional n8n Workflow Outline

Use this if you prefer a no-code automation instead of the Python script.

## Nodes

1. **Manual Trigger** or **Schedule Trigger**
2. **Google Sheets: Read Rows**
   - Sheet columns should match `leads_template.csv`.
3. **HTTP Request: Claude Messages API**
   - Method: `POST`
   - URL: `https://api.anthropic.com/v1/messages`
   - Headers:
     - `x-api-key: {{$env.ANTHROPIC_API_KEY}}`
     - `anthropic-version: 2023-06-01`
     - `content-type: application/json`
   - Body:

```json
{
  "model": "claude-sonnet-5",
  "max_tokens": 1400,
  "messages": [
    {
      "role": "user",
      "content": "Score this photography lead and write outreach as JSON. Studio: {{$json.studio_context}} Lead: {{$json}}"
    }
  ]
}
```

4. **Code Node**
   - Parse `content[0].text` as JSON.
5. **Google Sheets: Append or Update Row**
   - Save score, priority, angle, first message, follow-ups, and do-not-contact reason.
6. **Filter**
   - Continue only when priority is `high` or `medium`.
7. **CRM or Email Draft Node**
   - Create a draft, not an automatic send, so a human reviews each message.

## Human review rule

Keep the final send step manual. Claude can personalize and prioritize, but the photographer should approve each message before it goes out.
