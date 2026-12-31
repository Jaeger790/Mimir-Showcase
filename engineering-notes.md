# From a tool request to a verifiable result

[Back to Mimir](README.md) · [Try a file task](field-test/README.md)

These notes summarize two checks from the **0.9.17 development build** on Linux. Scripted responses selected the actions so the same steps could be repeated. The desktop performed real file operations, launched real processes and collected the results.

## 1. Can a fresh chat create a file?

I started with a symptom. Asking for a script sometimes led to a refusal, even though I had seen Mimir work with files before. A good first question was whether the application had offered the model any way to save a file.

In 16 earlier request captures, a plain request and one mentioning the workspace received identical tools under matching permissions. A fresh chat offered neither request the file tools it needed. This isolated a problem in the application. It left open why the model chose any particular reply.

I changed the starting state. A fresh interactive chat now shows a default folder, the tools available for that turn and a way to switch off access. Selecting a different project brings up that project’s own permissions.

### How I checked the change

| Variable | Conditions |
| --- | --- |
| Request wording | Plain language, explicit workspace reference, or a typo |
| Context | 4,096 tokens with 1,024 reserved for the reply, or 8,192 with automatic reply sizing |
| Web access setting | On or off |

Each of the **12 combinations** had to pass three checks. The desktop had to offer the file tool, match the write result to the original request and pass an independent read of the file on disk. **All 12 passed.** The exercise used no network calls.

This verifies that Mimir provided a usable path to completion in those cases. A live model could still ask an unnecessary question, choose the wrong tool or generate an incorrect file.

## 2. Can the assistant see a failed test and check the repair?

A small Rust program in a disposable project had a subtraction error. The test followed the entire sequence.

| Step | Evidence from the desktop |
| --- | --- |
| Build and test | The Rust compiler built the test and the test failed. |
| Inspect and edit | The desktop checked that the file still matched the version read before applying the requested change. |
| Rebuild and rerun | The test runner reported one passing test. |
| Check the executable separately | The rebuilt program printed **42**. |

The repair case passed three repeat runs. The recorded history kept the original failure as well as the later success. That matters when the user wants to know what changed or whether a test actually ran.

## What these results cover

These are focused integration checks. The broader Linux suite still had failures associated with socket permissions and a local account lookup. These results establish neither a full release pass nor a live Qwen success rate.

For a live comparison I would keep the model, context and permissions constant, vary the wording in fresh chats and record three outcomes separately. Did the model choose the tool? Did the action run? Did the saved result answer the question?

[Try a smaller version with your own setup →](field-test/README.md)
