---
layout: message
message_id: agenticAi
lang: en
alternate_url: /message/agentic_ai.html
title: "Exastro Agentic AI | Developer Stories"
description: "Chatting is your first step into Exastro. A developer of Exastro Agentic AI shares the thinking behind the AI Assistant and the challenges the team has faced in building it."
---
## Giving instructions in everyday words, without knowing Exastro

When you start using any new tool, the first step is to learn its ideas and terms. This is true for Exastro too. Over the years, we have built many mechanisms into Exastro IT Automation (ITA), such as Parameter sheets, Movements, and Conductors, so that you can set up and operate systems reliably. Once you master them, they are very helpful. But for people new to Exastro, it can be hard to know where to start.

So with the Exastro AI Assistant, the first thing we focused on was making it possible to give instructions in everyday words, even without that knowledge. If you simply say what you want to do, you can start working without knowing which menu to use or what to set there. **In short, we wanted to change the entry point to Exastro: instead of learning how to operate it first, you start by chatting with it**.

## Why we built the AI Assistant to work with ITA features

Still, many AI tools today already answer when you chat with them. We wanted to build more than an AI that gives answers.

The second thing we focused on was combining the AI Assistant with the Exastro features we have developed for many years. The AI Assistant does its work with ITA features such as Parameter sheets, Movements, and the standard Playbooks that ITA provides. **Because of this, when you ask the AI Assistant to do a task, the results are kept in ITA in the same form as when you operate ITA yourself**. For people new to Exastro, the AI Assistant is an entry point. People who already know ITA well can use it as a natural extension of the tools they use every day. We wanted to meet both needs.

We did not plan this design from the start. At first, we built a prototype separate from the product, just to test how much the AI could do. A few of us on the development team discussed ideas such as "It would be nice if it did this" and "We can make it work this way." We showed each other working versions, even when they were unfinished, and improved the prototype step by step.

Early in development, we asked the AI Assistant, "Set up a web server on this machine." We had given it no steps for this specific task. Even so, it decided each step on its own, combined Exastro features well, and finished the whole job. It was a simple request, but it truly excited us, and we still remember how that felt.

That moment gave us a sense that this could work. We became sure of it when we made the chat screen show each Movement that the AI Assistant runs. You can open the "Check operation status" screen in ITA to see the progress, and when the Movement finishes, you can download the "Result data." When we saw all this working, we thought, "If we expand this approach, it will become a really useful feature."

After that, team members who had used the AI Assistant extensively shared feedback such as "It should behave like this here." Based on their feedback, we gave the AI Assistant the knowledge it needs to use Exastro well, such as how to create Parameter sheets. Then we rebuilt the prototype we had developed this way, so that we could release it as open source. That is the AI Assistant you can use today.

## The challenge of building something with no single right answer

At the same time, developing with AI is very different from traditional software development. With a traditional program, the same input always gives the same result, so you can test whether it works as expected. AI does not work that way. The same instruction can give a different result each time, and the AI Assistant does not always follow the rules we write in prompts or in RAG (retrieval-augmented generation). Also, because there is no single right answer, it is hard to set a standard for what is "good enough."

But to make an entry point that people new to Exastro can try with confidence, we have to face this inconsistency. How do we decide what is "good enough"? For now, we run the AI Assistant in practice and check two things.

First, does it complete the original instruction all the way to the end, as intended? Second, does it properly use the features we want it to use, such as the standard Playbooks?

When the AI Assistant breaks a rule and the task does not go well, we ask the AI Assistant itself why it did not follow the rule and how it could follow it next time. We update the rules based on the answer and try the same task again. By repeating this, we improve its accuracy step by step.

However, adding more rules does not always make things better. When the rules grow too large, the prompt itself becomes hard to manage. Because of that, before we add a new rule, we carefully judge whether the AI Assistant really needs to follow it.

Inconsistency also comes from the progress of AI itself. The field of AI moves fast, and new models keep appearing. But when the model changes, the AI Assistant's behavior changes too, and something that worked before may stop working. That is why we aim to build the Exastro AI Assistant so that it does not depend on any specific model. We want it to keep working even when the model is replaced. We use the strengths of new models, and we also protect what already works. Both matter to us as we continue development.

## Learning the ideas behind Exastro as you use it

**All this work leads to one goal: as people use Exastro through the AI Assistant, they naturally come to understand how Exastro works and the ideas behind it**.

The results of the AI Assistant's work are kept in ITA. After you ask the AI Assistant a few times, you start to see how Exastro is built. For example, you may notice, "So this is where the parameters are managed," or "So this task combines these components." Over time, we hope you also see the approach to configuration management that Exastro aims for. We want the AI Assistant to be that kind of entry point.

Of course, we also want it to be useful for people who have already moved beyond that entry point. People with Exastro experience can combine the AI Assistant with their existing Parameter sheets and templates to reduce the work of design and setup. Whether you are new to Exastro or have used it for years, we will keep developing the AI Assistant into a tool that each of you can trust.