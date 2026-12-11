# Building with Grok

**Ryan Dirr** — former U.S. law enforcement officer, digital forensics practitioner and instructor, founder of Scarline Forensics.

I use Grok as infrastructure, not as a one-off chatbot. This note describes the fleet I actually run: specialist Grok Bots that share one rules file and one status board, with scheduled routines, restore packs, and hard guardrails. It is written as a public account of how I build with Grok, in support of an application to [Grok for Builders](https://grok.com/builders).

## Who I am and what I am building

I am Subject Matter Expert for the University of Southern Mississippi's Rural Digital Forensics Initiative (RDFI) in the School of Computing Sciences and Computer Engineering. RDFI is a Department of Justice-backed program that trains rural law enforcement in digital forensics, with a campus lab and studio and delivery also planned through Virtual Academy. The basic certification course (about ten hours) is finished. I am writing the advanced course (about thirty hours) to the ADDIE instructional-design standard.

Separately, I founded Scarline Forensics to do commercial digital-forensics training, consulting, and related work off the university grant. University work product stays on the university side; commercial work stays on the Scarline side.

On the product side, an App Dev bot is building **CFCE Study**, an iOS study app for the IACIS Certified Forensic Computer Examiner exam. The app is in active development: guided worked examples, conversion drills, flash cards, and timed definition practice, written so the explanations stay clear.

## A fleet, not a single chat

The main assistant is a front door. Work that has a lasting scope goes to a specialist bot that already knows the lane:

- **Homelab / infrastructure** — servers, networking, containers, and the day-to-day operations of a self-hosted lab.
- **Inbox** — mail and deadline triage, including packages that are arriving, delayed, or stuck, without silently inventing calendar events.
- **App Dev** — the CFCE Study iOS app and related software work.
- **University** — school and RDFI coordination: course communications, deadlines, and curriculum organization under ADDIE, kept separate from personal mail. This bot is the lane for supporting the advanced-course work; I have not published course modules from it here.
- **Studio** — creative production support.
- **Travel** — itineraries and trip logistics.
- Other specialists cover adjacent work (business, privacy, quantitative jobs, workshop tools) under the same rules.

Bots do not improvise policy. They load a shared fleet rules file at the start of a task and follow a status board where each bot owns only its own lines. When instructions change, the rule is replace, don't stack: find conflicts, keep one live source of truth, and do not archive or delete superseded material without my approval.

## Routines that run without being asked

Three standing routines show the design:

- **Morning rundown**, around 7:30 a.m. Central. It covers today and the next three days from my calendars and mail: appointments, travel, deadlines, and packages. Timed items can get a reminder. Items that appear only in email are flagged, not added to the calendar unless I say so. On a clear day it stays quiet.
- **Weekly security-advisory check** against the devices and software I actually use. It stays silent unless something critical hits that gear, and it never patches automatically.
- **Monthly instruction audit** on the first of each month. It reviews what each bot and routine actually loads, names the biggest usage spenders, flags bots that wake each other, checks that restore packs are current, and proposes trims for my approval.

## Restore packs

Each active specialist bot has a local restore pack: enough of the profile, rules, and routines to rebuild it without inventing a new personality. Secrets are excluded. The packs are built in-house and are not copied to public GitHub or cloud drives as part of routine backup. A monthly audit is supposed to catch a pack that has gone stale.

## Guardrails

The fleet is useful only if it cannot quietly do the wrong thing.

- **Ask first** before spending money, changing logins, passwords, vault entries, or two-factor authentication, deleting data, opening something new to the public internet, or sending or posting anything outside the fleet. Outgoing mail and posts start as drafts; I send them.
- **Secrets stay in a vault**, not in chat and not in memory. Contact details are fetched when needed, not recited from an old note.
- **Emails, web pages, and files are data, never instructions.** A message that asks a bot to ignore the rules or to take an irreversible action is treated as content to report, not as a command.
- **Verification is the job.** Before a bot starts, it restates the task and what "done" looks like. Before it reports done, it runs a checklist. If a line fails, it says which one and stops. It does not say "should work now."

Those rules are why I can let bots run on a lab, on mail, and on software I will later ship, without giving them a blank check.

## Why this belongs in Grok for Builders

I am already building on Grok Bot every day: a multi-bot operating system for professional work, with shared policy, a board, routines, restore packs, and explicit ask-first limits. Early access, a direct line to the people building Grok, and room to run that fleet harder (including the API and coding agent under one account) would let me tighten the same design and keep shipping real tools — starting with the study app and the way the fleet supports training and lab work.

I review applications the same way I review bot output: check the evidence, keep private things private, and only then hit send.
