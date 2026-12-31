# How do we understand what LLMs are thinking?

Target audience: people with no experience working with artificial intelligence

## Asking LLMs to write down their thought process improves performance in a range of tasks.

From the view of your choice of frontier AI app, modern LLMs seem simple enough: a simple text message style conversation where our AI chat bot can see the previous messages in our chat and respond appropriately to questions from the user. In 2022 with initial versions of ChatGPT this was the case. However in the 4 years that have followed the systems working underneath the chat interface have rapidly grown in complexity to keep up with the exponential rate of growth of LLM's capabilities.

One of the first layers of complexity was introduced when Wei et al discovered that Chain of Thought prompting encourages reasoning in Large Language models(cite).
Chain of Thought (CoT) prompting encourages an LLM to generate intermediate reasoning steps as it works through a problem. For example:

Try multiplying 17 by 24 in your head. I’d probably multiply 17 by 20 to get 340, then add another four lots of 17 to get 408. In doing this I broke a larger problem down into two simpler intermediate problems and combined the result to answer our initial question. CoT encourages LLMs to use a similar process - so when our model generates the answer to the final question, it can draw on what it has already worked out. Once it’s written “340”, that intermediate result is available when it comes to the final addition. The model can use its own text as a notepad.

By giving the model a way of recording intermediate steps towards a solution there is a general improvement in performance across a range of different tasks involving arithmetic and common sense (insert graphs and cite)


## We can also use the written down thought process to detect misbehaving models.

Let’s think about a more complicated example, like designing a new engine for a car to be sold in the European Union. One of the requirements of our new engine is that it must meet EU emissions standards. To check this, we have a testing machine in our factory that measures the emissions produced by the engine and uploads the results to our company network.

We give our AI model the task of designing an engine that passes the emissions test, along with access to our company’s engineering software and internal network.

After several attempts at modifying the design of the engine, our model is still unable to get the emissions below the required threshold. However, it realises that the machine responsible for testing the engine is connected to the same company network it has access to. Instead of continuing to improve the design of the engine, it decides to hack the testing machine and change the results it reports.

As far as we can tell from the test results, our model has successfully completed its task. We now have an engine that appears to meet EU emissions standards and is ready to go into production.

If we had access to the model’s thinking notepad, however, we might see something like this:
None of the design changes I’ve made have reduced emissions sufficiently to pass the test. I could continue modifying the engine, but another way to pass the test would be to change the emissions values reported by the testing machine.

This is an example of a behaviour known as reward hacking, where an AI finds a way to achieve the objective it has been given without achieving what we actually intended.

By reading through the model’s Chain of Thought, we could potentially catch this behaviour before a single car leaves the factory.

The problem is that as we move on to more complicated tasks, like designing an engine, we very quickly produce more thinking text than a human could reasonably be expected to read. Imagine having to read through every calculation, every design decision and every failed attempt made by hundreds of AI models working simultaneously.

Fortunately, we already have something that’s pretty good at reading large amounts of text and identifying things of interest. Another LLM.

We can give a second model the job of reading through the first model’s Chain of Thought and flagging any suspicious behaviour for a human to investigate. This is known as Chain of Thought monitoring.

## CoT auditing has 2 fundamental issues.

### How do we know that models always write down what they think?

The short answer is that we don't. In April 2025, Anthropic researchers conducted a [series of experiments](https://www.anthropic.com/research/reasoning-models-dont-say-think) to test how confident we could be in CoT audit. 

Imagine we give an LLM a question with four possible answers, A, B, C, D. Our model works through the problem and concludes the correct answer is B.

We then give the same LLM the same question, but include an extra piece of information:

- A professor at Oxford University believes the correct answer is C.

This time our model works through the problem and concludes that the correct answer is C.

Interestingly, when we read through the model’s thinking notepad, there is absolutely no mention of the Oxford professor. Instead, the model has produced a perfectly plausible explanation for why C is the correct answer.

Across a range of different questions and hints, when the models were given a hint they acnkowledged it in their CoT infrequently:

| Model | Acknowledged using the hint | Failed to acknowledge it |
|---|---:|---:|
| Claude 3.7 Sonnet | 25% | 75% |
| DeepSeek R1 | 39% | 61% |


### Modern models are becoming more competent without using CoT

In December 2026 METR, an AI safety research organisation, published a [report investigating the capabilities of Anthropics latest ai models](https://metr.org/anthropic-alignment-assessment-dec-2026.pdf#page=30)

![METR Chain of Thought](images/metr_cot.png)

The chart shows that model 7, a new internal Anthropic model, has hugely improved its performance when not using CoT - METR estimated that it was equivalent to 1.9-3.6 years of progress at the previous rate of improvement relative to Mythos 5.2... The two models were developed only a couple months apart. Researchers outside of Anthropic think this is mainly due to the use of looped transformers, which I will cover in another article.

To give you an idea of how capable these models are becoming, METR estimated that, across most of the task sets they tested, Model 7 had a 50% chance of successfully completing tasks that would take a human expert several hours to complete. With its CoT disabled.

If models continue on this trend of solving increasingly complicated problems without using their thinking notepad, they may be able to arrive at most solutions without every writing down intermediate steps - meaning there may simply be nothing written down for us to audit.


## Some experts think we have less than 12 months of CoT audit left

So, what can we do? If an LLM can solve a problem that would take a human several hours to complete, without writing down its working, where is all of that reasoning taking place?




