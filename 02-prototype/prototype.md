# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

HTML file :)

_____

## What it demonstrates

On Monday, a PM reviews recent feedback signals from Slack and Notion alongside related Jira records for their product area. Juno groups related signals, links each finding to its source, shows whether an issue is already tracked, and suggests a source-backed Jira draft when there’s no clear match. It flags unclear or conflicting evidence for PM review and recommends next steps without changing priorities, creating or editing Jira issues, making commitments, or speaking on the PM’s behalf.

_____

## Debrief

- **What worked:** The expandable cards keep Slack, Notion, and Jira evidence available without putting it all upfront. The category overview shows which themes are present and which are empty. The “Needs your review” panel keeps unmatched and conflicting signals visible.
- **What broke / felt like a toy:** The action and date controls only save choices in this browser; they don’t reply, delegate, escalate, or change Jira. The categories and source records are illustrative, and three groups don’t show how the layout would scale. On mobile, “Needs your review” appears below the group cards, so it may not feel like the first step.
- **What I'd change next pass:** Test whether PMs can quickly choose what to do and by when. Validate the category rubric and action labels, test the review queue on mobile, then try the layout with more groups and real Slack, Notion, and Jira evidence.
