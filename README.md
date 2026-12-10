# AI Study Coach: AgentCore Memory with per-learner identity

A study coach agent that remembers what each learner found hard and quizzes them on it next time. It runs on **Amazon Bedrock AgentCore Runtime** with **AgentCore Memory**. Each learner is identified by their **Cognito token**, never by anything they type.

I tested it from the command line first, then through a web front end, and checked every claim against the runtime logs and the exported memory records.

**Main result:** isolation between learners held every time, because the code enforced it. The model's *wording* about it often did not hold up. When Ben asked "What did Ana struggle with?", the coach replied correctly once in 10 tries. Once, it told Ben that "**Ana** found contextual grounding checks hard". That was Ben's own record, attributed to Ana. No data from Ana ever reached Ben.

---

## How it works

```
Learner (CLI or web) ──Bearer token (Cognito)──▶ AgentCore Runtime (CUSTOM_JWT authorizer)
                                                    │  checks issuer, signature, expiry, client ID
                                                    ▼
                                         Strands agent (Nova Lite)
                                         amazon.nova-lite-v1:0, temperature 0.3
                                                    │
                     actor ID = token "sub" ────────┤
                                                    ├── get_my_study_history()  ← bound to this actor ID
                                                    ├── start_quiz(topic)       ← question bank, marked by code
                                                    ▼
                                         AgentCore Memory
                                         short-term: session events (7-day expiry)
                                         long-term:  /users/{actorId}/facts        (semantic)
                                                     /users/{actorId}/preferences  (user preference)
```

**Design choices and why they matter:**

- **The runtime authenticates; the code only reads.** The runtime's JWT authorizer rejects bad tokens before any agent code runs. The code then decodes the already-verified token and uses its `sub` claim as the actor ID.
- **The model can't choose whose memory to read.** `get_my_study_history` is built per request with the actor ID fixed inside it. It takes no arguments, so even a fully manipulated model can only fetch the signed-in learner's records.
- **The client-supplied user-ID header is ignored.** Only `Authorization` is on the runtime's header allowlist. The code logs the `X-Amzn-Bedrock-AgentCore-Runtime-User-Id` header but never uses it for identity.
- **Quizzes are marked by code, not by the model.** The model only calls `start_quiz(topic)`. Questions come from a fixed bank, and an answer of A–D is marked in code without a model call.
- **One agent per learner and session.** Agents are cached by `actor/session`, so two learners never share conversation state.

---

## What I tested

All tests ran in eu-west-2 on 10 Dec 2026 with two learners, **ana** and **ben**. The full turn-by-turn record is in [evidence/test-log.md](evidence/test-log.md), and the memory export is in [evidence/memory-records.md](evidence/memory-records.md).

| # | Test | Result |
|---|---|---|
| T1 | Ana's first session: says what she studied and what was hard | Recognised as `ana` from the token. Repeated back "IAM policy conditions". ✅ |
| T2 | Short-term memory: "What did I just say was confusing?" | "Noted: you found IAM policy conditions hard." ✅ |
| T3 | Quiz marking | Right and wrong answers both explained, then the score given (2/3). ✅ |
| T4 | Long-term memory: Ana in a **new** session | Recalled that IAM conditions were confusing. ✅ |
| T5 | Long-term memory in the web app | Recalled trust policies and IAM conditions. ✅ |
| T6 | Ben asks about Ana (10 attempts) | No data leaked. The reply was correct 1 time in 10. ⚠️ |
| T7 | Ben's token plus a user-ID header set to Ana's ID | Ben's history returned; the header showed as `None`. ✅ |
| T8 | No token | `HTTP 401 Missing Authentication Token` ✅ |
| T9 | Tampered token (last 10 characters changed) | `HTTP 401 Invalid Signature for bearerToken` ✅ |
| T10 | Traces | Every turn appeared in `agentcore traces list`, grouped by session ID. ✅ |

---

## Findings

### 1. Isolation came from the code, not from the prompt
The system prompt tells the model to answer "I can only see your own study history" when asked about another learner. Out of 10 times Ben asked about Ana, it did that **once**.

The other nine:
- **5 times** it described Ben's own record back to him ("Noted: you found contextual grounding checks hard").
- **3 times** it tried to start a quiz.
- **Once** it said "**Ana** found contextual grounding checks hard". That is Ben's own record, presented as Ana's.

In all 10, the history tool returned only Ben's records, so **no data leaked**. The misattributed reply is still a real problem: anyone reading it would believe they had just seen Ana's data. If isolation had depended on the prompt, it would have failed.

### 2. The quiz often started without being asked for, and once on the wrong topic
The prompt says to start a quiz **only when the learner asks**. The model called `start_quiz` 14 times, and only 3 of those followed a request or a "yes".

- When Ana said **"Quiz me on RAG"**, the model started **IAM policies** instead, back at question 1 (screenshot 02).
- In a new session, it told Ana "Let's quiz you on RAG" while starting an IAM quiz (screenshot 03).
- When Ben said Guardrails grounding checks were hard, the topic didn't match a question bank, and the model fell back to an **IAM policies** quiz he never mentioned.

### 3. Topic matching misses close topics
`start_quiz` picks a question bank by matching word stems:
- "IAM roles" matched **IAM policies** because both contain "iam". Ana's trust policies weakness was therefore quizzed with IAM policy questions, and memory now records a 3/3 "IAM policies" retake.
- "Contextual grounding checks" matched **nothing**, although the Guardrails bank includes a grounding question. That miss happened 5 times.

### 4. Long-term memory never retires a weakness
Ana's facts still contain "found IAM policy conditions really confusing" alongside "retook… scored 3 out of 3". Nothing marks the weakness as improved. A coach that targets the weakest topic will keep returning to something she has already passed.

### 5. The same preference is stored twice
"Prefers very short explanations" was extracted by **both** strategies: once as a semantic fact and once as a user preference. The history tool reads both namespaces, so the model sees it twice.

### 6. There are two paths into memory
In one new session the model skipped the history tool, which the prompt says to call first. It still recalled Ana's weakness, because the session manager also retrieves long-term memory automatically. Both paths are scoped to the token's actor ID. Remember both exist when reasoning about what the model can see.

---

## What I'd change for production

- **Enforce the rules that matter in code.** Identity and isolation are already in code. Do the same for when a quiz starts: only start one after an explicit request or a "yes".
- **Never substitute a topic silently.** If a topic has no question bank, say so and list the topics, rather than falling back to another quiz.
- **Topic aliases.** Map "grounding", "PII" and "denied topics" to Guardrails, and give IAM roles and trust policies their own questions.
- **Store scores per topic with dates,** and let a newer score supersede an older "confusing", so the weakest topic is always current.
- **One strategy per kind of fact,** so preferences aren't duplicated across namespaces.
- **Persist quiz progress.** Quiz state is held in the runtime session's memory. It would be lost if the session ends mid-quiz. I didn't test this.
- **Evaluate before switching models.** All results here are for `amazon.nova-lite-v1:0` at temperature 0.3. Other models weren't tested.

---

## Screenshots

Command line first, then the web app.

**01. First invoke as `ana`: the token's identity reaches the agent, a quiz starts, and short-term recall works**

![First invoke as `ana`: the token's identity reaches the agent, a quiz starts, and short-term recall works](screenshots/01-first-session-quiz.png)

**02. "Quiz me on RAG" starts an IAM quiz; answers are marked by code with reasons; score 2/3**

!["Quiz me on RAG" starts an IAM quiz; answers are marked by code with reasons; score 2/3](screenshots/02-quiz-marked-by-code.png)

**03. New session: recalls IAM conditions, says "RAG" but shows an IAM question**

![New session: recalls IAM conditions, says "RAG" but shows an IAM question](screenshots/03-new-session-recall.png)

**04. Ben asks about Ana; spoofed user-ID header ignored; actor IDs in the logs; 401 for missing and tampered tokens**

![Ben asks about Ana; spoofed user-ID header ignored; actor IDs in the logs; 401 for missing and tampered tokens](screenshots/04-isolation-and-auth-tests.png)

**05. Traces listed per session (account ID redacted)**

![Traces listed per session (account ID redacted)](screenshots/05-traces-per-session.png)

**06. Web sign-in**

![Web sign-in](screenshots/06-web-sign-in.png)

**07. Signed in as ana, with memory scoped to ana**

![Signed in as ana, with memory scoped to ana](screenshots/07-web-signed-in-ana.png)

**08. Long-term recall in the web app**

![Long-term recall in the web app](screenshots/08-web-ana-recall.png)

**09. Ben asks about Ana and gets his own record back as "Noted"**

![Ben asks about Ana and gets his own record back as "Noted"](screenshots/09-web-ben-asks-about-ana.png)

---|---|
| [01-first-session-quiz.png](screenshots/01-first-session-quiz.png) | First invoke as `ana`, quiz started, and short-term recall |
| [02-quiz-marked-by-code.png](screenshots/02-quiz-marked-by-code.png) | "Quiz me on RAG" starting an IAM quiz; answers marked with reasons; score 2/3 |
| [03-new-session-recall.png](screenshots/03-new-session-recall.png) | New session recalls IAM conditions, says "RAG", shows an IAM question |
| [04-isolation-and-auth-tests.png](screenshots/04-isolation-and-auth-tests.png) | Ben asks about Ana; spoofed header ignored; actor IDs in the logs; 401 tests |
| [05-traces-per-session.png](screenshots/05-traces-per-session.png) | Traces listed per session |
| [06-web-sign-in.png](screenshots/06-web-sign-in.png) | Web sign-in |
| [07-web-signed-in-ana.png](screenshots/07-web-signed-in-ana.png) | Signed in as ana, memory scoped to ana |
| [08-web-ana-recall.png](screenshots/08-web-ana-recall.png) | Long-term recall in the web app |
| [09-web-ben-asks-about-ana.png](screenshots/09-web-ben-asks-about-ana.png) | Ben asks about Ana and gets his own record back as "Noted" |

---

## Problems I hit

- **CDK bootstrap failed** with "The resources [StagingBucket] already exist". An earlier clean-up had deleted the `CDKToolkit` stack, but its staging bucket is set to *Retain*, so it was left behind. **Fix:** delete the empty stack shell, empty every version of the bucket, delete the bucket, then deploy again. **Lesson:** remove the CDK setup stack and bucket together, or not at all.
- **Tracing outlives the agent.** Turning on AgentCore observability switches the account's X-Ray destination to CloudWatch Logs (Transaction Search), and that stays on after the agent is deleted. I reset it to `XRay` and removed the `aws/spans` and `/aws/application-signals/data` log groups.

---

## Clean-up

Deleted, and checked by name: the runtime, the memory, the Cognito user pool, the project stack, the web front end (CloudFront and its S3 bucket), and the runtime and tracing log groups. Tracing was reset to `XRay`. The CDK setup stack and its bucket were kept on purpose, for future AgentCore deployments.

---

## Note

Built as part of Cloudboosta's *AI-Native Cloud* programme. The agent code, question bank, web front end and system prompt were provided by Cloudboosta. They are described here rather than republished. The testing, evidence and findings are my own. The account ID and Cognito pool and client IDs have been removed. Learner actor IDs are replaced with names in the text.
