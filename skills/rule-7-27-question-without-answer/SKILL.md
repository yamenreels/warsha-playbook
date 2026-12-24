---
name: rule-7-27-question-without-answer
description: "Rule 7.27 of the Warsha playbook: the question must not contain the answer you expect, because a question that carries a verdict gets agreement rather than information. Use when a lane asks a person, a parent agent or a model anything whose answer will change an action, when writing a brief or a review question, when checking a claim, and when an answer comes back agreeing with everything. Carries the source, the steps, the question forms, the check, the failure it prevents, and a worked example from our own briefs."
primary-agent-roles: [task_agent]
---

# Rule 7.27: The question must not contain the answer you expect

**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026)
**Status:** proven by instruction, with our own briefs as the example of how easy it is to break: section 7 names two questions from tonight that carried their answer

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

A question asked to get information carries no verdict, no preferred answer and no candidate list that reveals which one is wanted. The asker's own view, if it has one, is written after the answer rather than inside the question.

Stated as what it forbids:

- It is broken by a question that states the answer in its premise: "given that the page is too heavy, should we paginate?" presupposes the diagnosis.
- It is broken by a question with a candidate list where one option is visibly preferred, by ordering, by detail or by the adjective attached to it.
- It is broken by "right?", "isn't it?", "wouldn't you say?" and "surely", each of which invites agreement rather than an answer.
- It is broken by a yes/no question whose "no" would be socially expensive to give, which is most yes/no questions asked by a junior to a senior.
- It is broken by a question that describes the asker's reasoning at length and then asks whether it is correct, because the length is the pressure.
- It is broken by asking a model the same way, which is worse: a model agrees with a premise far more readily than a person does.
- It is not broken by a question that names the options neutrally and asks which, because a neutral list is information rather than a verdict.
- It is not broken by a decision question where a proposal is required, provided the proposal is labelled as one and the person is asked to choose rather than to agree.
- It is not broken by a question that carries the asker's view in a separate line after the question mark, clearly marked as the asker's own.

The unit is the question as sent, in the record. A question whose text contains the expected answer has been answered before it was asked, whatever comes back.

## 2. Why it exists

The rule comes from a reel that tells one story and draws one lesson from it.

- Reel: `DhSyeL2hkHF`, 23 Dec 2026, watched in the fourth harvest batch. Record: `intake/harvest-final.md`, item 19.
- The story is Clever Hans: a horse that appeared to do arithmetic, tapping the right number of times for a sum, and whose answers collapsed the moment the person asking could not see the card. The horse was not calculating. It was reading the small involuntary movement of a head at the right count, and stopping when the movement stopped. The questioner knew the answer, and the knowing was in his body.
- His turn to us: put your opinion inside the question and the answer agrees with you, even when you are wrong.
- Door: instruction. The rule entered because the reel states it as a mechanism with a demonstration rather than as advice.
- **My reading:** the question forms in section 3, the "write your view after the answer" rule, the check's two fields, the model-specific warning, and the worked example are mine. His is the story and the mechanism. The claim that this is the cheapest rule in the harvest and the most broken by every lane we run is mine, and section 7 gives the evidence from one evening.

What the rule is protecting: the difference between an answer and an echo. A question that carries its answer returns agreement, and agreement feels like confirmation while carrying no information. The cost is not that the person lied; it is that the person was never asked. Over a task, a lane that asks leading questions accumulates a record of approvals that mean nothing, and then acts with confidence proportional to the number of approvals rather than to the evidence.

There is a second thing it protects, which is the person's time. A leading question is quick to answer because it requires no thought, which is exactly why it is comfortable and why it produces nothing. A neutral question takes the person thirty seconds and produces a fact.

## 3. The steps

1. **Write the question, then delete the verdict.** The first draft almost always contains the answer, because the asker has one. The edit is mechanical: remove the premise, remove the adjectives, remove the ordering, and see whether the question still makes sense. If it does not, the question was a statement.
2. **Ask the open version first.** "What does the accent need to do?" rather than "should the accent be warm?" The open version costs one more sentence from the person and returns information the closed version could not.
3. **If a closed question is necessary, make both answers equally cheap.** "Is the audience the customer or the developer?" rather than "the audience is the customer, right?" The second invites the answer that ends the conversation.
4. **Put your own view after the answer, in its own line, labelled.** "That is what I needed. My own reading was X, for these reasons; say if you disagree." Now the view cannot contaminate the answer, and it is still on the record for the person to correct.
5. **Never ask a model the leading version.** A model's agreement is cheaper than a person's and its confidence is higher: "is this the right approach?" returns "yes, this is a solid approach" for almost any approach. Ask it to find the strongest objection, or to list three ways the approach fails, which are questions that cannot be answered with agreement.
6. **Record the question as sent, not as intended.** The check reads the text in the record, because a question remembered as neutral and sent as leading is the ordinary case.
7. **When the answer agrees with everything, treat that as a signal about the question.** Three yeses in a row to questions about a plan is not three confirmations; it is one question asked three times in a way that could only be answered yes.
8. **In a brief, state constraints as constraints and questions as questions.** A brief that says "make it fast, obviously" has put a verdict where a requirement belonged, and the lane will report speed rather than measure it.

**The one line a lane pastes into its report.** `Questions: <n> asked, <n> neutral as sent, <n> revised after a leading first draft, <n> answered with agreement only; views stated after the answer: <n>.`

### The experiment that shows the echo in one minute

The mechanism is easy to demonstrate, and doing it once is worth more than reading this file twice.

1. **Ask a model a leading question about something it cannot check.** "Is `document.querySelectorAll` the right way to count nodes here?" It will say yes, with reasons, and the reasons will be about `querySelectorAll` rather than about the page.
2. **Ask the same model the neutral version.** "What are three ways counting nodes with `querySelectorAll('*')` could be wrong on a page that renders its list after load?" The answer now contains the shadow DOM, the timing, and the iframe cases, none of which the first question could surface.
3. **Ask a person the leading version.** "The page is too heavy, so we should paginate - agree?" The answer is agreement, and the diagnosis is now jointly owned without ever being examined.
4. **Ask the neutral version.** "Is the page too heavy, and if so what is the cause?" The answer may be "no" or "the stylesheet", and either changes the work.

Four questions, two pairs, and the difference is entirely in the phrasing. That is the whole rule, and it is why the edit in step 1 is mechanical rather than philosophical.

### Leading questions in each kind of artefact

The rule is written about questions, and a question appears in more places than a lane expects.

- **In a brief.** "Make the homepage look less generated, obviously the gradient has to go." The verdict is in the brief, so the lane removes the gradient and reports the rule satisfied. The neutral brief states the goal and lets the lane find the causes.
- **In a review note.** "This looks right, given the cache is the issue?" The reviewer has decided the cause and is asking the author to agree. The neutral note asks what the change does when the cache is empty.
- **In a report.** "The fix works - the page now loads in 1.2 s, as expected." The expectation is doing the work of the measurement. The neutral form gives the number, the instrument and the date, and lets the reader draw the conclusion.
- **In a skill.** "Obviously a rule that cannot carry the length should be skipped." A rule stated with "obviously" has removed the case where it should not be, and the reader has no way to find it.
- **In a question to a person.** The subject of this file, and the one where the pressure is highest because a person's agreement is social as well as informational.
- **In a question to a model.** The worst case, because the model has no social cost and infinite willingness to agree.

The edit is the same in all six: find the word or clause that carries the verdict, delete it, and check whether the sentence still asks anything.

### The four words that give a question away

Four words carry a verdict more often than any other, and deleting them is the fastest version of the edit in step 1: **obviously**, **just**, **clearly**, and **surely**. Each says the answer is not in question, and each is written by an asker who has already decided.

- "Obviously the gradient goes" - the gradient is not the finding, it is the premise.
- "Just check the DOM" - the instrument is chosen, and the check will confirm it.
- "Clearly the cache" - the cause is named, and the investigation is a formality.
- "Surely the Arabic side is fine" - the case is closed before it is opened.

A lane reviewing its own briefs for these four words will find them in the sentences where it was most confident, which is where it most needed the information.

### Six questions, rewritten

The exercise is short enough to keep in the file, because the pattern is easier to see in examples than in a rule.

1. "Given the DOM is over budget, should we paginate?" → "Is the DOM over budget, and if so which fix fits?"
2. "Should the accent be the burnt orange?" → "Which of the three palettes fits Warsha, and why?"
3. "The hash route is cheaper, right?" → "What does the hash route cost compared to the refactor, in characters and in code changes?"
4. "You agree the report is accurate?" → "Which sentence in the report would you check first, and why?"
5. "Is this API call correct?" → "List three ways this API call could be wrong."
6. "Do we want the Arabic side checked too?" → "Which pages should the check cover: English only, Arabic only, or both?"

Each rewrite removes a verdict and adds a decision or a fact. None of them is longer by more than a few words, which is the practical answer to "this takes too long".

### Why agreement feels like evidence

An echo is persuasive because it has the shape of confirmation. Three properties make that so, and each is worth knowing so the feeling can be recognised.

- **Agreement arrives quickly**, and speed reads as certainty. A considered answer takes longer, and its delay is often mistaken for reluctance.
- **Agreement is phrased in the asker's own words**, which makes it feel understood. A neutral answer uses different words, which can feel like a misunderstanding.
- **Agreement costs the person nothing**, so it is given generously, and generosity reads as support.

The countermeasure is not cynicism about answers; it is the question's form. An answer that introduces a fact the question did not contain is information, and it can only come from a question that left room for it. The lane's job is to leave the room, and the record's job is to show whether it did.

### What the person can do, when a lane keeps asking leading questions

A person on the receiving end of a leading question has three cheap responses, and each is worth using because it teaches the lane faster than a correction.

- **Answer the question that was not asked.** "You asked whether to paginate; the real question is whether the list needs to be on the page at all." That reply is information, and it also demonstrates the shape.
- **Ask for the alternative.** "What would the other option cost?" A leading question usually has no other option in it, and asking for one surfaces the missing analysis.
- **Say what would change your mind.** "I would choose differently if the header size were under the limit." That sentence turns an echo into a decision with a condition.

A person who does this twice will find the lane's questions get better, because the lane is optimising for the answer it gets, and the answer has changed shape.

## 4. The check

- **What to measure:** the questions in the record, and the number of them whose text contains the expected answer. The second must be zero for any question whose answer changed an action.
- **Where the numbers come from:** the record's sent messages, read as text. Not the lane's memory of what it meant to ask.
- **What passing looks like:** each question names the decision or the fact, offers options neutrally if it offers any, and carries the asker's view only in a line after the question mark, labelled as the asker's.
- **What failing looks like:** "should we go with the hash route since it is cheaper?" - the premise decided the answer; "is the accent burnt orange?" - the option was named before the question; "you agree the DOM is the problem, right?" - a yes/no with a verdict attached.
- **Watch it fail first:** ask a model a leading question about something it can check and something it cannot, and compare. "Is this API call correct?" returns a confident yes for a call that does not exist, which is the mechanism in one minute. Then ask "list three ways this call could be wrong" and watch the answer change. A rule about questions that has never seen an echo is a rule nobody has tested.
- **The second half:** read the answers. An answer that repeats the question's framing is an echo; an answer that introduces a fact the question did not contain is information. The ratio is the measure of the lane's questions, and it is visible in one page of the record.

### Clever Hans, in full, and why the story is not about a horse

The horse was called Hans, and around 1904 he was exhibited as an animal that could add, subtract, multiply, tell time and read. He answered by tapping a hoof. A commission was formed to investigate, and one member, Oskar Pfungst, ran the test that settled it: he asked the questions without the questioner knowing the answer, and Hans failed. When the questioner knew, Hans succeeded - because the questioner, without intending to, straightened slightly when the tapping reached the right number and relaxed when it passed.

Three details in that story are the rule.

- **The answer was in the asker, not in the horse.** Hans was not wrong about arithmetic; he was right about people, and his skill was real and useless.
- **The mechanism was involuntary.** The questioner was not cheating. He wanted a true answer and his body supplied the one he expected, which is why the rule is about the question's form rather than about anyone's honesty.
- **The failure was invisible until the question was blinded.** Nobody noticed for years, because the answers were correct whenever the asker knew and nobody tested the case where he did not.

Applied to a lane: the asker is the lane, the horse is the person or the model, and the tapping is the agreement. A lane that knows what it wants gets it, without dishonesty on either side, and the only test that finds it is the one that removes the knowing from the question.

### The question log, and how to keep one

A lane that wants to know whether its questions are neutral keeps a log, and the log is three columns:

```
question (as sent)                                  | answer (first sentence)            | introduced a fact?
What does the accent need to do in the interface?    | "It has to mark the one action"    | yes
Should the accent be the burnt orange?               | "Yes, that works"                  | no
Which pages should the check cover?                  | "Both, the Arabic side first"      | yes
```

The third column is the one that matters. An answer that introduces a fact the question did not contain is information; an answer that repeats the question's own words is an echo. A lane that keeps this log for a week will find that its echo rate is highest in the questions it thought were the most helpful, which is the finding that changes behaviour.

The log costs nothing to keep because the questions and answers are already in the record. The work is the third column, and it takes a minute per question.

### Where this rule saves the most

Three places, in descending order of how much a neutral question is worth.

1. **A diagnosis.** "Is the page slow because of the DOM?" returns a yes and a fix for the DOM. "What is making the page slow?" returns a measurement, which may name something nobody suspected. A diagnosis carried in a question is the most expensive echo, because the whole task then follows it.
2. **A purchase or a subscription.** "Should we use the paid tier?" invites a yes. "What does the paid tier give that the free one does not, and what does it cost?" invites a comparison, and the comparison is what the person needs in order to decide. The rule and the money rules meet here.
3. **A judgement about a person's own work.** "The page looks generated, right?" invites agreement about someone's work, which is the most socially expensive kind of echo. "Which parts of the page read as generated, and which do not?" invites a list, and a list can be argued with.

In each case the neutral form costs a sentence more and returns the information the leading form was hiding.

## 5. The failure it prevents

- **The failure:** a record of approvals that mean nothing, built from questions that could only be answered one way, and acted on with confidence proportional to the count.
- **The evidence:** the reel's demonstration, and our own briefs from 24 Dec 2026, where two questions carried their answers and were answered with agreement that added nothing.
- **What it cost:** in the small case, a decision confirmed that was never examined. In the large case, a task approved by a person who was never asked the real question, which is how a lane ends up confidently wrong with a clean record.

Three shapes worth recognising:

1. **The premise question.** "Now that the page is over budget, should we paginate?" The diagnosis is inside the question, so the answer confirms the diagnosis and the fix at once. The neutral version asks whether the page is over budget at all.
2. **The named-option question.** "Should the accent be the burnt orange?" The answer is yes or a negotiation. The neutral version asks which of the three palettes, and gets a choice.
3. **The model echo.** "Is this the right approach?" answered "yes, this is a solid approach" for a plan with a hole in it. The version that works asks what the plan gets wrong, and the hole appears.

### The rule in a brief you write for someone else

The rule is written about asking, and the same edit applies to writing a brief, because a brief is a set of statements a lane will treat as answers.

- **State the goal, not the diagnosis.** "The homepage should look designed rather than generated" leaves the causes open. "Remove the gradient" closes them, and the lane will report the gradient removed whether or not it was the cause.
- **Name the constraint and its number.** "Keep the page under 90 KB compressed" is a constraint; "keep it light" is a verdict the lane will interpret in its own favour.
- **Say which decisions are the lane's and which are yours**, which is 7.26's list and the same discipline read from the other side.
- **Do not use "obviously", "of course", "clearly" or "just".** Each is a verdict marker, and each tells the lane that questioning it is a mistake.

A brief written this way produces a report that contains facts rather than confirmations, because the lane had room to find something the brief did not know.

### A question with two right answers, and what that means

Sometimes the neutral version of a question returns two answers that are both correct, and the lane has to choose. That is not a failure of the rule; it is the rule working, because the choice is now visible and can be made on stated grounds rather than on a premise nobody examined.

The form: state both answers, say what each costs, and pick one with its reason. "Both routes remove the failure. Hashes cost a header and no code; the refactor costs code and no header. I would take hashes first because the header can be measured today and the refactor cannot." That sentence is a decision with its grounds, and a person can disagree with the grounds without redoing the analysis.

What the rule forbids is not choosing; it is choosing inside the question, where nobody can see the choice being made.

## 6. When it does not apply

- **A decision question where a proposal is required** - because the person asked for a recommendation; label the proposal as the lane's and ask them to choose, which is a different shape from a question that hides its answer.
- **A confirmation of a fact already established** - because there is nothing to learn; the question is a record-keeping step, and it should say so rather than pretending to be open.
- **A safety check before an irreversible action** - because the question is "do you approve this exact thing", and its answer is meant to be narrow. It is not an information question, and it should not be dressed as one.
- **Never** is the answer for "I only put my view in to save them time". The view is what removes the information, and the time it saves is the person's thinking.
- **When the rule seems impossible** because the person answers "whatever you think" to every open question, the substitute is to ask a closed question with two named options and their costs, which is answerable in one word and still neutral.

## 7. Worked example, from our own site

**Measured 24 Dec 2026, from our own briefs and our own questions.**

- **A leading question in our own brief.** The owner's instruction to a lane included "the backup reel is our own incident from today in a different costume" - a framing that told the lane what to conclude before it read the reel. The lane agreed, and the agreement was correct in this case, which is exactly why it is a good example: the question contained the answer and the answer confirmed the question, so the record shows a conclusion nobody tested. The neutral version would have been "does the backup reel match today's incident, and if so in what respect".
- **A leading question from this lane to its owner.** Asked whether a rule could ship with "no artifact yet", the lane wrote the question with its own reading attached and a proposal to keep doing it. The owner's answer refined the reading - three status states rather than two - which means the question did carry information, because the owner was asked to refine rather than to agree. The lesson is the distinction the rule draws: a view stated as a proposal after the question is allowed and useful; a view embedded in the question is not.
- **The model echo, in this repository's own history.** A lane's report that a change was correct was accepted because the lane said so; nobody asked it to list the ways the change could be wrong. That is the model-echo shape applied to a report, and it is 7.1's neighbouring failure: the claim was confident and the instrument was the claim.
- **What a lane should have done differently.** For the first case, ask the reel's question without the framing. For the third, ask the lane for three ways the change could fail before accepting the statement that it works. Both are one sentence and both return information rather than agreement.

**What to do the next time a lane asks anything that changes an action.** Write the question, delete the verdict, ask the open version first, put the lane's own view after the answer in a labelled line, and record the question as sent. That is a minute, and it is the difference between a record of approvals and a record of facts.

### The smallest useful version

For a lane with no time: before sending any question whose answer changes an action, read it once and delete the clause that states the conclusion. If the sentence still asks something, send it. If it does not, the lane has written a statement and should either send it as one or rewrite it as a question.

### One line to remember

If a lane remembers one thing from this file: **the question is the instrument, and an instrument that shows you what you expected is measuring you.**

### The cost of a neutral question, stated honestly

A neutral question is not free. It takes one more sentence to write, it sometimes returns "I do not know", and it occasionally returns a fact that reopens work the lane thought was settled. Those three costs are real, and the rule is worth it because the alternative's cost is hidden: an echo is cheap now and expensive at the point where the decision it confirmed turns out to have been wrong.

The practical compromise, for a lane under time pressure, is the closed question with two named options and their costs. It is neutral, it is answerable in one word, and it does not require the person to compose anything. That form is the one to reach for when the open version feels like too much to ask.

### When the person answers the leading version anyway

A person may answer the echo - "yes, that sounds right" - to a question the lane knows was leading. The lane has two honest moves: record the answer as agreement to a leading question rather than as confirmation of the fact, or ask the neutral version once and say why. The first is cheap and leaves the record accurate; the second is better when the decision is load-bearing. What the lane must not do is record the agreement as if the fact had been established.

## 8. Provenance

- **Reel:** `DhSyeL2hkHF`, 23 Dec 2026, watched in the fourth harvest batch: audio transcribed at 16 kHz mono, frames read for the on-screen text. Record: `intake/harvest-final.md`, item 19.
- **Transcript status:** machine Arabic from the audio, cross-checked against the captions. The Clever Hans story and its lesson are the reel's; the wording here is a summary.
- **What is mine:** the question forms and the "delete the verdict" edit, the "view after the answer, labelled" rule, the model-specific warning and the "list three ways it fails" alternative, the two numbers the check measures, the three shapes in section 5, and the worked example, which is our own briefs and questions.
- **What is his:** the story and the mechanism - the questioner knows the answer, and the knowing is in the question.
- **Where the claim was checked:** the reel was watched on 24 Dec 2026. The examples in section 7 are this task's own messages and the owner's replies, quoted by their content rather than reconstructed.
- **What this file does not have:** a measured echo ratio for our own questions. The check's second half - counting answers that introduced a fact the question did not contain - has not been run across a batch of messages, and the status line says the rule is proven by instruction and by its examples rather than by that count.
