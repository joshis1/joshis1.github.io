---
layout: post
title: "How I Ran Sprint Retrospectives: Whose Time Did We Forget to Plan For?"
description: "How I used two polls, a timer for each of five stages and a three-action limit to tackle a review delay that started in Sprint Planning."
date: 2026-12-29 11:00:00 +1000
categories: Management_Practices
tags: [Agile, Scrum, Sprint-Retrospectives, Sprint-Planning, Continuous-Improvement, Engineering-Leadership, SAFe]
---

Would you tell the person running your Sprint Retrospective that you’d rather be somewhere else?

I put **Prisoner** on my anonymous Teams poll so people could.

If I kept raising the same issue sprint after sprint and nothing changed, I might have picked it myself.

One of the most useful changes to come out of a retro I ran was a question I took into Sprint Planning:

**When our work is ready for review, will the person who needs to review it have time?**

Here’s how we got there.

## 1. Set the stage: give people an honest way in

I used an anonymous Microsoft Teams poll to ask how people felt about being in the retro that day. I gave them four choices:

- **Explorer:** I’m curious. I want to find out what we can learn.
- **Shopper:** I’m here to see if there’s something useful I can take away.
- **Vacationer:** I’m happy to have a break from my usual work.
- **Prisoner:** I feel obliged to be here. I’d rather be doing something else.

The distinction that mattered to me was *today*. Someone could be an Explorer one sprint and a Prisoner the next. The poll told me how people felt about that meeting. It couldn’t tell me why.

A useful follow-up is to ask the whole room: *What would make this time worth your while?* Nobody needs to explain their vote.

I started a timer at the beginning of each stage. As the facilitator, I had a good reason to watch the clock: the more time I spent explaining a board or following one thread, the less time everyone had to decide what to change.

## 2. Gather data: start with what we could see

I varied the boards and prompts. Sometimes the questions were as simple as *What powered us up? What slowed us down?* Another prompt I liked was *“I wish I had…”* It gave people a way to talk about something they’d needed during the sprint.

I used Miro for this part. Then the team gave me feedback on my own process: they found it easier to write notes in Confluence. That was a fair challenge. The five stages helped me facilitate the conversation. The team didn’t need to share my preference for a particular board.

In one retro, a pattern stood out. Several tickets had reached **In Review** and stayed there. Development was complete, but a business subject matter expert (SME) still needed to review the work. Until that happened, those tickets didn’t meet our Definition of Done.

## 3. Generate insights: whose time had we planned for?

Sometimes the SME wasn’t available when we needed the review. They had their own commitments, particularly when they worked in another team.

It would have been easy to leave the retro with an action for someone to chase the review. But by the time a ticket reached that column, we’d already made a decision about what we thought we could finish.

We’d checked our own team’s capacity. We hadn’t checked the capacity of the person we depended on to get the ticket to Done.

That gave us a much more useful place to intervene: **while we could still choose what to bring into the sprint**.

## 4. Decide what to do: vote on the actions

I ran a second poll to close the discussion. This time the team voted on the proposed actions. We took forward **only the top three**. Three was the limit. If we had one change worth trying, that was enough.

The first poll gave people a chance to tell me how they felt about being there. The second gave them a say in what we did with their time afterwards.

I took the action on business reviews. A note like *“Get reviews done sooner”* would have left me wondering where to start. Here’s how I’d put the action in a sprint plan:

> **Owner:** Me. **When:** Before we select tickets for the upcoming sprint. **Action:** Check the SME’s planned leave and confirm how much review time they have on the days we expect to need them.

Timing mattered as much as the number of hours. Imagine the SME has two hours free on Monday, but the work won’t be ready until Thursday. On a capacity spreadsheet, those two hours look useful. For that particular ticket, they’re worth zero.

## 5. Close the retrospective: give credit and agree when to check back

I made time for shout-outs. It’s easy to spend the whole conversation on the ticket that waited and miss the person who helped a colleague get another one across the line.

Before we finished, I wanted everyone to know who was taking each action and when we’d check back. The team would see my action in the very next Sprint Planning session.

## What I changed in Sprint Planning

I checked the SME’s availability and planned leave, even when they belonged to another team. I then included the time they could actually give us for reviews in the upcoming sprint plan.

That changed the conversation. If the review window didn’t line up with the work, we could see the problem while we still had a choice about what to take on. We didn’t have to wait for the ticket to get stuck.

**Tickets spent less time waiting for review.** Our Definition of Done stayed the same. We changed how we planned to meet it.

The question I’d bring back to the next retro was simple: *We tried it. Did it help?* Checking a calendar told us we’d done the action. Looking at what happened to the tickets told us whether it was worth doing again.

## How I’d split a 45-minute retro

I used a timer for every stage. Here’s an example you can adapt rather than a record of the exact minutes from that session.

| Stage | Timer | What I’d use the time for |
| --- | ---: | --- |
| Set the stage | 5 min | Run the anonymous check-in and hear what would make the session useful. |
| Gather data | 10 min | Give everyone time to write, then group related observations. |
| Generate insights | 15 min | Follow one recurring problem back to a decision the team can influence. |
| Decide what to do | 10 min | Poll on possible changes. Take up to three and agree who will act. |
| Close the retrospective | 5 min | Give shout-outs and agree when to check back. |

If we spent the first 30 minutes understanding the problem, the timer still left us 15 minutes to vote, agree on owners and close the session.

## What I needed from leaders

I used this structure with teams willing to try a change and leaders who gave us room to act. The team could vote to involve the SME. We couldn’t vote that person’s time onto our calendar. That takes a conversation with the people who share the dependency. A leader can help by bringing those people together and backing a smaller sprint plan when review time is limited.

We weren’t using SAFe at the time. Looking back, this is why [SAFe’s emphasis on synchronising planning across teams](https://framework.scaledagile.com/safe-lean-agile-principles/) resonates with me. Two teams can keep their own boards and still plan together around the outcome they share.

For me, the silo starts when our planning stops at the edge of our own board.

## What changed after the retro?

Follow the orange arrow in the diagram. It takes us back to the person who might have picked *Prisoner* in that opening poll. If that had been me, I’d have wanted to know two things by the next retro: did anyone act on what I said, and did it make my work any easier?

In our case, I could point to where we’d made room for the SME’s review in the plan. The team could tell me whether the tickets were still getting stuck.

<a href="{{ '/assets/img/sprint-retrospective-feedback-loop.png' | relative_url }}"><img src="{{ '/assets/img/sprint-retrospective-feedback-loop.png' | relative_url }}" alt="Five retrospective stages lead into Sprint Planning. The orange arrow returns to the next retro to ask whether the change helped." width="1122" height="1402" loading="lazy" style="width:100%;height:auto;max-width:560px;display:block;"></a>

*I adapted the five phases and the [Explorer, Shopper, Vacationer, Prisoner check-in](https://www.oreilly.com/library/view/agile-retrospectives/9781680500295/f_0028.html) from Esther Derby and Diana Larsen’s Agile Retrospectives. I’ve included an example of how to time each stage and my own approach to voting and follow-up.*

**When you look at your next sprint plan, whose time do you need to finish the work, even if their name never appears on your board?**
