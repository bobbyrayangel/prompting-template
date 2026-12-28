---
name: "my-prompting-template"
description: "Use when the user asks for \"my prompting template\", \"my prompt template\", \"my blank template\" or \"my Claude course prompt\". Sends the saved template text word for word; does not run it."
---

# My prompting template

"My prompting template", "my prompt template" and "my blank template" all mean the same thing: the "Blank template" section. Use the "Claude course example" section only if the user asks for the Claude course prompt or for a filled-in example. The steps below apply to both.

When the user asks for the template:

1. Send the full text of the correct section below, in one code block, so that it is easy to copy.
2. Copy it word for word. Do not shorten, reword or reorder it.
3. Do not run the template. Do not start the course, do research or write an outline, unless the user asks for that.
4. Add no more than one short sentence outside the code block.

If the user asks to adapt the template to a different subject, keep the same sections and tags, and change only the content that the new subject needs.

## Claude course example

````text
Create a comprehensive, self-paced course that teaches people how to use Claude (Anthropic's AI assistant) effectively, from first use to advanced workflows.

<audience>
Self-directed adult learners who are comfortable with computers but have little or no experience with Claude. No coding background is assumed. Mark any module that requires coding as optional.
</audience>

<goal>
By the end, a learner can choose the right Claude feature for a task, write prompts that produce usable results, check outputs for errors, and build at least one repeatable workflow for their own work.
</goal>

<accuracy>
- Before writing, look up Claude's current models, features, plans, and limits in Anthropic's official documentation (support.claude.com and docs.claude.com).
- Cite the source page for every product-specific claim.
- If you cannot verify something, label it "unverified" instead of guessing.
- Note which features depend on plan, platform, or region.
</accuracy>

<scope>
Cover these topics, in an order that builds skill progressively:
1. What Claude is, what it does well, and where it fails
2. Prompting fundamentals: clear tasks, context, constraints, output format
3. Advanced prompting: examples, XML tags, step-by-step reasoning, iteration
4. Working with files, images, and long documents
5. Projects, custom instructions, and other persistent context
6. Creating and refining artifacts and documents
7. Research, web search, and verifying outputs
8. Connectors, skills, and automation
9. Claude Code and the API (optional, technical)
10. Privacy, safety, and responsible use
Add, merge, or remove topics if the current documentation justifies it, and explain each change in one line.
</scope>

<module_format>
Use this structure for every module:
- Title and estimated completion time
- 2–4 learning objectives, each stating something the learner can do
- Lesson content in plain language, with terms defined on first use
- One worked example showing a weak prompt, an improved prompt, and why the improvement works
- One hands-on exercise with success criteria
- Common mistakes and how to fix them
- A 3–5 question knowledge check with an answer key
</module_format>

<capstone>
End with a project in which the learner builds a repeatable Claude workflow for a real task of their own. Include step-by-step instructions and a grading rubric.
</capstone>

<process>
1. Research the current documentation.
2. Present a course outline listing each module's title, objectives, and time estimate, then stop and wait for my approval.
3. After approval, write one module at a time in full, pausing after each for feedback.
4. After the final module, check the whole course for consistency, repetition, and outdated claims, and list any corrections made.
</process>

<style>
Direct, practical, and concrete. Use realistic examples from varied fields such as writing, business, creative work, and research. Avoid hype, filler, and generic advice that would apply to any AI tool.
</style>
````

## Blank template

````text
<main goal>
[CHOOSE ONE: Write, Build, or Plan] [WHAT YOU WANT] for [PURPOSE].
</main goal>

<context>
[BACKGROUND FACTS THAT CLAUDE NEEDS]. I already have [FILES, NOTES, OR FINISHED WORK].
</context>

<audience>
[WHO THE PROMPT USERS ARE]. They already know [WHAT THEY KNOW]. They do not know [WHAT THEY DO NOT KNOW].
</audience>

<success_criteria>
The result is good when:
- [CHECK 1]
- [CHECK 2]
- [CHECK 3]
</success_criteria>

<accuracy>
- Before writing, look up current facts about [SUBJECT] in [TRUSTED SOURCES].
- Cite the source page for every claim about [FACTS THAT CAN CHANGE].
- If you cannot verify something, label it "unverified" instead of guessing.
- Note which facts depend on [PLACE, VERSION, PRICE, OR DATE].
</accuracy>

<scope>
Include:
1. [PART 1]
2. [PART 2]
3. [PART 3]
Do not include: [WHAT TO LEAVE OUT].
</scope>

<constraints>
- Length or size: [LIMIT]
- Budget or deadline: [LIMIT]
- Must use: [TOOLS, WORDS, OR MATERIALS]
- Must avoid: [THINGS TO AVOID]
</constraints>

<output_format>
Give me the result as [DOCUMENT, TABLE, LIST, CODE, EMAIL, OR OTHER]. Use this order: [SECTIONS IN ORDER].
</output_format>

<example>
[PASTE AN EXAMPLE OF A GOOD RESULT, OR DELETE THIS SECTION]
</example>

<skills>
Bring in or reference installed applicable skills. Before you make the outline, check your list of installed skills and load each one that fits this task. Tell me which skills you used. If no skill fits, say so and continue.
</skills>

<process>
1. If important information is missing, ask me before you start.
2. Research the sources if the task needs facts.
3. Present a short outline, then stop and wait for my approval.
4. After approval, do the full task.
5. Check the result against the success criteria, correct any errors, and list the corrections.
</process>

<LLM judge>
Use a separate Claude Sonnet 5.6 subagent as the judge. Give it this full prompt and the work to check. The judge must not do the task itself.
1. Plan check: before you show me the outline, have the judge compare it with the main goal, scope, and constraints.
2. Completion check: before you give me the final result, have the judge mark each success criterion PASS or FAIL, with a reason.
Correct each FAIL, then have the judge check again, no more than 2 times. Show me the final PASS or FAIL list and any item that still fails.
If you cannot start a Sonnet 5.6 subagent, tell me, do the same checks yourself, and label them "self-check".
</LLM judge>

<style>
[TONE, FOR EXAMPLE: direct, practical, and concrete]. Use realistic examples from [FIELDS OR SITUATIONS]. Avoid hype, filler, and generic advice.
</style>
````