# SOC 2 compliance checklist

From Compliance Research Lab: https://complianceresearchlab.com/soc-2-compliance/checklist/
Last updated 2026-12-24. Open the page for the newest version, the sources and the free file.

Popular checklists tell you to train your team, vet vendors and collect evidence. [Splunk's list](https://www.splunk.com/en_us/blog/learn/soc-2-compliance-checklist.html) has ten such tips and [Vanta's](https://www.vanta.com/collection/soc-2/audit/soc-2-compliance-checklist) has 15 steps. Neither says for each task what the auditor wants to see, who should do it and when it is due again. This one does. If you still have to decide whether you need a report at all, read [what SOC 2 is](https://complianceresearchlab.com/soc-2-compliance/what-is-soc-2/) first.

Download the 24 tasks as a CSV file with empty columns for a name, a due date and the date it was done.

## How the 24 tasks come back

Settings are the easy part. They are either on or off, and software can read them. The 17 repeating tasks depend on people. An access review that was due in May can be done in August, but the report will show that May was missed.

The numbers in the tables, such as CC6.1, are the AICPA's names for the criteria. CC stands for common criteria, the part that every SOC 2 report covers. A new numbering has been proposed, so check [what the 2027 draft would change](https://complianceresearchlab.com/soc-2-compliance/what-is-soc-2/#what-the-2027-criteria-would-change) before you print them in your policies.

## Set up the audit

| Task | Criterion | Proof | Owner | How often |
| --- | --- | --- | --- | --- |
| Describe the system: product, data, places, suppliers | Description | Two to five pages with a date | CTO | Once, update yearly |
| Choose categories and report type | None | Decision with the reason | Founder | Once, check yearly |
| Hire the CPA firm | None | Signed engagement letter | Founder | Before the period starts |

Bring the scope to the audit firm before you fix anything. A narrow scope with one product and its systems is normal for a first report. The firm can object while a change is still cheap. Our guide to the [SOC 2 audit](https://complianceresearchlab.com/soc-2-compliance/audit/) shows how to check a firm and what to ask before you sign.

## Policies and people

| Task | Criterion | Proof | Owner | How often |
| --- | --- | --- | --- | --- |
| Approve the security policies | CC5.3 | Version, approver, date | Security lead | Yearly |
| Get staff to accept the policies | CC2.2 | List of names by version | HR | Each hire, each new version |
| Check backgrounds as your policy says | CC1.4 | Result dated before day one | HR | Each hire |
| Train everybody on security | CC1.4 | Completion export with dates | HR | Yearly and on hire |
| Report to the board or owners | CC1.2 | Minutes that name security | CEO | Quarterly |

Write policies that match what you do today, and put numbers in them that you can keep. Our guide to [SOC 2 policies](https://complianceresearchlab.com/soc-2-compliance/policies/) has a set of ten with sentences that can be tested. If the policy says that access is removed within one day and your team needs three, every leaver becomes a failed test. Three days in the policy and two in practice is a pass.

The sign-off needs the version. We show with an example how [95% signed can mean 72% covered](https://complianceresearchlab.com/compliance-management/policy-management/).

## Access and systems

| Task | Criterion | Proof | Owner | How often |
| --- | --- | --- | --- | --- |
| Turn on multi-factor login everywhere in scope | CC6.1 | Export with all users | IT | Always on |
| Approve access before it is given | CC6.2 | Request and approval | IT | Each hire, each role change |
| Remove access when people leave | CC6.2 | Time of removal next to the last day | IT | Each leaver |
| Review who has access | CC6.3 | Signed list and the removals | System owners | Quarterly |
| Encrypt data in storage and in transit | CC6.1, CC6.7 | Configuration export | Engineering | Always on |
| Protect laptops | CC6.8 | Device list with status | IT | Always on |
| Scan for weaknesses and fix them | CC7.1 | Report and closed tickets | Engineering | Monthly |
| Log events and answer alerts | CC7.2 | One alert with the response | Engineering | Always on |
| Review and approve code changes | CC8.1 | Approval by a second person | Engineering | Each change |
| Rehearse the incident plan | CC7.4 | Notes, people, lessons | Security lead | Yearly |
| Restore a backup as a test | A1.3 | Restore record with duration | Engineering | Yearly |

Three of these are easy to get wrong:

- **Leavers.** The account in the main login system is closed and the one in a tool with its own password stays open. Keep a list of the tools outside the main login.
- **Access reviews.** Someone looks at the list and says that it is fine. Without the list, the date and the removals there is nothing to test.
- **Code changes.** The rule asks for a second person, and one urgent fix goes in without. Write down how emergency changes are approved afterwards.

The backup test carries a number from the availability category (A1.3). Do it even if you leave that category out, because customers ask for it and the first restore usually teaches you something.

## Risk and suppliers

| Task | Criterion | Proof | Owner | How often |
| --- | --- | --- | --- | --- |
| Assess the risks | CC3.2 | Register with decisions | Security lead | Yearly |
| List and review suppliers | CC9.2 | List and notes on each report | Security lead | Yearly and for a new supplier |
| Tell customers about changes and incidents | CC2.3 | Notice with a date | Support | Each event |
| Keep a list of your own failures | CC4.2 | Failure, cause, fix, date | Security lead | Monthly |
| Test your small lists yourself | CC4.1 | Test sheet with the sample | A person outside the team | Quarterly |

The last two rows are the cheapest protection against surprises. A [penetration test](https://complianceresearchlab.com/soc-2-compliance/penetration-testing/) is another way to check your controls, but no criterion demands one. Take every hire, leaver and review of the last quarter and look for the proof yourself. For the supplier row, our [vendor risk assessment guide](https://complianceresearchlab.com/vendor-risk-management/assessment/) shows how deep to go for which supplier.

## What six months produce

An invented company with 40 people runs a first Type 2 period from April to September 2027. It hires nine people and four leave. The checklist then asks for this many dated records:

| Group | Calculation | Records |
| --- | --- | --- |
| Monthly tasks | 2 tasks × 6 months | 12 |
| Quarterly tasks | 3 tasks × 2 quarters | 6 |
| Yearly tasks, done inside the period | 6 tasks × 1 | 6 |
| Hires | 9 people × 3 records (check, sign-off, access) | 27 |
| Leavers | 4 people × 1 | 4 |
| Total, before code changes and customer notices | | 55 |

55 records in 26 weeks is about two a week. That is little work if somebody owns it and a bad month if nobody looks before September. Put the 24 calendar entries into a shared calendar with a named person on the first day.

Real reports list more controls than this. In a [KPMG set of 82 reports](https://assets.kpmg.com/content/dam/kpmgsites/nl/pdf/2026/soc2-benchmark-executive.pdf.coredownload.inline.pdf), the middle half had 76 to 118. One reason is counting: a single task here, such as protecting laptops, often becomes three or four controls (encryption, screen lock, updates). SOC 2 Auditors maps [82 example controls](https://soc2auditors.org/insights/soc-2-controls/) to the criteria if you want the long version.

## What can wait

- **Extra categories.** Start with security unless a contract asks for more. Each added category brings its own criteria, and all of them have to be met.
- **A second framework.** Finish one report first. Much of the proof can be used again if period, systems and people match.
- **Software.** Do the set-up tasks and the policies before you buy. After that you know which systems it has to connect to. Then compare [SOC 2 platforms](https://complianceresearchlab.com/soc-2-compliance/) by what their first plan leaves out.

These should not wait: hiring the audit firm, multi-factor login and the first access review. They take the longest to repair if they go wrong.

## Before the period starts

1. Every task has one name, not a team.
2. The yearly tasks have a date inside the period.
3. The first access review and the first restore test have been done once as practice.
4. Tools without the main login are on a list.
5. The audit firm has seen the scope and the policies.
6. You know which lists you will export on the day after the period ends.

If two of the six are open, move the start by a month. The [observation period](https://complianceresearchlab.com/soc-2-compliance/type-2/) counts from the first day, including the days on which a control did not work yet.
