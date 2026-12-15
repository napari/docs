
(ai-contributions)=

# AI use policy and guidelines

## tldr

We are humans who enjoy working with other humans. You may use whatever
tools you like, but you are ultimately responsible for the changes you submit.
Don't submit changes you haven't carefully read through yourself, and let us
have a conversation with you, not a chatbot.

## Introduction

Our goal in napari is to develop excellent software.
This requires careful attention to detail in every change we
integrate. Maintainer time and attention is very limited, so it's
important that changes you ask us to review represent
your _best_ work.

You can use any tools that help you understand the napari codebase and
write good code, including AI tools. However, as noted above, you
always need to make a sincere effort to understand and explain the changes
you're proposing, whether or not you used an LLM as part of your process to
produce them. The answer to "Why is X an improvement?" should never be
"I'm not sure. The AI did it."

::: warning
**Do not allow AI agents to submit PRs for you**, and **do not submit an
AI-generated PR you haven't personally understood and tested**, as this wastes
maintainers' time. PRs that appear to violate this guideline will be closed
without review.
:::

## Using AI as a coding assistant

1. Don't skip **becoming familiar with the part of the codebase**
   you're working on. This will let you write better prompts and
   validate their output if you use an LLM. Code assistants can be a
   useful search engine/discovery tool in this process, but don't
   trust claims they make about how napari works. LLMs are often wrong,
   even about details that are clearly answered in the napari
   documentation. When in doubt, please reach out to us on our
   [Zulip chat room](https://napari.zulipchat.com).
2. Try to submit your changes in small, self-contained pull requests,
   even if an LLM generates them all in one go.
3. Don't simply ask an LLM to add **code comments**, as it will likely
   produce a bunch of text that unnecessarily explains what's already
   clear from the code. If using an LLM to generate comments, be
   really specific in your request, demand succinctness, and carefully
   edit the result.

## Using AI for communication

As noted above, napari's contributors are expected to communicate with
intention, to avoid wasting maintainer time with long, sloppy
writing. We strongly encourage a clear and concise communication style.

Our reviewers may close pull requests or issues which are not concise or
understandable. Our reviewers may also close pull requests if they are small
and the contributor shows signs of PR flooding (i.e. opening up small pull
request in many unrelated repos in a short period of time). Our reviewers may
also close pull requests with long AI-generated text.

Here are some concrete guidelines for your communication workflows.

1. Do not use an LLM to write a message for you. Instead of prompting the LLM
   to write a message about 'this change', just write about 'this change'.
2. Similarly, when responding to a pull request comment, use your own words.
   Don’t prompt an LLM to respond to pull request comments.
3. Verify that **everything you write is accurate**. napari's maintainers will
   be unable to review your contributions if you misrepresent your work (e.g.,
   misdescribing your code changes, their effect, or your testing process).
4. Complete all parts of the **PR description template**.
5. **Clarity and succinctness** are much more important than perfect grammar,
   so you shouldn't feel obliged to pass your writing through an LLM. If you do
   ask an LLM to check grammar and spelling, be sure it does _not_ change your
   words in the process. Ask the LLM to be a spell checker and reviewer only.
6. Quoting an LLM answer is usually less helpful than linking to
   **relevant primary sources**, like source code or reference
   documentation. If you do need to quote an LLM
   answer in a napari conversation, put the answer in a
   [quote block](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#quoting-text),
   to clearly distinguish LLM output from your own thoughts.

## Acknowledgements

*This guide is copied with minor modifications from the
[Zulip policy on AI use](https://github.com/zulip/zulip/blob/main/CONTRIBUTING.md#ai-use-policy-and-guidelines).
We once again thank the Zulip team for their work in support of open source.*
