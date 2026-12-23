# Architecture

```mermaid
flowchart LR
    B([Borrower]) <-->|voice, web call| P

    subgraph P[Bolna]
        STT[Speech to text<br/>Deepgram nova-3: English<br/>Sarvam saaras:v4: Hindi]
        LLM[Language model<br/>OpenAI gpt-5.6-luna<br/>system prompt]
        TTS[Text to speech<br/>ElevenLabs, Anika]
        STT --> LLM --> TTS
    end

    LLM -->|loan ID, date of birth| V[verify_loan]
    LLM -->|after a clear yes| R[record_promise_to_pay]
    LLM -->|after a clear yes| L[send_payment_link]

    V --> API[(Mock loan API)]
    R --> API
    L --> API

    LLM -.->|hardship, dispute, asks for a person| H[Says it is transferring<br/>no live number yet]
```

## Rules on the path

- `verify_loan` runs only after the caller gives both the loan ID and the date of birth.
- The other two tools run only after verification and a clear yes to the read-back.
- If a tool fails, Asha says she is having trouble reaching the system and offers a person. She never reports a failed call as done.
