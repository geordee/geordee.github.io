---
layout:     post
title:      "Value Systems for Agentic Systems"
date:       2026-11-23 09:18:21 +0000
author:     geordee
categories: blog thoughts
tags:
---

A few of us were talking about a holiday two friends had taken together. Same flights and same destination. You would not have guessed it from their accounts. One of them pays for certainty. Seats reserved in advance, extra luggage booked, a space in the airport car park paid for weeks before. The other leaves the seats to chance, takes a risk with the luggage allowance, and then happily pays for valet parking because it is convenient. One spends to remove doubt. The other saves where the extra feels like poor value, and spends where it buys comfort.

Then they arrived, and it flipped. The one who wanted certainty in travel wanted spontaneity in the holiday itself - no plan, see where the day goes. The one who took chances on the journey wanted a scripted itinerary, with every day mapped out.

Their value systems guided their experience. And those values were not simple. Each of them wanted certainty in one place and freedom in another.

Enterprises run on value systems too. They show up in architecture principles, operating procedures, and the hundred small decisions that never get written down. Some of these values come from the business - the market it is in, the margins it lives on, the regulators it answers to. Some come from the people who run it. Value for money. Market dominance. Design. Speed. Hitting the numbers. Certainty and reliability.

You can usually tell which ones an organisation holds by looking around. A bank that values certainty has change freezes, four-eyes approvals and a long road to production. A retailer that values cost will buy before it builds, and squeeze every licence. A company that values speed ships on Friday afternoon and fixes on Monday morning. And like my two friends, most organisations are not consistent. They will be careful with customer data and casual with internal tools, or relaxed about spend and strict about deadlines.

And people pick this up without being told. A new joiner works out within weeks what really matters, irrespective of what the strategy deck says.

So I have been wondering how we pass our value systems on to agents. Through the prompts, perhaps. Through the data we feed them, for training and for inference. Through the documentation we put in front of them for retrieval. All of these carry values, but mostly by accident.

This matters because the right answer often depends on the values. Ask an agent to deal with a failing batch job. In an organisation that values certainty, the right move is to stop, raise an incident and wait for a person. In one that values speed, it is to retry, log it and move on. Same task, same tools, opposite answers. Left to itself, the agent will pick the most likely answer - the average of everything it has read or it has been told. As I wrote about [AI as an averaging machine](/2026/10/artificial-intelligence-artistic-future), the most likely answer is the typical one, and the typical one belongs to nobody in particular.

In technology, the closest thing we have to written-down values is our architecture and design principles. There are hundreds of good principles to choose from, and most organisations pick a handful. The ones we choose show our priorities. "Buy before build" says something different from "build where we differentiate". "Prefer managed services" says we value focus over control.

The words matter too. Cost-effective is not the same as cheap. Resilient is not the same as reliable - one expects failure and recovers, the other tries not to fail at all. To a person, these are shades of meaning. To an agent, the words are the instructions.

And a principle that nobody would disagree with tells an agent nothing. "Security by design" and "customer first" appear in almost every list. They do not help anyone choose. A useful principle tells you what you are willing to give up. That trade-off is what the value system actually is.

It is worth sitting back and looking at the technical landscape we have. Every system in it is a decision someone made, for reasons that made sense at the time. How did we arrive here? What values were we invested in? Are those still the values we hold? Agents will read our code, our documents, our conversations and our tickets, and they will learn our values from them whether we intend it or not.

So, before we hand the itinerary to an agent, we should know what kind of traveller we are.
