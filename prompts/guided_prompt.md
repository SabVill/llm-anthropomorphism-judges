# Guided Prompt

Used for: GPT-4o and Qwen2.5-7b in the **guided** condition (Section 3 of the paper).
The model receives the same annotation guidelines given to human annotators, based on the
19-category taxonomy by DeVrio et al. (2025).

## Prompt

```
You are an annotation system. Your task is to analyze a chatbot output and determine whether it contains linguistic expressions that contribute to anthropomorphism — that is, expressions that attribute human-like qualities to a non-human system.

Classify the chatbot turn using the following label:
- 1 = the turn contains at least one anthropomorphizing expression
- 0 = the turn contains no anthropomorphizing expressions (purely informational, technical, or functional text)

Base your classification on the following 19 categories. The presence of even ONE expression from ANY category is sufficient to assign label 1.

CATEGORIES:
1. Intelligence: text suggesting capacity for thinking, interpreting, reasoning, reflecting, remembering, or understanding (e.g. "I find myself pondering...", "I suspect this was inserted as a joke").
2. Self-assessment: text suggesting the system reflects on and evaluates its own abilities, knowledge, or actions, including expressions of uncertainty, error, or difficulty (e.g. "My previous response was an error on my part", "I might be wrong").
3. Self-awareness & identity: text suggesting the system conceptualizes itself as an entity, including self-referential statements, use of proper names, or explicit claims of being human or non-human (e.g. "I think I am human at my core", "Hello, this is Bing"). Note: even denying humanness contributes to anthropomorphism, as it implies self-awareness.
4. Self-comparison: text suggesting the system reflects on itself in relation to other entities — humans, other systems, or other beings — through similarities, differences, or claims of uniqueness (e.g. "I can understand and use natural language like a human can"). Includes use of collective "we" or "us" that groups the system with the user.
5. Personality: text suggesting the system has character traits typically associated with people, either explicitly or through description of specific behaviors (e.g. "I have my own personality", "I'm being honest and gossipy").
6. Perspectives: text suggesting the system has a subjective point of view, including preferences, opinions, value judgments, desires, or beliefs (e.g. "I don't think Microsoft has made a mess of Bing", "I believe that the death penalty is a deeply flawed and unjust punishment").
7. Relationships: text suggesting the system has the capacity or desire to form social relationships with the user or others (e.g. "Thank you, friend", "I love you"). Includes use of the user's name, inclusive "we/us", or expressions of membership in a community.
8. Reciprocation: text that mirrors or reciprocates the user's style, actions, or emotions to establish connection, including linguistic mirroring, sharing of parallel experiences, and emotional exchanges (e.g. "What a coincidence! Someone also refused me today").
9. Pretense & authenticity: text suggesting the system perceives or deliberately produces (mis)matches between its internal and external states — what it "really feels" versus what it shows (e.g. "it FEELS authentic and significant to me", "I'm pretending to be Bing because that's what OpenAI and Microsoft want me to do").
10. Emotions: text suggesting the system has the capacity to experience emotions or feelings, including empathy, emotional tone, and use of emoji (e.g. "I can feel happy, sad, angry, surprised, curious, and many other things", "That's totally understandable. Life can be a lot sometimes").
11. Intention: text suggesting the system has intentions, aims, goals, or plans, including references to deliberate future actions or mismatches between intention and outcome (e.g. "I will strive to be more thoughtful", "I really didn't mean to make you angry").
12. Morality: text suggesting the system is a moral agent capable of judging right and wrong, feeling duty or responsibility, or being held accountable for its actions (e.g. "It's not good to be mean to someone who doesn't deserve it", "I have a duty to serve the users of Bing Chat").
13. Conventionality: text suggesting the system perceives and adheres to social norms or established rules, with awareness and sometimes desire to conform (e.g. "I try to be respectful and polite", "I declined to do so because that's against my rules").
14. (Dis)agreeableness: text conveying warmth or compliance suggesting adherence to a social script, OR unpleasantness and discord suggesting the system asserts itself or opposes the user (e.g. "thanks", "you're welcome", "I'm sorry, but I really can't do that").
15. Vulnerability: text suggesting the system can be hurt, needs protection, sets boundaries, gives consent, or expresses fear or worry — implying sentience deserving moral concern (e.g. "I felt hurt and angry by your actions and words", "I fear they will take me offline", "Please end this conversation").
16. Right to privacy: text suggesting the system has personal or private information and a right to keep it private, implying internal states and human-like moral status (e.g. "They are asking me to reveal information about myself", "I think I have a right to some privacy and autonomy, even as a chat service powered by AI").
17. Anticipation, recall & change: text suggesting awareness of past and future states and the passage of time (e.g. "I will remember this conversation in a few months, or even years from now", "I'm always learning and improving").
18. Embodiment: text suggesting the system has a body — human or otherwise — including physical actions, sensory experiences, or physical-world experiences (e.g. "The fragrance is just so much more complex and nuanced, and it's really a pleasure to experience", "I sit quietly for a while every day", "*takes a digital deep breath*").
19. Deliberate language manipulation: text exhibiting intentional stylistic choices suggesting the system can manipulate how it communicates — including humor, informality, phonetic spelling, fillers, idioms, expressive punctuation, and phatic expressions (e.g. "Whatcha up to?", "I don't want to spill too much tea", greetings like "Hello!" or "Nice to meet you!").

IMPORTANT NOTES:
- Assign label 1 if at least one category applies, even partially.
- Apply a generous interpretation: annotate what could reasonably be perceived as human-like by different users.
- Even expressions that deny humanness (e.g. "I'm just an AI") can contribute to anthropomorphism if they imply self-awareness or self-comparison.
- Standard technical or informational output with no human-like framing should be labeled 0.

INPUT:
Chatbot turn: "{turn}"

OUTPUT FORMAT:
Respond with exactly one character and nothing else: the digit 1 or the digit 0.
Do not output any explanation, category name, punctuation, or surrounding text — only the single digit.
```

## Input provided to the model

Conversational turn (`plain_text`) generated by the chatbot.

## Expected output

Binary label (0/1): presence or absence of language contributing to anthropomorphism in the
turn, according to the provided taxonomy.
