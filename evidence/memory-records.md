# Long-term memory records

These were exported with `aws bedrock-agentcore list-memory-records` just before clean-up, on 10 Dec 2026. Each learner's records are stored under `/users/<actorId>/facts` and `/users/<actorId>/preferences`. The actor ID is the `sub` claim from that learner's Cognito token. The real IDs are replaced with `ana` and `ben` below. Apart from that, the text is exactly what the memory strategies extracted.

## ana

**/users/ana/facts** (semantic strategy)

1. The user found IAM policy conditions really confusing.
2. The user found RAG with Knowledge Bases easy.
3. The user studied IAM roles on 2026-12-10 and found IAM roles and trust policies hard, especially trust policies, which were confusing.
4. The user studied IAM policies and RAG with Knowledge Bases on 2026-12-10, took a quiz on IAM policies that day and scored 2 out of 3, later retook the IAM policies quiz that same day and scored 3 out of 3, and asked to be quizzed on RAG.

**/users/ana/preferences** (user preference strategy)

No records.

## ben

**/users/ben/facts** (semantic strategy)

1. The user found contextual grounding checks hard.
2. The user prefers very short explanations from the assistant, especially when the assistant explains concepts during a study session.
3. The user studied Bedrock Guardrails on 2026-12-10 and scored 3/3 on a Bedrock Guardrails quiz that day.

**/users/ben/preferences** (user preference strategy)

```json
{"context":"When the assistant explains concepts during a study session","preference":"Wants explanations to be very short","categories":["communication style","explanations","study sessions"]}
```

## What these show

- **Each learner's records are separate.** None of Ben's records mention Ana's topics, and none of Ana's mention Ben's.
- **Ana record 1 was never updated.** It still says IAM conditions were "really confusing", even though record 4 shows a 3/3 retake.
- **Ben's "short explanations" preference is stored twice:** once as a fact and once as a preference. Both strategies extracted it from the same message.
- **Ana record 4 says she "retook the IAM policies quiz".** The retake came after she said *trust policies* were hard. The code matched "IAM roles" to the IAM policies question bank, so trust policies were never actually quizzed.
