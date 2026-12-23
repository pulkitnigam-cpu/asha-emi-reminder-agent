# Bolna setup

The agent was created through the Bolna API from `agent_config.json` on 23 December 2026. The steps below rebuild it by hand; tab names come from the Bolna docs. Number settings are starting values to tune by listening. Backup providers can only be set through the API.

## 1. Agent tab
1. In Agent Studio, create a blank agent named `Asha - Bajaj Finance EMI reminder`.
2. Welcome message: paste `welcome_message.txt`.
3. Prompt: paste all of `system_prompt.md`.
4. Languages: English as the default, then add Hindi. If Hindi asks for its own welcome message, use: `नमस्ते, मैं आशा बोल रही हूँ, Bajaj Finance की automated assistant। यह call record हो रही है। क्या मेरी बात Bajaj Finance के account holder से हो रही है?`
5. Turn on **Hangup using a prompt** and paste `hangup_prompt.txt`. It should end the call after the transfer line, but in testing the silence timer in section 5 did that instead.

## 2. Languages tab (voice and transcriber)
| Setting | Start with |
|---|---|
| Transcriber | English: Deepgram nova-3 (backup: Sarvam saaras:v4). Hindi: Sarvam saaras:v4 (backup: Deepgram nova-3) |
| Keywords | EMI, loan ID, LN, Bajaj Finance |
| Voice | ElevenLabs `Anika - Customer Care Agent`, eleven_v4_turbo, for both languages (backup: Sarvam Simran, bulbul:v3) |
| Language switching | Requested or auto detected |

## 3. LLM
OpenAI `gpt-5.6-luna` (backup: Bedrock `gpt-5.6-luna`). GPT-5 models only accept temperature 1.

## 4. Tools tab
1. Choose **Write manually** and paste `verify_loan.json`. Save.
2. Repeat for `record_promise_to_pay.json` and `send_payment_link.json`.
3. Replace `<CLASS_KEY>` with the class key in each one.
4. Do not add Transfer Call. After an exam update, the agent says it is transferring and the call ends.

## 5. Engine tab
| Setting | Start with |
|---|---|
| Words before interrupting | 2 |
| Endpointing | 600 ms |
| Linear delay | 600 ms |
| User online detection | On, after 12 seconds |
| Online message | English: `Are you still there?` Hindi: `क्या आप line पर हैं?` |
| Hangup on user silence | 20 seconds, so the question above plays first |
| Total call timeout | 600 seconds |
| Final call message | Empty if allowed, because the prompt already says goodbye |

## 6. Save and try it
1. Save the agent.
2. Open the arrow next to **Get a call from agent** and choose **Chat with agent** first, then **Web Call**.
3. Read each tool call in **Call History**.

## 7. Copy for test 16
1. Duplicate the agent and name it `Asha - wrong key test (test 16 only)`.
2. In all three tools, change the key to `Bearer wrong-key`. Leave the main agent unchanged.
