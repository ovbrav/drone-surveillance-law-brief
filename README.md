# Drone surveillance law in the US: a brief for builders of aerial AI

Oliver · Dec 12, 2026, revised Dec 21, 2026

## Executive summary

US law still has no single answer to whether a police drone over your backyard is a "search." Instead, builders face a patchwork: old Supreme Court flyover cases, newer digital-privacy rulings, FAA safety rules that say little about privacy, and a growing set of state statutes. As of December 2026:

- **The Supreme Court has never decided a drone case.** The governing precedents are manned-aircraft flyovers from the 1980s (*California v. Ciraolo*, *Florida v. Riley*), which found no search when police looked from public airspace.
- **The trend in digital privacy runs the other way.** *Carpenter* (2018) and *Chatrie* (June 2026) hold that obtaining a person's phone location data from a company is a search, and *Chatrie* says even a short window of it can be. The en banc Fourth Circuit applied *Carpenter* to Baltimore's wide-area aerial surveillance in 2021 and struck it down.
- **State courts are starting to act, unevenly.** Michigan's Court of Appeals called repeated low-altitude drone flights over a home a search in 2021, but that ruling was vacated, and in 2024 the Michigan Supreme Court let the photos in without deciding the question. The same year Alaska's Supreme Court required a warrant for zoom-lens aerial photos of the area around a home, under its state constitution.
- **The FAA regulates safety, not surveillance.** Part 107 and Remote ID govern how drones fly and identify themselves. The long-awaited BVLOS rule (Part 108) missed its December 7, 2026 deadline and is still under White House review; it is a safety rule, and the reporting I found does not expect warrant or retention limits in it.
- **States fill the gap.** Florida, Texas, Virginia and others restrict police or private drone surveillance; Ohio added a narrower warrant rule, for looking inside homes and other places, that took effect in October 2026. Coverage varies widely by state.
- **Police drone programs are scaling fast.** More than 1,000 agencies now hold FAA waivers for drone-as-first-responder flights, with license-plate readers and thermal cameras on board.

**For builders of aerial AI**, the safest design line is to detect objects, scenes and events, not identities. Systems that persistently track or identify individuals are where courts and legislators have most often drawn limits.

*This brief is a student policy analysis, not legal advice.*

## The Fourth Amendment: old flyover rules meet new digital privacy

The Fourth Amendment bars "unreasonable searches," and a search generally needs a warrant. The key question for drones is whether looking down from the air counts as a search at all. Two lines of cases pull in opposite directions.

**The flyover cases say looking from public airspace is not a search.** In *California v. Ciraolo* (1986), police photographed marijuana in a fenced backyard from a plane at 1,000 feet; the Court found no search because any member of the public flying overhead could see the same thing. *Florida v. Riley* (1989) extended this to a helicopter at 400 feet. No opinion had a majority. Justice O'Connor's deciding vote turned on whether the public regularly flies at that height, which leaves open how a drone hovering at 50 feet would be treated. *Dow Chemical v. United States* (1986) allowed aerial photos of an industrial plant but warned that highly sophisticated surveillance equipment might change the answer.

**The digital-privacy cases protect the home's interior and people's location records.** *Kyllo v. United States* (2001) held that pointing a thermal imager at a home to learn about its interior is a search that needs a warrant, because it reveals details that could not otherwise be known without going in. *Carpenter v. United States* (2018) held that police need a warrant to obtain a week or more of historical cell-site location records, because they reveal the "whole of \[a person's\] physical movements." In June 2026, *Chatrie v. United States* extended *Carpenter*. The Court held that obtaining Google location history through a geofence warrant was a search even though it covered only about two hours, and sent the case back to decide whether the warrant was valid. The case did not involve aerial surveillance, so how far it reaches drones is still open.

**The lower courts are applying both lines to aerial surveillance.**

| Year | Case | Court | What it held |
| --- | --- | --- | --- |
| 2026 | *Williamson v. United States* | U.S. Supreme Court | Declined review (Mar. 2026) of a challenge to about ten months of warrantless pole-camera video, leaving long-term camera surveillance unresolved |
| 2024 | *Long Lake Township v. Maxon* | Michigan Supreme Court | Unanimously held that even if repeated drone flights over a wooded private property were an illegal search, the exclusionary rule does not apply in a civil zoning case; did not decide whether it was a search |
| 2024 | *State v. McKelvey* | Alaska Supreme Court | Under the Alaska Constitution, police need a warrant to use an aircraft with a zoom lens or binoculars to look into the area around a home that is hidden from the ground; the case involved a plane, not a drone |
| 2023 | *State v. Stevens* | Ohio Court of Appeals | Drone at 300 to 400 feet that spotted a crashed car in an open field did not need a warrant; one judge disagreed with the drone reasoning and would treat drones over a home differently |
| 2021 | *Leaders of a Beautiful Struggle v. Baltimore Police Dep't* | 4th Circuit (en banc, 8-7) | Baltimore's spy-plane program, which photographed the whole city by day and kept data at least 45 days, was a search under *Carpenter* and violated the Fourth Amendment |
| 2021 | *Long Lake Township v. Maxon* | Michigan Court of Appeals | Repeated, targeted low-altitude drone surveillance of a home's surroundings is a search (vacated in 2022; no longer binding) |

The pattern matters for builders. A single flight that sees what any aircraft could see has usually been held lawful. Low, repeated, targeted flights over a home, magnified views into a yard, and systems that can reconstruct where people went are where some courts have found a search. *Beautiful Struggle* involved manned aircraft and binds only the Fourth Circuit, but its reasoning about wide-area persistent tracking would fit a drone fleet with AI analytics. Courts are now testing the same question on license-plate reader networks: in October 2026 a federal court in Oklahoma held that tracing one vehicle for 30 days through such a database was a search (*United States v. Kyle*), while other courts have upheld plate readers.

## Federal rules: the FAA governs flight, not privacy

The FAA controls how and where drones fly, but its rules contain almost no privacy limits. That split is why privacy law for drones comes mostly from courts and states.

**Part 107 (most commercial and many government flights).** Pilots need a remote pilot certificate. Drones generally stay below 400 feet, within the pilot's visual line of sight, and fly at night only with anti-collision lighting. Since 2021, flights over people and moving vehicles are allowed in defined categories. Anything outside these limits, such as beyond-visual-line-of-sight (BVLOS) flight, needs an FAA waiver. Police and fire agencies can instead fly as public aircraft under Part 91 with an FAA certificate of waiver or authorization, which is how most drone-as-first-responder programs get permission.

**Remote ID (Part 89).** Since September 16, 2023, most drones must broadcast an electronic "license plate"; the FAA used enforcement discretion until March 16, 2024. The broadcast includes the drone's ID, its location, altitude and speed, the control station's location, and a time mark. It does not broadcast the pilot's name, which only the FAA and law enforcement can look up. For builders, Remote ID is also a data source: counter-drone and airspace-awareness tools can read it to tell cooperative drones from unknown ones.

**Part 108 (BVLOS), still not final.** Executive Order 14307 (June 6, 2025) directed the FAA to finalize routine BVLOS rules within 240 days, and the 2024 FAA Reauthorization Act set a deadline that fell on December 7, 2026. The FAA published its proposed Part 108 on August 7, 2025, reopened comments in early 2026, and sent the final rule to White House review on July 10, 2026. Both deadlines passed without a rule. On December 14, POLITICO reported that the Defense Department objects to it and that it could slip into 2027. Until it is published, BVLOS flights, including most police drone programs, still run on individual waivers. It is a flight-safety rule; the reporting I found does not expect warrant or data-retention requirements.

**Federal law leaves most privacy questions to the states.** In *National Press Photographers Ass'n v. McCraw* (5th Cir. 2023), news photographers challenged Texas's drone law. The court held that its limits on surveillance images survive First Amendment review, and that federal aviation law does not preempt its no-fly rules over sites such as prisons and stadiums. The Supreme Court declined review in October 2024. In the Fifth Circuit at least, a state may regulate what drones record.

## State drone surveillance laws: the real rulebook

With the Supreme Court silent and the FAA focused on safety, states set most of the actual limits. At least 44 states have passed some drone law. One July 2026 news report counted 16 with warrant requirements for police drone surveillance; counts differ by method. Many follow the same template: a warrant by default, then a list of exceptions for emergencies, crash scenes and missing persons. They differ on private use, data retention and AI features.

| State | Law | Police warrant rule | Notable for builders |
| --- | --- | --- | --- |
| Ohio | HB 251, signed July 2026, in effect October 6, 2026 (ORC 4561.60 to .64) | Warrant to enter or observe the *interior* of a house or place when an in-person search would need one; nine exceptions, including what the naked eye can see from navigable airspace | Bans lethal weapons on police drones; evidence taken without a required warrant is kept out of criminal cases; flight and surveillance data are public records unless exempt; from October 2030, public bodies may not buy drones from foreign-adversary makers |
| Illinois | Freedom from Drone Surveillance Act, amended by Public Act 103-0101 (2023) | Warrant by default; allows drones at certain outdoor public events with 24-hour posted notice | Bans onboard facial recognition and running drone footage through facial recognition except in narrow emergencies; footage deleted within 30 days (24 hours for events) unless a listed exception applies, such as evidence of a crime; annual public reporting |
| Florida | Fla. Stat. 934.50 | Warrant by default; exceptions include crowds of 50+ under written policy, crime and crash scenes, imminent danger | Private drone imaging of private property or people on it, done to conduct surveillance and without written consent, is a misdemeanor; distributing it is a felony; people can also sue; privacy presumed if not visible from ground level |
| Virginia | Va. Code 19.2-60.1 | Warrant (or administrative warrant) required except listed emergencies, Amber, Senior and Blue Alerts, crash scenes, consent | Unlawfully obtained drone evidence is inadmissible in both criminal and civil cases |
| Texas | Gov't Code ch. 423 | Lists permitted uses rather than a general warrant rule | Bars capturing images of private property or people on it "with intent to conduct surveillance"; upheld against a First Amendment challenge by the 5th Circuit in 2023 |
| California | AB 481 (Gov't Code 7070 et seq.) | No drone-specific warrant rule | Police must publish a use policy and get public approval before acquiring drones and other military equipment, then report annually |

Three things stand out. First, Illinois shows one direction on AI: it bans a specific analytic (face recognition) on police drones while still allowing the drones. Second, Florida and Texas also regulate private operators, so a startup or hobbyist collecting imagery can face liability even when police would not. Third, a "warrant rule" can be narrow. Ohio's covers looking inside a building, not a flight that sees a backyard with the naked eye.

## Police drone-as-first-responder programs

Drone-as-first-responder (DFR) programs launch a drone to a 911 call, often from a rooftop dock, and it often arrives before officers. They have grown from one pilot city to more than 1,000 agencies in about eight years, and growth sped up sharply once the FAA made waivers easier to get in 2025.

- **Chula Vista, California (2018)** started the first FAA-approved DFR program. By May 2026 it had answered more than 25,000 calls. A 2024 WIRED analysis of nearly 10,000 flights found that each passed over about 13 census blocks on average.
- **April to May 2025:** the FAA streamlined BVLOS waivers for public-safety agencies. It approved 410 in the first two months of the new process, and issued more waivers between April 2025 and February 2026 than in the previous seven years combined.
- **By 2026:** more than 1,000 police, fire and emergency agencies held DFR waivers. Some, including the NYPD, are approved for one operator to manage up to four drones.
- **Payloads are getting smarter.** Vendors now sell drones with thermal cameras, 3D mapping and automated license plate readers; Flock's drone can reportedly read a plate from about 2,000 feet.

**Where the legal pressure is.** Two kinds of case have moved. The first is about transparency. In *Castañares v. Superior Court* (Cal. Ct. App. 2023), a newspaper publisher sought Chula Vista drone footage, and the court ruled the city could not label every video an exempt "investigative record." The California Supreme Court declined review in 2024 and again in 2025, a trial judge ordered 25 videos released, and the city was ordered to pay about $499,000 in fees and costs. The second is about flights over homes, and Sonoma County shows both sides of it. One federal suit over its code-enforcement drones (*Meyer v. County of Sonoma*) was dismissed for good in December 2025, partly because no precedent had clearly forbidden warrantless drone surveillance. But in September 2026 the county agency settled a separate ACLU case (*Schmitz v. Permit Sonoma*). It agreed to get a warrant or consent before watching homes by drone except in emergencies, to notify residents, and to delete footage after 30 days. Civil-liberties groups such as the EFF also point to drones sent on low-risk calls and footage that captures backyards and bystanders. I found no federal law that sets a warrant rule, a retention limit, or an AI-use limit for these programs.

## What this means for builders of aerial AI

The law is unsettled, but the direction of these cases is readable. Courts worry about **persistence** (tracking over time), **proximity** (low flights over homes) and **identification** (knowing who someone is). A system designed to avoid all three carries much less legal risk, though it still has to follow each state's rules on capturing images. These are the rules I try to follow in my own projects, which detect and track drones and find people in search-and-rescue footage:

1. **Detect objects and events, not identities.** "Person," "vehicle," "drone" and "smoke" are classes; a name is an identity. Leave out face recognition and cross-flight re-identification of people. Illinois already bans facial recognition on police drones, except in narrow emergencies.
2. **Don't build persistent tracks of people.** Short-lived tracks for safety (a person near a hazard, a missing hiker found) are very different from a history of where someone went. *Carpenter* and *Beautiful Struggle* turned on that long-term record. After *Chatrie*, a short track is not automatically safe either, so keep tracks brief, unlinked to a name, and only for the safety task. Tracking aircraft is a different, much lower-risk problem.
3. **Minimize and expire data.** Keep detections and metadata rather than raw video where possible, blur bystanders, and set a deletion window. Illinois's 30-day and 24-hour rules and Sonoma County's 30-day settlement term are practical benchmarks.
4. **Respect the home.** Use altitude floors, geofences and no-hover zones over residences. Avoid zooming into yards. Florida presumes privacy on private property for people who cannot be seen from the ground, which is a useful design test.
5. **Fly legally and read the sky.** Operate under Part 107 with Remote ID. Counter-drone tools should use Remote ID broadcasts to separate identified drones from unknown ones before raising an alert.
6. **Write down intended and prohibited uses.** Publish model cards that state what the system is for, what it must not be used for, and known failure modes. Log who ran what, and when.
7. **Check the state.** Before any field deployment, check the state's drone statute, especially for private image capture (Florida, Texas) and data rules (Illinois).

The short version: build aerial AI that answers "what is happening here?" and refuses to answer "where has this person been?" I think that is the ethical line, and it is close to where the stricter courts and states have drawn theirs.

## Sources

Status checked December 21, 2026.

**Court cases**

- *California v. Ciraolo*, 476 U.S. 207 (1986); *Florida v. Riley*, 488 U.S. 445 (1989); *Dow Chemical v. United States*, 476 U.S. 227 (1986); *Kyllo v. United States*, 533 U.S. 27 (2001), summarized in [Criminal Legal News, Feb. 2026](https://www.criminallegalnews.org/news/2026/feb/1/modern-drone-surveillance-the-fourth-amendments-blind-spot/)
- *Carpenter v. United States*, 585 U.S. 296 (2018), and *Leaders of a Beautiful Struggle v. Baltimore Police Dep't*, 2 F.4th 330 (4th Cir. 2021) (en banc): [opinion](https://law.justia.com/cases/federal/appellate-courts/ca4/20-1495/20-1495-2021-06-24.html), [ABA Journal](https://www.abajournal.com/news/article/spy-plane-surveillance-violates-the-fourth-amendment-en-banc-appeals-court-rules)
- *Chatrie v. United States*, No. 25-112 (U.S. June 29, 2026): [opinion](https://www.supremecourt.gov/opinions/25pdf/25-112_0am4.pdf), [SCOTUSblog](https://www.scotusblog.com/2026/06/court-rules-that-law-enforcements-use-of-geofence-warrant-was-a-search/)
- *Long Lake Township v. Maxon*, 15 N.W.3d 118 (Mich. 2024): [opinion](https://michbar.org/Portals/0/opinions/supreme/2024/050324/81562.pdf), [Institute for Justice](https://ij.org/press-release/michigan-supreme-court-creates-giant-loophole-for-warrantless-surveillance/), [case history, Harvard Law Review](https://harvardlawreview.org/?p=17341)
- *State v. Stevens*, 2023-Ohio-889 (Ohio Ct. App. 2023): [opinion summary](https://law.justia.com/cases/ohio/fifth-district-court-of-appeals/2023/2022ca0017.html); other lower-court drone cases: [UNC School of Government, Nov. 2025](https://nccriminallaw.sog.unc.edu/2025/11/17/an-update-on-law-enforcement-use-of-drones/)
- *Williamson v. United States*, No. 25-412, cert. denied Mar. 23, 2026: [docket](https://www.supremecourt.gov/docket/docketfiles/html/public/25-412.html), [Cato amicus brief](https://www.cato.org/blog/williamson-v-united-states-brief-ten-months-warrantless-video-surveillance-violates-fourth.md)
- *National Press Photographers Ass'n v. McCraw* (5th Cir. 2023): [opinion](https://law.justia.com/cases/federal/appellate-courts/ca5/22-50337/22-50337-2023-10-23.html), [Yale MFIA on cert denial](https://law.yale.edu/yls-today/news/mfia-case-5th-circuit-rejects-challenge-drones-law-and-supreme-court-denies-review)
- *Castañares v. Superior Court*, 98 Cal.App.5th 295 (2023): [DroneXL, Oct. 2025](https://dronexl.co/2025/10/23/chula-vista-landmark-police-drone-case)
- *State v. McKelvey*, 544 P.3d 632 (Alaska 2024): [opinion](https://law.justia.com/cases/alaska/supreme-court/2024/s-17910.html)
- *Meyer v. County of Sonoma*, No. 24-cv-09056 (N.D. Cal. Dec. 30, 2025): [order](https://www.courthousenews.com/wp-content/uploads/2025/12/meyer-v-sonoma-usdc-ca-ruling.pdf)
- *Schmitz v. Permit Sonoma* settlement, Sept. 2026: [ACLU of Northern California](https://www.aclunorcal.org/?p=37869), [KQED](https://www.kqed.org/news/12098766/sonoma-county-agency-agrees-to-reel-in-drone-program-after-privacy-violations)
- *United States v. Kyle* (N.D. Okla. Oct. 1, 2026) and other plate-reader cases: [Lawfare](https://www.lawfaremedia.org/article/courts-are-striking-down-warrantless-flock-camera-use)

**Federal rules**

- [Remote ID final rule (Federal Register, 2021)](https://www.federalregister.gov/documents/2021/01/15/2020-28948/remote-identification-of-unmanned-aircraft) and [operator compliance enforcement policy (2023)](https://www.federalregister.gov/documents/2023/09/15/2023-20074/enforcement-policy-regarding-operator-compliance-deadline-for-remote-identification-of-unmanned)
- [Executive Order 14307, Unleashing American Drone Dominance (June 2025)](https://www.federalregister.gov/documents/2025/06/11/2025-10814/unleashing-american-drone-dominance)
- [Part 108 BVLOS status timeline (Dec. 2026)](https://uashield.com/guides/part-108-bvlos-status)
- Part 108 deadline and Defense Department objection: [DroneXL, Dec. 7, 2026](https://dronexl.co/2026/12/07/faa-misses-part-108-deadline-white-house-review-150-days/), [DroneXL, Dec. 14, 2026](https://dronexl.co/2026/12/14/pentagon-objects-part-108-bvlos-rule/)
- FAA, [Public Aircraft Operation waiver and authorization FAQ](https://www.faa.gov/uas/public_safety_gov/public_safety_toolkit/Public-Aircraft-Operation-CoW-COA-FAQs-and-Answers.pdf)

**State laws**

- [Florida Stat. 934.50](https://m.flsenate.gov/Statutes/934.50)
- [Virginia Code 19.2-60.1](https://law.lis.virginia.gov/vacode/title19.2/chapter5/section19.2-60.1/)
- [Illinois Public Act 103-0101](https://www.ilga.gov/Legislation/publicacts/view/103-0101)
- [Ohio HB 251 summary](https://www.recordinglaw.com/us-laws/drone-laws/ohio-drone-laws/) and [Officer.com](https://www.officer.com/command-hq/technology/security-surveillance/uav-uas/news/55390576/ohio-law-requires-search-warrants-for-certain-police-drone-searches)
- Ohio Revised Code [4561.61](https://codes.ohio.gov/assets/laws/revised-code/authenticated/45/4561/4561.61/10-6-2026/4561.61-10-6-2026.pdf), [4561.62](https://codes.ohio.gov/assets/laws/revised-code/authenticated/45/4561/4561.62/10-6-2026/4561.62-10-6-2026.pdf), [4561.63](https://codes.ohio.gov/assets/laws/revised-code/authenticated/45/4561/4561.63/10-6-2026/4561.63-10-6-2026.pdf) and [4561.64](https://codes.ohio.gov/assets/laws/revised-code/authenticated/45/4561/4561.64/10-6-2026/4561.64-10-6-2026.pdf)
- State count of 44: [UNC School of Government](https://nccriminallaw.sog.unc.edu/2025/11/17/an-update-on-law-enforcement-use-of-drones/), citing the National Conference of State Legislatures. Count of 16 warrant states: Tech Times, below

**Police drone programs**

- [EFF, Drone as First Responder Programs: 2025 in Review](https://www.eff.org/deeplinks/2025/12/drone-first-responder-programs-2025-review)
- [EFF, Hundreds of DFR Programs Could Soon Be Launched (July 2026)](https://www.eff.org/deeplinks/2026/07/hundreds-drone-first-responder-programs-could-soon-be-launched-across-country)
- [Tech Times, Autonomous Police Drones Reach 1,000 Agencies (July 2026)](https://www.techtimes.com/articles/321472/20260724/autonomous-police-drones-reach-1000-agencies-no-federal-privacy-floor-sight.htm)
- [Reason, on WIRED's analysis of Chula Vista flights (June 2024)](https://reason.com/2024/06/07/police-flew-drones-over-one-california-city-nearly-20000-times-in-6-years/) and [DroneXL, Chula Vista passes 25,000 calls (May 2026)](https://dronexl.co/2026/05/15/chula-vista-pd-dfr-drone-program-25000/)
