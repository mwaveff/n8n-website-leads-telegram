# Website leads to Telegram, without losing any (n8n)

An n8n workflow that takes leads from a website form and sends them to Telegram. Every lead is saved before the message is sent, so a Telegram outage does not cost you a customer.

![Workflow canvas](workflow.png)

## What it does

- Receives the form through a webhook and replies to the visitor right after the lead is saved.
- Ignores bots that fill in a hidden field.
- Returns `400` with the list of missing fields if there is no name or contact.
- Skips the same message from the same contact for 60 minutes.
- Saves each new lead to an n8n data table, then sends it to Telegram.
- Every 10 minutes finds leads that were not delivered and sends them again.

It uses only built-in n8n nodes. No spreadsheet, external database or paid service is needed.

## Setup

1. Import `website-leads-to-telegram.json` into n8n.
2. Run **Create leads table once** by hand. It creates the `website_leads` data table.
3. Create a bot with [@BotFather](https://t.me/BotFather), open it and press **Start**.
4. Add the bot token as a Telegram credential in **Send lead to Telegram** and **Resend lead to Telegram**.
5. In **Settings**, replace `YOUR_CHAT_ID` with your chat ID.
6. Publish the workflow and copy the production webhook URL.
7. Put this URL into [`example-form.html`](example-form.html) or into your own form.

## Request format

`POST /webhook/website-lead` with JSON:

| Field | Required | Notes |
|---|---|---|
| `name` | yes | up to 100 characters |
| `contact` | yes | phone, email or Telegram, up to 150 characters |
| `message` | no | up to 1500 characters |
| `page` | no | page address |
| `website` | no | hidden field for bots, must stay empty |

```bash
curl -X POST https://your-n8n.example.com/webhook/website-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Anna","contact":"anna@example.com","message":"I need a website"}'
```

Replies: `200 {"ok":true}` or `400 {"ok":false,"missing":["contact"]}`. Bots and duplicates also get `200`, so they cannot tell that they were skipped.

## Tested

Tested on self-hosted n8n 2.50.20 against a local mock of the Telegram API: a normal lead, duplicates, a filled hidden field, missing and wrong-type fields, HTML in the text, a very long message, and Telegram being down with later redelivery.

## Limitations

- Two identical requests in the same second can both pass the duplicate check.
- If Telegram accepts a message but the connection drops before the reply, the lead can arrive twice.
- There is no rate limit. Add one in front of the webhook if you expect heavy spam.
- Leads contain personal data. Delete old rows from the data table according to your privacy policy.

## Author

Nazar Vavryk, [Native Solutions](https://nativesolutions.dev/en/): websites, Telegram bots and automation for small businesses. [LinkedIn](https://www.linkedin.com/in/nazar-vavryk777/)

## License

[MIT](LICENSE)
