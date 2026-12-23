# Asha: an EMI reminder voice agent

Asha is an outbound voice agent built on [Bolna](https://www.bolna.ai) for a Bajaj Finance case study. She checks who is on the line, says what is due, and either notes a payment date or sends a payment link. She speaks English and Hindi.

Built by Pulkit Nigam for the Mesa School Voice AI final build, 23 December 2026. It uses a mock loan API and mock data. It is not affiliated with or endorsed by Bajaj Finance.

**[Talk to Asha](https://pulkitnigam-cpu.github.io/asha-emi-reminder-agent/)** in your browser. No login needed.

## How a call goes

1. Asha says who she is, that she is automated and that the call is recorded, then asks for the account holder.
2. She asks for the loan ID, repeats it, and asks for the date of birth.
3. `verify_loan` checks both. No loan detail is shared before they match.
4. She says the EMI amount, due date and status.
5. **Pay later:** she reads back the amount and date, waits for a clear yes, then calls `record_promise_to_pay`.
6. **Pay now:** she confirms the amount, waits for a yes, then calls `send_payment_link`.
7. **Hardship, a dispute or a request for a person:** she says she is transferring the call. She does not argue or push.

## What is in this repo

| Path | What it is |
|---|---|
| `agent/system_prompt.md` | The full prompt |
| `agent/welcome_message.txt`, `agent/hangup_prompt.txt` | Opening line and end-of-call instruction |
| `agent/agent_config.json` | The whole agent, for the Bolna API |
| `agent/bolna_setup.md` | Setup steps and settings |
| `tools/` | The three tool definitions |
| `tests/test_log.md` | Results of the voice tests |
| `tests/eval_set.md` | The test plan, written before testing |
| `tests/api_check.md` | Direct checks of the loan API |
| `docs/architecture.md` | Architecture diagram |
| `docs/index.html` | The public call page. Its `pk_` key is a Bolna web widget key, made for public pages |
| `docs/components.md` | Components map |

## Set it up

You need a Bolna account and the class key for the mock loan API.

1. Follow [`agent/bolna_setup.md`](agent/bolna_setup.md) to create the agent.
2. Replace `<CLASS_KEY>` in each tool with your class key, inside Bolna only. Never commit a real key.
3. Open the agent in Bolna and start a web call.
4. Try loan ID `LN-300301` with date of birth 15 July 1990.

## Results

14 of the case study's 17 tests were run by voice and all 14 passed, five of them only after fixes. Three were not run. Across the passing runs, the median reply time was 0.7 seconds and the slowest was 1.9 seconds. Details are in [`tests/test_log.md`](tests/test_log.md).

## Known gaps

- **No live transfer.** Following an exam update, Asha says she is transferring the call; no person joins.
- **No SMS.** `send_payment_link` creates a link through the mock API, but nothing is delivered to a phone.
- **Slow ending.** After her last line, the call usually stays open until the caller hangs up or the silence timer ends it, about 25 seconds later.
- **Backups not tested.** Backup speech, language and voice providers are configured but were never triggered in a call.
- **Three tests ran on an earlier model.** Tests 2, 6 and 12, and half of test 13, passed on `gpt-5.4-mini` and were not repeated on `gpt-5.6-luna`.
