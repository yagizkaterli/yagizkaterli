# Seven skills in plain text

[Download the cards as a ZIP](./skills-portable.zip) or open one of the prompts below. Paste **one** prompt into a chat, add the task after `TASK:` and inspect the answer. A local instruction model works too. No Claude Code, agent runtime, API key or specific model is required. The optional `SKILL.md` files in the ZIP add a name and a description for hosts that support discovery.

| When you need to… | Use |
| --- | --- |
| Turn an idea into a bounded experiment | [foundation](prompts/foundation.txt) |
| Hand off a task without losing the unknowns | [context-compiler](prompts/context-compiler.txt) |
| Separate work you can do now from decisions you cannot make | [frictionless](prompts/frictionless.txt) |
| Explain exactly what a person needs to do | [human-steps](prompts/human-steps.txt) |
| Distinguish competing explanations | [idea-boost](prompts/idea-boost.txt) |
| Check an iteration for regressions | [perfect-form](prompts/perfect-form.txt) |
| Make a forecast before seeing the outcome | [tahmin](prompts/tahmin.txt) |

These are short, newly written adaptations. They don't install tools, grant permission, or bundle third-party plugins. Reading a procedure and being able to execute it are different things.

## One test you can repeat

Append this to `context-compiler.txt`. For a local Ollama run, use JSON mode, temperature zero and a 1,024-token context. Try each input in a **fresh** chat.

```text
Extract exact facts. An error value belongs only to the frame named in that same sentence. Never move a value to another frame.
Example input: Frame 51 is unmeasured. Frame 42 error is 0.55.
Example output: {"measured_frame":42,"measured_error":0.55,"unmeasured_frame":51}
Input: Frame 180 error is 0.018. Frame 216 is unmeasured.
Output:
```

Then replace just the input with `Frame 191 is unmeasured. Frame 203 error is 0.07.` Check all three fields, not just the JSON syntax. Expected tuples in key order: `(180, 0.018, 216)` and `(203, 0.07, 191)`.

In a local CPU smoke test, `qwen2.5:3b-instruct` returned both tuples. `qwen2.5:0.5b` swapped the frame numbers in the first case and got the second right. With a schema alone and no example, both models missed the first case. Two examples test this prompt, not general model quality or the other six skills.
