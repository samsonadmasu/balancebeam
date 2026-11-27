# BalanceBeam

*Keeps your portfolio on the beam.*

An n8n AI-agent workflow. You submit a rebalancing instruction through a form, for example "60% equity, 40% fixed income". The agent then:

1. reads the equity portfolio from a Google Sheet
2. fetches the latest prices from Marketstack
3. writes the prices back to the sheet
4. decides the trades and writes the new quantities back
5. reads the sheet again and keeps adjusting until the target split is met
6. emails the trading decisions and sends a Pushover notification

In n8n the workflow is called **Equity Portfolio Rebalancer**.

Built by [Samson Admasu](https://github.com/samsonadmasu).

## Flow

```
On form submission ──► AI Agent ──► If (output == "OK")
                         │            ├─ true  ──► Pushover: "Rebalancing Successfull"   (quiet)
                         │            └─ false ──► Pushover: "Rebalancer Failed"         (high priority)
                         │
     model: OpenAI Chat Model (gpt-5-mini)
     tools: Google Sheets: get rows · update price · update new quantity
            Marketstack: latest end-of-day prices
            Pushover: push · Gmail: send
```

## Files

| File | What it is |
|---|---|
| [`balancebeam.workflow.json`](balancebeam.workflow.json) | The workflow. Import it in n8n with **⋯ → Import from file** |
| [`user-prompt.txt`](user-prompt.txt) | AI Agent → Prompt (User Message) |
| [`system-message.txt`](system-message.txt) | AI Agent → Options → System Message |

## Setup after importing

The export contains placeholders in place of personal values. Replace them:

| Placeholder | Where |
|---|---|
| `YOUR_GOOGLE_SHEET_ID` | The three Google Sheets tool nodes: pick your sheet from the list |
| `YOUR_PUSHOVER_USER_KEY` | The three Pushover nodes |
| `you@example.com` | Send a message in Gmail → To |

Then reconnect your own Google Sheets, OpenAI, Marketstack, Pushover and Gmail credentials. The JSON references credentials by id only and contains no keys.

The sheet needs these columns: `Ticker ` (with a trailing space; it's the match column), `Quantity`, `Equity ratio`, `Fixed income ratio`, `price`, `Total Value`, `New Quantity After Rebalancing`, `New Total Value`.

## Gotchas

- **The Prompt field must be in Expression mode.** The value starts with `=`. In Fixed mode n8n sends `{{ $json[...] }}` to the model as literal text, and the agent replies by asking for the missing instruction.
- **The form-field key is exact.** It includes the "would you like you to" wording and a trailing space. Drag the field from the form output instead of typing it. Renaming the field to `rebalance_instruction` would make this cleaner.
- **The If node needs an exact `OK`.** The system message tells the agent to reply with exactly `OK` on success. Any other reply, including a clarifying question, goes down the failure branch.
