# How I approached the assignment

## 1. What I focused on and why

I focused on the second plant. Once a Node-RED flow works at one site, what does a controls engineer still need to verify at the next?

In the downtime example, two swapped IDs send maintenance to the wrong press even though the line total is right. FlowFuse already knows which settings each gateway inherits or overrides. That’s why I’d use it to compare saved IDs with the plant’s commissioning sheet. I left out automatic fixes because either record could be wrong.

## 2. What would change my mind

In my first month, I’d review five recent rollouts with Solutions Engineering to see where the hours went. If teams spend more time agreeing on what counts as a planned stop than checking settings, I’d move shared event definitions ahead of the assignment check.

How often do teams create a new device group? If they usually add gateways to active groups, the proposed check would miss most rollouts. Before asking engineering to build it, I’d test a mockup that flags mismatches while engineers select gateways to add.

I’d ask who updated the commissioning sheet after the last gateway replacement. If they copied the ID from the gateway, we’d be checking a value against itself. I’d look for two manufacturers with independent records and watch them do the comparison in a spreadsheet. If it’s quick and reliable, I’d share the template and stop there.

## 3. How I used AI

I used OpenAI’s tools to compare product documentation, draft the strategy and issue, and test the proposed rules with sample data. That left me more time to check the technical assumptions and decide what the first release could reasonably promise.

A second AI-assisted review caught a timing issue. A gateway can receive the current snapshot as soon as it joins an active group. By the time an engineer runs the check, the flow could already be running. That’s why I limited the issue to groups with no target snapshot.

## 4. How I split the time

My review and revisions took about **85 minutes** in addition to the AI-assisted drafting.

I spent **40 minutes on the strategy** because the hardest call was how much of the plant’s data model FlowFuse should own. I spent **30 minutes on the GitHub issue** validating the technical assumptions and acceptance criteria, especially what an engineer could conclude from a match.

I used the **last 15 minutes** to check that the issue followed from the strategy and to tighten the wording and presentation.
