# Components map

| Component | What it does | Runs on | Backup | Defined in |
|---|---|---|---|---|
| Opening line | Says who is calling, that it is automated and recorded | Bolna | None | `agent/welcome_message.txt` |
| Speech to text | Hears the caller | Deepgram nova-3 (English), Sarvam saaras:v4 (Hindi) | Each covers for the other | `agent/agent_config.json` |
| Language model | Follows the prompt, chooses the reply or tool | OpenAI gpt-5.6-luna | gpt-5.6-luna on Bedrock | `agent/system_prompt.md` |
| Text to speech | Speaks the reply | ElevenLabs, Anika | Sarvam, Simran | `agent/agent_config.json` |
| Language switching | Moves between English and Hindi mid-call | Bolna | None | `agent/agent_config.json` |
| `verify_loan` | Checks loan ID and date of birth, returns the EMI | Mock loan API, `GET /v1/bank/loans` | Says it failed, offers a person | `tools/verify_loan.json` |
| `record_promise_to_pay` | Saves the date and amount agreed | Mock loan API, `POST /v1/bank/promise-to-pay` | Says it failed, offers a person | `tools/record_promise_to_pay.json` |
| `send_payment_link` | Creates a payment link | Mock loan API, `POST /v1/bank/payment-links` | Says it failed, offers a person | `tools/send_payment_link.json` |
| Handover | Says the call is being transferred | Prompt only, no live number | None | `agent/system_prompt.md` |
| Ending the call | End-of-call instruction, then a 20-second silence timer | Bolna | The silence timer | `agent/hangup_prompt.txt` |

Backup providers are configured but have not been tested in a call.
