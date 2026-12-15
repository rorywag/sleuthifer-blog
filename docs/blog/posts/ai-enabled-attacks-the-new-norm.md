---
date: 2026-12-15
categories:
  - Incident Response
slug: ai-enabled-attacks-the-new-norm
description: >-
  AI has shortened the time to act on an attack. What that means for patching the
  edge and for logging decisions, and the questions leaders should be asking.
---

# AI-enabled attacks are the new norm: what leaders need to plan for

Gee whizzzz, what a week last week was. Patch Tuesday gave us NemesIIS, a nasty logic flaw in Microsoft's web server software and by Thursday it had a sequel. If you were one of the people patching or responding to it all, I hope you've caught up on sleep and that someone has at least bought you a coffee.

I guess it comes with the territory, but I've been thinking a lot lately about how security gets valued and weeks like that one only add to it. Cyber security has often been treated as a cost centre and we can see why... It doesn't necessarily bring in revenue and when it's doing its job, the result is that nothing happens, which is hard to put a value on. It's also the cost centre that stops a cyber attack from turning into an "unplanned cost centre" of its own, where the bill includes downtime and however long the recovery takes.

We are now seeing that AI has cut down the time you get to act, so budget decisions and technical decisions overlap a lot more than they used to. I've written this for the people making either one.

<!-- more -->

## What AI has changed

When I say AI attacks, I mostly mean attackers using AI to do things they were already doing but now at a speed and scale they couldn't manage before. Finding a weakness and writing a working exploit for it used to take time and skill but unfortunately for defenders both are getting cheaper.

In May, Google reported the first zero-day exploit it had seen an attacker use that it believed was developed with AI. Microsoft's 2026 Digital Defense Report puts the median time from a vulnerability being discovered in the wild to being weaponised at well under a day. Here in New Zealand, the NCSC has warned that frontier AI raises the risk from known vulnerabilities and legacy systems and describes the result as a "vulnerability storm".

That same NCSC advice written for government agencies says businesses don't need the most advanced AI models to stay protected, because readiness comes from applying the mitigations we already have. I find that reassuring because it means most of the work is stuff your teams already know how to do and what they need is the time and backing to do it faster.

## Why the edge worries me more than phishing

AI has made it easier to trick people now that the spelling mistakes and odd phrasing we taught everyone to look for are disappearing, and the NCSC notes that phishing is moving beyond text into convincing audio and video. Some of these attempts will catch out even the most eagle eyed individuals, so I'd put effort into controls that still protect you after someone's been fooled, like phishing-resistant MFA, conditional access policies and endpoint detection and response (EDR) monitoring... there are many more.

The bigger issue for me is the edge, which is anything that can be reached from the internet, like your firewall and VPN gateway, or a server hosting a public application because these are the systems AI can quickly scan for and be pointed at. A phishing email needs a person to act on it, whereas an exposed appliance with a known (or unknown) flaw only needs to be found and AI speeds up both the finding and the exploiting.

Florian Roth, Head of Research at Nextron Systems, has a great analogy for this in The Age of Defensive Minimalism. Attackers used to work with a flashlight, so they had to choose where to aim it and whatever sat outside the beam never got a proper look. AI agents turn on the floodlights and light up everything at once, including the old systems nobody thought were worth the effort. Plenty of organisations have stayed safe by being overlooked and his point is that we now need to give attackers less to find, on top of getting the basics right.

Verizon's 2026 Data Breach Investigations Report has vulnerability exploitation as the most common way in, at 31% of breaches, up from 20% the year before. Help Net Security points out that the data only runs to October 2025 and predates the rise in AI-assisted vulnerability research, so exploitation was already climbing before AI had much to do with it. Microsoft's incident response figures are a lot closer with public-facing applications at 24% and phishing at 23%, so I wouldn't ease off on phishing either.

## Regular and emergency patching

Regular patching still has to happen, and the numbers say we're getting slower at it. Verizon found the median time to fully patch had gone from 32 days to 43, and only 26% of the vulnerabilities on CISA's known exploited list had been fully remediated, down from 38%. It's an easy place to end up, because every patch competes with uptime and a team that already has a full week.

In my role I understand that the constant wave of new vulnerabilities to patch is tough and it's just one area of the "cost centre" that needs attention amongst many others.

A monthly cycle can't keep up with an exploit that turns up within a day so you also need an emergency process that's been agreed before you need it. Microsoft recommends fixing newly identified vulnerabilities on internet-facing and identity systems within 72 hours, and that's a sensible target to plan around.

NemesIIS showed us this month that even 72 hours can be too slow. Microsoft released the fix for this critical flaw in IIS and ASP.NET on 8 December and BleepingComputer reported that attackers were exploiting it at scale within hours. Two days later, Huntress had counted 3,247 affected servers across roughly 2,945 organisations. Huntress also pointed out that Microsoft had seen attackers using the AI framework called ARTEX to tie together the scanning, the exploitation and whatever they did after getting in.

![Line chart of the running total of NemesIIS-affected servers seen by Huntress, climbing from 532 in the first day to 3,247 by 51 hours and 3,395 by day four, with most hit before the 72-hour patching target.](../../.gitbook/assets/nemesiis-affected-servers-light.png#only-light)
![Line chart of the running total of NemesIIS-affected servers seen by Huntress, climbing from 532 in the first day to 3,247 by 51 hours and 3,395 by day four, with most hit before the 72-hour patching target.](../../.gitbook/assets/nemesiis-affected-servers.png#only-dark)

To move that quickly, someone has to own watching vendor advisories and NCSC alerts, and someone has to have the authority to take an internet-facing web server offline without waiting for a meeting. Please do still follow your processes, but if you don't have one for this or it's likely to respond slower than the attackers, it might be time to improve it.

You also need to monitor whether the patch actually applied because a rollout can look finished in a report while an appliance is still waiting on a reboot. Confirm the running version on the device itself and check it against an inventory of what you have facing the internet. The Five Eyes agencies also ask leaders to challenge whether systems need to be exposed at all and anything you can take off the internet is one less thing to patch in a hurry.

The trap is calling it done once the patch is on because patching won't remove anyone who came through beforehand. If a vulnerability was being exploited before you got to it, go back and look. Microsoft suggests reviewing the previous 90 days of activity, which you can only do if you kept the logs.

## The logs that get left out

Most edge appliances can't run an EDR agent, so the device's own logs are often the only record of what happened on it. They're also some of the first logs to be left out of the SIEM, which is where your logs get collected and alerted on, because firewalls, VPN gateways and other internet-facing appliances tend to be noisy and ingestion is usually billed by volume. That's an understandable call when you're looking at the monthly bill but the gap tends to show up during an incident, when everyone wants to know how the attacker got in and there's no logging to answer it or you have to go through the process of accessing it and manually pulling the logs.

The Australian Cyber Security Centre's guidance on priority logs, which our own NCSC put its name to, lists network device logs second, straight after EDR. It also advises against using a SIEM to hold every log you have, so you don't need to pay top rate for everything. Send the events with direct detection value to the SIEM and keep the high-volume traffic logs somewhere cheaper.

In Microsoft Sentinel that split is the analytics tier and the data lake tier. It's easy to assume that logs in the lake are covered by detections, but Microsoft's documentation says analytics rules and custom detections don't run on data held only in the lake, so those logs won't raise an alert by themselves. KQL jobs can query the lake on a schedule but no more often than daily, and summary rules can get that down to every 20 minutes. Neither is real time, so things like admin logins and configuration changes belong in the analytics tier from the start.

Once the logs are coming in they need detections applied to them and for internet-facing systems I'd start with these, although they're only a couple of examples and it's worth working with your internal security teams or partners to identify the best approach:

- An admin login to an appliance from outside your management network
- A new local account, or a change to an existing account's privileges
- Configuration exported or changed outside a change window
- Logging turned off, or a device that has stopped sending logs
- An appliance making outbound connections to somewhere it hasn't spoken to before
- A web server process spawning a shell or writing a script into a web directory

Get the logs off the device as close to real time as you can. Appliances often keep very little history locally, and an attacker with control of the box may be able to clear what's there.

## Questions worth asking

You can ask everything on the first list without a technical background, and the answers will help you decide where to invest.

### For non-technical leaders

- What do we have facing the internet and who owns each system?
- If a critical patch came out tonight, who can approve the outage and how long would it take us?
- Which logs have we chosen not to collect because of cost?
- What would a week of downtime cost us, compared with the security spending we've been asked to approve?

### For technical leaders

- Can we show the running version of every internet-facing device today?
- How long do we take to patch the edge compared with the rest of the environment?
- Could we search the last 90 days of logs for each appliance?
- If an attacker got in through one of our internet-facing systems, which detections would alert us, and when did we last test them?

The logging question is the one I'd spend the most time on. Leaving logs out because of cost can be a reasonable decision when the person making it knows what they're giving up, and it hurts a lot more when it's only discovered in the middle of an incident. If you can show what those logs cost next to what an outage would cost, everyone in the room is at least looking at the same numbers.

## Wrapping up

Most of what's in this post isn't new and your teams have probably been asking for some of it for a while, but AI has made it a lot more urgent.

If you only do one thing after reading this, get a list of everything you have facing the internet and work out who would patch each system and how you'd know if someone got in. The gaps you find will give you something solid to take into a budget conversation. Fixing them will cost money, but it's a cost you get to plan for, and that's a much easier conversation than explaining the "unplanned cost centre" after an incident.

If you spot something here I need to correct, or you've seen it play out differently, send me a message.

## References

**Government guidance**

- [Cyber readiness in the Frontier AI era](https://www.ncsc.govt.nz/protect-your-organisation/cyber-readiness-in-the-frontier-ai-era/), NCSC New Zealand, June 2026
- [Cyber Threat Report 2026, Judgement 1](https://www.ncsc.govt.nz/insights-and-research/cyber-threat-reports/cyber-threat-report-2026/judgement-1/), NCSC New Zealand, September 2026
- [The AI shift in cyber risk: why leaders must act now](https://www.ncsc.govt.nz/assets/news/Documents/Five-Eyes-Cyber-Security-Agency-AI-Call-to-Action-22-June-2026.pdf), Five Eyes cyber security agencies, June 2026
- [Implementing SIEM and SOAR platforms](https://www.ncsc.govt.nz/protect-your-organisation/implementing-siem-and-soar-platforms/), joint guidance landing page, NCSC New Zealand
- [Priority logs for SIEM ingestion](https://www.cyber.gov.au/business-government/detecting-responding-to-threats/event-logging/implementing-siem-soar-platforms/priority-logs), ASD's ACSC and partners, May 2025

**Industry reports**

- [Microsoft Digital Defense Report 2026](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/Microsoft-Digital-Defense-Report-2026-v1.1.pdf), time to weaponisation on p. 14, incident response figures on p. 33, patching and 90-day review on p. 48
- [2026 Data Breach Investigations Report](https://www.verizon.com/business/resources/reports/dbir/), Verizon
- [Coverage of the 2026 DBIR findings](https://www.helpnetsecurity.com/2026/05/20/verizon-2026-dbir-findings/), Help Net Security, patching figures and the data window
- [AI threat trends report](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/google-threat-intelligence-group-report/), Google Threat Intelligence Group, May 2026
- [The Age of Defensive Minimalism](https://cyb3rops.medium.com/the-age-of-defensive-minimalism-b882c2c7144c), Florian Roth, source of the flashlight and floodlights analogy
- [Critical NemesIIS Microsoft flaw now widely exploited in attacks](https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/), BleepingComputer, December 2026
- [Exploitation of NemesIIS (CVE-2026-142748)](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet), Huntress, December 2026, server and organisation counts as of 10 December UTC
- [NemesIIS, iis2bleed, and CVE-2026-105519](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now), Qualys, December 2026, covers the 8 and 10 December IIS fixes

**Microsoft Sentinel**

- [Data lake direct ingestion guidance](https://learn.microsoft.com/azure/sentinel/datalake/sentinel-lake-log-ingestion-guidance), which logs suit which tier
- [Compare KQL jobs, summary rules and search jobs](https://learn.microsoft.com/azure/sentinel/datalake/kql-jobs-summary-rules-search-jobs), scheduling options and limits
