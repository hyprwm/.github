
# Contents

- [Requirements](#requirements)
  - [PR](#pr)
  - [Discussions](#discussions)
- [Acceptable AI Use Policy](#acceptable-ai-use-policy)
  - [Disclose it](#disclose-it)
  - [Keep your AI on the leash](#keep-your-ai-on-the-leash)
  - [Be responsible](#be-responsible)
  - [Competency is non-negotiable](#competency-is-non-negotiable)
  - [Penalties and punishments](#penalties-and-punishments)
- [Code of Conduct](#code-of-conduct)
  - [Goal](#goal)
  - [Standards](#standards)
  - [Enforcement](#enforcement)
    - [Reporting incidents](#reporting-incidents)
  - [Enforcement Strategy](#enforcement-strategy)
    - [Correction/Edit](#correctionedit)
    - [Warning/Deletion](#warningdeletion)
    - [Mute](#mute)
    - [Ban](#ban)
  - [Scope](#scope)
- [Vouch](#vouch)
  - [Getting Your Vouch](#getting-your-vouch)
    - [Requirements](#requirements-1)
  - [Maintaining Your Vouch](#maintaining-your-vouch)


# Requirements 

## PR

- Full adherence to the Code of [Conduct](#code-of-conduct).

- Full adherence to the [Acceptable AI Use Policy](#acceptable-ai-use-policy).

- The PR text body format is not optional. Please do not delete it and write your own, as it helps us streamline the review process.

- Do not include AI as a co-author or an assisted-by block in your PR. We have an explicit header for AI disclosure in the PR body where you are expected to disclose in exhaustive detail your AI use, so use that instead.

## Discussions

- Full adherence to the Code of [Conduct](#code-of-conduct).

- Full adherence to the [Acceptable AI Use Policy](#acceptable-ai-use-policy).


## Issues


<!-- TODO: in the sync btw repos stuff, make an exclusion marker thing where are btw keyWord <====> keyWord are to be excluded since only hyprland repo does the discussion -> bug report thing

    keep this issues block since it's a general template and all, but change the body to tell the ppl that you can't open issues so don't bother trying

-->


- Full adherence to the Code of [Conduct](#code-of-conduct).

- Full adherence to the [Acceptable AI Use Policy](#acceptable-ai-use-policy).



# Acceptable AI Use Policy

This is a _whitelist_, which means if your use is not explicitly
allowed here, it is forbidden.


## Disclose it

Disclose any AI usage in your PR. Your disclosure must be detailed and must list all instances of AI use and their extents in each step of the development process. "Used AI to help" is NOT enough.
(If you used it to help you understand the code, say it. If it wrote a part of the patch, say it.)

Not disclosing it, or hiding the extent of AI use destroys your trust and will get you banned.


## Keep your AI on the leash

An AI model must not submit, write the description of, or in any other
way interact with Pull Requests, Issues, Discussions, or any other developer-facing
communication channels. Note that this is not a partial prohibition, but a complete one.

Any AI generated content in the descriptions of the above mentioned channels must be explicitly disclosed, and should be wrapped in a `<details> <summary> </summary> </details>` block so as to make it easier for the development team to read your submission.


## Be responsible

All in all, **you**, the human, are still responsible for your code. If
there is no human in the chain, your submission is invalid.

Make **sure** to review your code and read through it so that you understand
it. If you don't, do **not** submit it. You can use it for your own purposes,
but we don't want to waste our time on doing all the work for you.


## Competency is non-negotiable

If you don't even know the programming language "your" code is written in and/or don't really understand how it works, don't submit it.

It is non-negotiable to understand what you are adding/changing with your PR. This understanding must belong to YOU, and must not come from an LLM.

We assume the author properly understands the design and implementation of their submission and is fully capable of answering questions and explaining every decision in their PR, the logic, the structure, the trade-offs, without any AI assistance.

(Note that this doesn't mean your submission has to be perfect. Errors are not a problem, as long as you can explain the thought process behind them and they didn't come directly from the AI)

The following do not constitute understanding:

- Asking an LLM to explain the codebase or the change to you
- Asking the LLM to justify or clarify code it wrote
- Directing the LLM on function names, variable names, or structure - the logic is still the LLM's
- Reading code the LLM wrote and finding no obvious errors
- Running unit, integration, or E2E tests against LLM-generated code and seeing green

"The AI proposed the logic and wrote the majority of the code, but I supervised it" is not being in the loop. Supervision is NOT authorship. If the LLM proposed the logic, the LLM made the decision, the LLM wrote the code, the LLM explained you why it's good; you being present while all this happened is not a substitute for you making it yourself.

An LLM may help explain concepts to you, or even parts of the code; but YOU must be the one connecting the dots, doing the critical thinking, and planning. Otherwise, you are NOT in the loop and making such a PR WILL be considered a violation of the AI policy.

If you can't guarantee all of these criteria, please open a discussion instead.


## Penalties and punishments

For minor offenses, e.g. submitting code you do not fully understand,
we may let you off with a warning.

For major offenses, e.g. a fully autonomous AI agent, AI-generated PR descriptions,
AI-generated tickets, we will be issuing permanent bans without questions.



# Code of Conduct

## Goal

Our goal is to provide a space where it is safe for everyone to contribute to,
and get support for, open-source software in a respectful and cooperative
manner.

We value all contributions and want to make this organization and its
surrounding community a place for everyone.

As members, contributors, and everyone else who may participate in the
development, we strive to keep the entire experience civil.


## Standards

Our community standards exist in order to make sure everyone feels comfortable
contributing to the project(s) together.

Our standards are:
 - Do not harass, attack, or in any other way discriminate against anyone, including
for their protected traits, including, but not limited to, sex, religion, race,
appearance, gender, identity, nationality, sexuality, etc.
 - Do not go off-topic, do not post spam.
 - Treat everyone with respect.

Examples of breaking each rule respectively include:
 - Harassment, bullying or inappropriate jokes about another person.
 - Posting distasteful imagery, trolling, or posting things unrelated to the topic at hand.
 - Treating someone as worse because of their lack of understanding of an issue.


## Enforcement

Enforcement of this CoC is done by the members of the hyprwm organization.

We, as the organization, will strive our best to keep this community civil and
following the standards outlined above.


### Reporting incidents

If you believe an incident of breaking our standards has occurred, but nobody has
taken appropriate action, you can privately contact the people responsible for dealing
with such incidents in multiple ways:

***E-Mail***
 - `vaxry[at]vaxry.net`
 - `mihai[at]fufexan.net`

***Discord***
 - `@vaxry`
 - `@fufexan`

***Matrix***
 - `@vaxry:matrix.vaxry.net`
 - `@fufexan:matrix.org`
 
We, as members, guarantee your privacy and will not share those reports with anyone.


## Enforcement Strategy

Depending on the severity of the infraction, any action from the list below may be applied.
Please keep in mind cases are reviewed on a per-case basis and members are the ultimate
deciding factor in the type of punishment.

If the matter would benefit from an outside opinion, a member might reach for more opinions
from people unrelated to the organization, however, the final decision regarding the action
to be taken is still up to the member.

For example, if the matter at hand regards a representative of a marginalized group or minority,
the member might ask for a first-hand opinion from another representative of such group.


### Correction/Edit

If your message is found to be misleading or poorly worded, a member might
edit your message.


### Warning/Deletion

If your message is found inappropriate, a member might give you a public or private warning,
and/or delete your message.


### Mute

If your message is disruptive, or you have been repeatedly violating the standards,
a member might mute (or temporarily ban) you.


### Ban

If your message is hateful, very disruptive, or other, less serious infractions are repeated
ignoring previous punishments, a member might ban you permanently.


## Scope

This CoC shall apply to all projects ran under the `hyprwm` organization and all _official_ communities
outside of GitHub.

However, it is worth noting that official communities outside of GitHub might have their own,
additional sets of rules.



# Vouch

## Getting Your Vouch

- As a result of repeated and frequent submissions of low quality AI slop PRs, we require contributors to be vouched before they are able to contribute code to hyprwm.
    - The vouch is valid for all hyprwm repos and is a one time requirement with no time limits.
    - The process is straightforward and simple. Simply read all the requirements in this document and understand what is expected of you, and create a vouch request (discussion) [here](https://github.com/hyprwm/.github/discussions).

### Requirements

- You must completely adhere to the Code of [Conduct](#code-of-conduct).

- You must completely adhere to the [Acceptable AI Use Policy](#acceptable-ai-use-policy).

- You must write the vouch request by yourself, with your own hands, with your own keyboard, and with your own brain. No AI interaction, no matter how small, during this stage is tolerated.

- The PR you are requesting your vouch for **must NOT** be AI written
    - What this means is that the code for your first contribution may NOT be AI generated. Note that AI use in other ways as outlined by the [Acceptable AI Use Policy](#acceptable-ai-use-policy) is still allowed. This is a one time carve-out for first time contributors as this allows us to filter vibe coders, AI sloppers, and individuals that don't have the competencies required to make good contributions more effectively.



## Maintaining Your Vouch

- There are no time limits to the vouch, but be aware that you are expected to comply with the up-to-date contribution guidelines in all your submissions to hyprwm. If you do not, your vouch will be revoked, and depending on the severity of the infraction, you may be added to the denounced list.

