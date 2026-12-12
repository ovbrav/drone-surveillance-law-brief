# Drone surveillance law in the US: a brief for builders of aerial AI

Oliver · Dec 12, 2026

## Executive summary

US law still has no single answer to whether a police drone over your backyard is a "search." Instead, builders face a patchwork: old Supreme Court flyover cases, newer digital-privacy rulings, FAA safety rules that say little about privacy, and a growing set of state statutes. As of December 2026:

- **The Supreme Court has never decided a drone case.** The governing precedents are manned-aircraft flyovers from the 1980s (*California v. Ciraolo*, *Florida v. Riley*), which found no search when police looked from public airspace.
- **The trend in digital privacy runs the other way.** *Carpenter* (2018) and *Chatrie* (June 2026) hold that collecting detailed location data is a search. The en banc Fourth Circuit applied that logic to Baltimore's wide-area aerial surveillance in 2021 and struck it down.
- **Lower courts remain split on drones.** Michigan's Court of Appeals called repeated low-altitude drone flights over a home a search, but the Michigan Supreme Court in 2024 avoided the question and let the photos in anyway.
- **The FAA regulates safety, not surveillance.** Part 107 and Remote ID govern how drones fly and identify themselves. The long-awaited BVLOS rule (Part 108) is still under White House review and is not expected to add privacy limits.
- **States fill the gap.** Florida, Texas, Virginia and others restrict police or private drone surveillance; Ohio added a warrant rule in 2026. Coverage varies widely by state.
- **Police drone programs are scaling fast.** More than 1,000 agencies now hold FAA waivers for drone-as-first-responder flights, with license-plate readers and thermal cameras on board.

**For builders of aerial AI**, the safest design line is clear: detect objects, scenes and events, not identities. Systems that persistently track or identify individuals are where courts, legislators and the public are drawing their limits.

*This brief is a student policy analysis, not legal advice.*

## The Fourth Amendment: old flyover rules meet new digital privacy

The Fourth Amendment bars "unreasonable searches," and a search generally needs a warrant. The key question for drones is whether looking down from the air counts as a search at all. Two lines of cases pull in opposite directions.

**The flyover cases say looking from public airspace is not a search.** In *California v. Ciraolo* (1986), police photographed marijuana in a fenced backyard from a plane at 1,000 feet; the Court found no search because any member of the public flying overhead could see the same thing. *Florida v. Riley* (1989) extended this to a helicopter at 400 feet. Justice O'Connor's deciding vote stressed that the helicopter was where the public routinely flies, which leaves open whether a drone hovering at 50 feet would be treated the same. *Dow Chemical v. United States* (1986) allowed aerial photos of an industrial plant but warned that highly sophisticated surveillance equipment might change the answer.

**The digital-privacy cases say tracking the whole of someone's movements is a search.** *Kyllo v. United States* (2001) held that pointing a thermal imager at a home requires a warrant, because it reveals details of the interior that could not otherwise be seen without entry. *Carpenter v. United States* (2018) held that police need a warrant to obtain historical cell-site location records, because they reveal the "whole of \[a person's\] physical movements." In June 2026, *Chatrie v. United States* reaffirmed and extended *Carpenter*, holding that obtaining Google location-history data through a geofence warrant was a search, and sending the case back to decide whether the warrant was valid.

**The lower courts are applying both lines to aerial surveillance.**

| Year | Case | Court | What it held |
| --- | --- | --- | --- |
| 2026 | *Williamson v. United States* | U.S. Supreme Court | Declined review (Mar. 2026) of a challenge to about ten months of warrantless pole-camera video, leaving long-term camera surveillance unresolved |
| 2024 | *Long Lake Township v. Maxon* | Michigan Supreme Court | Unanimously held that even if repeated drone flights over a rural property were an illegal search, the exclusionary rule does not apply in a civil zoning case; did not decide whether it was a search |
| 2023 | *State v. Stevens* | Ohio Court of Appeals | Drone at 300 to 400 feet that spotted a crashed car in an open field was not a search |
| 2021 | *Leaders of a Beautiful Struggle v. Baltimore Police Dep't* | 4th Circuit (en banc, 8-7) | Baltimore's spy-plane program, which photographed the whole city by day and kept data at least 45 days, was a search under *Carpenter* and violated the Fourth Amendment |
| 2021 | *Long Lake Township v. Maxon* | Michigan Court of Appeals | Repeated, targeted low-altitude drone surveillance of a home's surroundings is a search (later vacated on other grounds) |

The pattern matters for builders. A single flight that sees what any aircraft could see is likely lawful. Low, repeated, targeted flights over a home, or a system that can reconstruct where people went over days or weeks, are where courts have found a search. *Beautiful Struggle* involved manned aircraft, but its reasoning about wide-area persistent tracking applies directly to drone fleets with AI analytics.

## Federal rules: the FAA governs flight, not privacy

The FAA controls how and where drones fly, but its rules contain almost no privacy limits. That split is why privacy law for drones comes mostly from courts and states.

**Part 107 (commercial and government operations).** Pilots need a remote pilot certificate. Drones generally stay below 400 feet, within the pilot's visual line of sight, and fly at night only with anti-collision lighting. Since 2021, flights over people and moving vehicles are allowed in defined categories. Anything outside these limits, such as beyond-visual-line-of-sight (BVLOS) flight, needs an FAA waiver.

**Remote ID (Part 89).** Since September 16, 2023, most drones must broadcast an electronic "license plate"; the FAA used enforcement discretion until March 16, 2024. The broadcast includes the drone's ID, its location, altitude and speed, the control station's location, and a time mark. It does not broadcast the pilot's name, which only the FAA and law enforcement can look up. For builders, Remote ID is also a data source: counter-drone and airspace-awareness tools can read it to tell cooperative drones from unknown ones.

**Part 108 (BVLOS), still not final.** Executive Order 14307 (June 6, 2025) directed the FAA to finalize routine BVLOS rules within 240 days. The FAA published its proposed Part 108 on August 7, 2025, reopened comments in early 2026, and sent the final rule to White House review on July 10, 2026. As of early December 2026 it had not been published, so BVLOS flights, including most police drone programs, still run on individual waivers. Reporting on the draft indicates it will not add warrant or data-retention requirements.

**Federal law leaves privacy to the states.** In *National Press Photographers Ass'n v. McCraw* (5th Cir. 2023), news photographers argued that federal aviation law preempted Texas's drone surveillance law. The court rejected that argument, and the Supreme Court declined review in October 2024. States may therefore regulate what drones record, even though the FAA regulates where they fly.

## State drone surveillance laws: the real rulebook

With the Supreme Court silent and the FAA focused on safety, states set most of the actual limits. At least 44 states have passed some drone law, and reporting in 2026 counted about 16 with warrant requirements for police drone surveillance. Most follow the same template: a warrant by default, then a list of exceptions for emergencies, crash scenes and missing persons. They differ on private use, data retention and AI features.

| State | Law | Police warrant rule | Notable for builders |
| --- | --- | --- | --- |
| Ohio | HB 251, signed July 7, 2026 (ORC 4561.61 to .63) | Warrant to observe a home's interior or anywhere an in-person search would need one; nine exceptions | Bans armed police drones; phases out drones from foreign-adversary makers |
| Illinois | Freedom from Drone Surveillance Act, amended by Public Act 103-0101 (2023) | Warrant by default; allows drones at public events with 24-hour posted notice | Bans onboard facial recognition and running drone footage through facial recognition except in narrow emergencies; footage deleted within 30 days (24 hours for events); annual public reporting |
| Florida | Fla. Stat. 934.50 | Warrant by default; exceptions include crowds of 50+ under written policy, crime and crash scenes, imminent danger | Private drone imaging of people on private property without consent is a misdemeanor; distributing it is a felony; privacy presumed if not visible from ground level |
| Virginia | Va. Code 19.2-60.1 | Warrant (or administrative warrant) required except listed emergencies, Amber/Blue Alerts, crash scenes | Unlawfully obtained drone evidence is inadmissible in both criminal and civil cases |
| Texas | Gov't Code ch. 423 | Lists permitted uses rather than a general warrant rule | Bars capturing images of private property or people on it "with intent to conduct surveillance"; upheld by the 5th Circuit in 2023 |
| California | AB 481 (Gov't Code 7070 et seq.) | No drone-specific warrant rule | Police must publish a use policy and get public approval before acquiring drones and other military equipment, then report annually |

Two things stand out. First, Illinois shows where legislatures are heading on AI: it is the clearest example of a state banning a specific analytic (face recognition) on police drones while still allowing the drones. Second, Florida and Texas also regulate private operators, so a startup or hobbyist collecting imagery can face liability even when police would not.

## Police drone-as-first-responder programs

Drone-as-first-responder (DFR) programs launch a drone from a rooftop dock to a 911 call, often arriving before officers. They have grown from one pilot city to more than 1,000 agencies in about eight years, mostly because the FAA made waivers far easier to get.

- **Chula Vista, California (2018)** started the first FAA-approved DFR program. By 2025 it had flown nearly 20,000 missions with 32 drones; one analysis estimated each flight passes over about 13 census blocks.
- **April to May 2025:** the FAA streamlined BVLOS waivers for public-safety agencies. It approved 410 in the first two months, and issued more waivers between April 2025 and February 2026 than in the previous seven years combined.
- **By 2026:** more than 1,000 police, fire and emergency agencies held DFR waivers. Some, including the NYPD, are approved for one operator to manage up to four drones.
- **Payloads are getting smarter.** Vendors now sell drones with thermal cameras, 3D mapping and automated license plate readers; Flock's drone reads plates from about 2,000 feet.

**Where the legal pressure is.** The main fights so far have been about transparency, not the Fourth Amendment. In *Castañares v. Superior Court* (Cal. Ct. App. 2023), a newspaper won access to Chula Vista drone footage after the court ruled the city could not label every video an exempt "investigative record"; the California Supreme Court declined review in 2024 and again in 2025, and the city was ordered to pay about $499,000 in fees. A 2025 federal suit challenging Sonoma County's drone program was dismissed at the pleading stage, showing how hard it is to sue without proof of specific surveillance. Civil-liberties groups such as the EFF point to drones sent on low-risk calls and footage that captures backyards and bystanders. No federal law sets a warrant rule, a retention limit, or an AI-use limit for these programs.

## What this means for builders of aerial AI

The law is unsettled, but its direction is readable. Courts worry about **persistence** (tracking over time), **proximity** (low flights over homes) and **identification** (knowing who someone is). A system designed to avoid all three is on solid ground in every jurisdiction above. My own projects, which detect and track drones and classify scenes, follow these rules:

1. **Detect objects and events, not identities.** "Person," "vehicle," "drone" and "smoke" are classes; a name is an identity. Leave out face recognition and cross-flight re-identification of people. Illinois already bans facial recognition on police drones, and it is the feature most likely to be restricted next.
2. **Don't build persistent tracks of people.** Short-lived tracks for safety (a person near a hazard, a missing hiker found) are very different from a history of where someone went. *Carpenter*, *Chatrie* and *Beautiful Struggle* all turn on that long-term record. Tracking aircraft is a different, much lower-risk problem.
3. **Minimize and expire data.** Keep detections and metadata rather than raw video where possible, blur bystanders, and set a deletion window. Illinois's 30-day and 24-hour rules are a practical benchmark.
4. **Respect the home.** Use altitude floors, geofences and no-hover zones over residences. Florida presumes privacy for anything not visible from the ground, which is a useful design test.
5. **Fly legally and read the sky.** Operate under Part 107 with Remote ID. Counter-drone tools should use Remote ID broadcasts to separate identified drones from unknown ones before raising an alert.
6. **Write down intended and prohibited uses.** Publish model cards that state what the system is for, what it must not be used for, and known failure modes. Log who ran what, and when.
7. **Check the state.** Before any field deployment, check the state's drone statute, especially for private image capture (Florida, Texas) and data rules (Illinois).

The short version: build aerial AI that answers "what is happening here?" and refuses to answer "where has this person been?" That line is both the ethical one and the one the law is converging on.

## Sources

Status checked December 2026.

**Court cases**

- *California v. Ciraolo*, 476 U.S. 207 (1986); *Florida v. Riley*, 488 U.S. 445 (1989); *Dow Chemical v. United States*, 476 U.S. 227 (1986); *Kyllo v. United States*, 533 U.S. 27 (2001), summarized in [Criminal Legal News, Feb. 2026](https://www.criminallegalnews.org/news/2026/feb/1/modern-drone-surveillance-the-fourth-amendments-blind-spot/)
- *Carpenter v. United States*, 585 U.S. 296 (2018), and *Leaders of a Beautiful Struggle v. Baltimore Police Dep't*, 2 F.4th 330 (4th Cir. 2021) (en banc): [opinion](https://law.justia.com/cases/federal/appellate-courts/ca4/20-1495/20-1495-2021-06-24.html), [ABA Journal](https://www.abajournal.com/news/article/spy-plane-surveillance-violates-the-fourth-amendment-en-banc-appeals-court-rules)
- *Chatrie v. United States*, No. 25-112 (U.S. June 29, 2026): [opinion](https://www.supremecourt.gov/opinions/25pdf/25-112_0am4.pdf), [SCOTUSblog](https://www.scotusblog.com/2026/06/court-rules-that-law-enforcements-use-of-geofence-warrant-was-a-search/)
- *Long Lake Township v. Maxon* (Mich. 2024): [opinion](https://michbar.org/Portals/0/opinions/supreme/2024/050324/81562.pdf), [Institute for Justice](https://ij.org/press-release/michigan-supreme-court-creates-giant-loophole-for-warrantless-surveillance/)
- *State v. Stevens* (Ohio Ct. App. 2023) and other lower-court drone cases: [UNC School of Government, Nov. 2025](https://nccriminallaw.sog.unc.edu/2025/11/17/an-update-on-law-enforcement-use-of-drones/)
- *Williamson v. United States*, No. 25-412, cert. denied Mar. 23, 2026: [docket](https://www.supremecourt.gov/docket/docketfiles/html/public/25-412.html), [Cato amicus brief](https://www.cato.org/blog/williamson-v-united-states-brief-ten-months-warrantless-video-surveillance-violates-fourth.md)
- *National Press Photographers Ass'n v. McCraw* (5th Cir. 2023): [opinion](https://law.justia.com/cases/federal/appellate-courts/ca5/22-50337/22-50337-2023-10-23.html), [Yale MFIA on cert denial](https://law.yale.edu/yls-today/news/mfia-case-5th-circuit-rejects-challenge-drones-law-and-supreme-court-denies-review)
- *Castañares v. Superior Court*, 98 Cal.App.5th 295 (2023): [DroneXL, Oct. 2025](https://dronexl.co/2025/10/23/chula-vista-landmark-police-drone-case)

**Federal rules**

- [Remote ID final rule (Federal Register, 2021)](https://www.federalregister.gov/documents/2021/01/15/2020-28948/remote-identification-of-unmanned-aircraft) and [operator compliance enforcement policy (2023)](https://www.federalregister.gov/documents/2023/09/15/2023-20074/enforcement-policy-regarding-operator-compliance-deadline-for-remote-identification-of-unmanned)
- [Executive Order 14307, Unleashing American Drone Dominance (June 2025)](https://www.federalregister.gov/documents/2025/06/11/2025-10814/unleashing-american-drone-dominance)
- [Part 108 BVLOS status timeline (Dec. 2026)](https://uashield.com/guides/part-108-bvlos-status)

**State laws**

- [Florida Stat. 934.50](https://m.flsenate.gov/Statutes/934.50)
- [Virginia Code 19.2-60.1](https://law.lis.virginia.gov/vacode/title19.2/chapter5/section19.2-60.1/)
- [Illinois Public Act 103-0101](https://www.ilga.gov/Legislation/publicacts/view/103-0101)
- [Ohio HB 251 summary](https://www.recordinglaw.com/us-laws/drone-laws/ohio-drone-laws/) and [Officer.com](https://www.officer.com/command-hq/technology/security-surveillance/uav-uas/news/55390576/ohio-law-requires-search-warrants-for-certain-police-drone-searches)

**Police drone programs**

- [EFF, Drone as First Responder Programs: 2025 in Review](https://www.eff.org/deeplinks/2025/12/drone-first-responder-programs-2025-review)
- [EFF, Hundreds of DFR Programs Could Soon Be Launched (July 2026)](https://www.eff.org/deeplinks/2026/07/hundreds-drone-first-responder-programs-could-soon-be-launched-across-country)
- [Tech Times, Autonomous Police Drones Reach 1,000 Agencies (July 2026)](https://www.techtimes.com/articles/321472/20260724/autonomous-police-drones-reach-1000-agencies-no-federal-privacy-floor-sight.htm)
