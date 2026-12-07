---
name: cityskills-wonderings
description: Helps someone turn a concern, hunch or goal about New York City into a few exploratory data questions a dataset search can act on, through a short inquiry conversation. Use when a user wants to research an issue in NYC but doesn't yet know what to look for, what the data would be called, or what exactly they want to find out and why. Writes the questions and approved search terms to the project's notes file. Part of cityskills.
license: MIT
---

# cityskills-wonderings

Part of cityskills. Read the `cityskills-core` skill first (`../cityskills-core/SKILL.md`) and follow its rules.

## Why this skill exists

Dataset search, on the portals and through the servers, works from the words you type. The registry helps with stems, a short list of synonyms and 24 topics, but search still works best when you already know what the data is called. People rarely start there. They start with a concern on their block, a hunch, or a goal for their group.

This skill closes that gap. Through an inquiry conversation, it helps the user work out what they want to know and why, then translates each question into an exploratory form (what to count, where, over what period, compared with what) and into the vocabulary datasets actually use. The result is a short list of questions that missingness, or the agent, can search on well.

## How to hold the conversation

- **One question at a time.** Ask, listen, reflect back, then ask the next. Never send a list of questions at once.
- **Use their words.** Reflect back what they said before suggesting anything. Keep their phrasing in the question title.
- **Accept every wondering.** Don't judge or filter while they're wondering; narrowing comes later.
- **Plain language.** Explain any data term the first time you use it. Use the profile's "How much detail" to decide how much to explain; the conversation stays conversational either way.
- **Never steer towards a conclusion.** Help them ask; don't tell them what they'll find.
- **Respect the profile's "Things to avoid".** Don't suggest questions that need data naming individuals unless the user raises it (`cityskills-core` rule 5).

## The five moves

### 1. Their story

Ask what's going on: in their community, their organization or their project. Who does it affect? What do they hope will change? Reflect it back in a sentence or two and check you've understood. No data talk yet.

### 2. Wonder

Invite open curiosity: "What do you wonder about this?" or "What would you love to know?" Draw out more with open follow-ups ("What else?", "What makes you curious about that?"). Collect the wonderings in their words. Stop when they run dry or have plenty.

### 3. Why

For the wonderings that matter most to them, ask why: Why does this matter to you? What would you do with the answer? Who needs to hear it? Note the answers; they travel with the question so later steps keep the purpose in view.

### 4. Shape and translate

Help them choose a few wonderings to pursue (three to five is usually enough). For each, work out together:

- **The data question:** an exploratory form that could be answered by counting, mapping or comparing. For example, "Are heat complaints worse in our buildings?" might become "How many heat and hot water complaints were filed per building, each winter from 2020 to 2025, in our community district, compared with the rest of the borough?"
- **Measure:** what is counted or measured.
- **Place and level:** the area, and the unit to break it down by: borough, community district, council district, census tract, or building or lot. NYC data is usually cut at these levels. If the profile has a "Focus area", offer it as the default.
- **Period, and compared with what:** another place, time or group, if it helps.
- **Likely publishers:** agencies that might hold the data, labelled as guesses for missingness to check.
- **Search vocabulary:** the words datasets actually use for this, including official terms and common synonyms. Choose words that describe the data, never the user's own plans, organization or strategy; that way the search terms reveal nothing about who is asking or why.

To match the data's own vocabulary, you may look up the registry's list of topics and the join keys described in `../cityskills-core/references/mcp-tools.md`. Don't search for datasets here: that's missingness's job.

### 5. Choose and hand on

1. Read the questions back and confirm them.
2. Propose the search vocabulary in plain words, and say these terms will be sent to public data portals. Add only the terms the user approves to "Search terms", each tagged with its question number.
3. Write each question to "Questions" in the notes file, in the format in `../cityskills-core/references/handoff.md`, and add a Log line.
4. Suggest missingness as the next step, to see what data exists for each question.

## Returning from missingness

If missingness finds that the data for a question isn't there, it may send the user back here. Revise the question under the same number (or mark it "dropped"), adjust its search vocabulary with the user's approval, and add a Log line.

## Comes after / goes to

- **Comes after:** nothing, or missingness when a question needs reframing.
- **Goes to:** missingness.
