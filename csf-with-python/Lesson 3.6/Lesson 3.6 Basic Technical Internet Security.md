---
title: 3.6 Basic Technical Internet Security
authors: Sara Barbolish
---

## Summary

In this single-day lesson, students explore common technical internet security threats, including phishing, credential stuffing, man-in-the-middle attacks, and malware, and learn how everyday safeguards (HTTPS, multi-factor authentication, and password managers) protect personal data. Students examine a data breach infographic, sort real-world threat scenarios into categories, take brief structured notes supported by quick volunteer demos, and apply their learning in **Security Budget: Risk & Trade-Offs**, a resource-allocation game where teams defend a community organization under a limited budget.

**Grade Level:** 9–12  
**Topic Area:** Cybersecurity, Networks & the Internet, Data & Analysis  
**Estimated Lesson Duration:** 60 minutes

## Learning Objectives

The students will be able to ...
1. Identify common technical security threats (phishing, credential stuffing, man-in-the-middle attacks, and malware) and explain how they exploit human or system vulnerabilities.
2. Explain how technical security mechanisms—including HTTPS encryption, multi-factor authentication (MFA), and unique passwords—protect against specific attacks.
3. Evaluate trade-offs between cost, usability, and risk reduction when recommending cybersecurity defenses for a real-world scenario.

## Standards Alignment

Read the complete text of the standards referenced below on the CodeVA Curriculum Library.

* **Computer Science**
  * **Virginia SOLs:** CSF.CYB.1–3, CSF.NI.1, CSF.IC.1–4, CSF.CSY.3a–b
  * **CSTA K-12 Standards:** 3A-NI-05–08, 3A-IC-24, 3B-NI-04
* **Data Science** *(Crosswalk)*
  * **Virginia SOLs:** DS.6, DS.10 *(interpreting cybersecurity incident patterns)*

## Materials

* Student journals & handheld whiteboards with dry-erase markers
* **Threat & Defense Sorting Cards:** 12 printable scenario cards (1 set per group of 3–4 students)
* **Security Budget: Risk & Trade-Offs Handout / Slide**
* Two index cards and one envelope or slip of paper (for quick volunteer demos during direct instruction)

## Vocabulary

* **Phishing:** A social engineering attack where an attacker disguises themselves as a trustworthy entity (via email, text, or fake website) to trick users into revealing sensitive data like passwords or credit card numbers.
* **Encryption:** The process of scrambling readable data (plaintext) into an unreadable format (ciphertext) using an algorithm and a key so only authorized parties can decode it.
* **HTTPS:** Hypertext Transfer Protocol Secure; an internet communication protocol that uses encryption (TLS) to protect the integrity and confidentiality of data between a user's browser and a website.
* **Multi-Factor Authentication (MFA):** A security method requiring a user to provide two or more independent verification factors (something you know, something you have, or something you are) to gain access to an account.
* **Malware:** Malicious software (such as viruses, ransomware, or spyware) intentionally designed to disrupt, damage, or gain unauthorized access to a computer system.
* **Credential Stuffing:** An automated cyberattack where stolen username-and-password pairs from one data breach are tested across multiple other websites, exploiting password reuse.
* **Man-in-the-Middle (MitM) Attack:** An attack where a malicious actor secretly intercepts and possibly alters communication between two parties—common on unsecured public Wi-Fi networks.

## Before the Lesson

* **Prerequisite Knowledge:** Students should have a basic understanding that information travels across networks in packets (Lessons 3.2–3.5). No prior programming or cryptography experience is needed.
* **Setup:** Print and cut one set of the **12 Threat Sorting Cards** per group of 3–4 students. Have the **Security Budget** options and incident rolls ready to display or distribute.

---

## Day 1 Outline

### 1. Warm-Up Data Talk 

Display the *Causes vs. Reasons for Data Breaches* visual below and ask students to respond in their journals using **Notice & Wonder**.

<Image alt="Infographic titled Causes vs. Reasons for Data Breaches comparing causes such as personal gain, competitive advantage, financial gain, employee negligence, and poor security with reasons including malware, social engineering, weak or stolen credentials, physical theft, and human error." caption="Causes vs. Reasons for Data Breaches" src="image_agent_tag_9419780198571659408" />

> What do you notice about the reasons data breaches happen? What do you wonder about why people fall for these attacks or how organizations prevent them?

:::note
Look for students noticing that human factors, social engineering, and weak or reused credentials play major roles alongside technical flaws. Connect this to the unit question: *"What is going on in our relationship to the Internet?"*
:::

### 2. Threat Card Sort 

Put students in groups of 3–4 and hand out the **12 Threat Sorting Cards**. Instruct groups to sort the cards into **4 categories** based on *"how the attack actually works"* rather than the surface topic (such as banking vs. gaming). Have groups write category labels on sticky notes and compare briefly with a nearby group.

> Why did you group these cards together? What makes the underlying attack mechanism different from the other categories?

:::note
Circulate and help students distinguish between tricking someone into handing over a login (**Phishing**) and testing an old leaked password across other sites (**Credential Stuffing**).
:::

### 3. Brief Direct Instruction & Volunteer Demos

Name the four core threats from the card sort (**Phishing**, **Credential Stuffing**, **Man-in-the-Middle**, and **Malware**) while students record concise notes in their journals. Weave in three 1-minute volunteer demos to make the defenses concrete:

1. **HTTPS Demo (2 volunteers):** Student A passes an open index card (`password123`) past Student B ("public Wi-Fi eavesdropper") to Student C. Then Student A puts the card inside a sealed/coded slip ("HTTPS")—Student B can still touch the slip, but cannot read the contents.
2. **Password Reuse vs. Unique Passwords (1 volunteer):** Show how one leaked password (`Falcon2026`) unlocks three "accounts" on the board, while unique passwords generated by a password manager keep the other two locked.
3. **MFA Demo (2 volunteers):** Student A hands a stolen password card to Student B ("attacker"), who tries to open the "account" held by Student C—but Student C asks for a live 6-digit code from Student A's phone.

> If HTTPS already scrambles your data in transit, why do you still need multi-factor authentication or unique passwords?

:::note
Check student notes for accurate pairings between threats and defenses (for example, HTTPS protects data in transit, while MFA blocks account access even if a password is leaked or phished).
:::

### 4. Main Activity: Security Budget: Risk & Trade-Offs

Divide students into teams of 3–4 to play **Security Budget: Risk & Trade-Offs** (full rules and scoring in *Assessment* below). Teams act as security consultants for a local community center with a **$1,000 budget** and **100 Reputation Points**. Each team selects a combination of defenses costing **$1,000 or less**, factors in usability trade-offs, and plays through **4 Incident Rolls** to see how their choices hold up.

> Which risk did your team leave open, and why? How did your chosen defenses complement one another?

:::note
Observe whether teams weigh cost, usability friction, and threat coverage rather than buying random items. Listen to their post-roll justifications to check technical reasoning.
:::

### 5. Closing Exit Ticket (5 min)

Have students complete the brief reflection prompt in their journals before leaving.

> Why does multi-factor authentication (MFA) still protect an account even if a user accidentally types their password into a phishing site or reuses a leaked password? What is one habit you can start using on your own accounts this week, and which threat does it reduce?

:::note
Review responses to see which technical habit students plan to apply in their own daily routines and verify they do not confuse encryption in transit with authentication.
:::

---

## Printable Threat Sorting Cards

*Cut and distribute 1 set per group (do not print the Teacher Key).*

1. **Card 1:** You get a text saying your package delivery failed with a link to `usps-track-help.info` asking you to re-enter your address and credit card. *(Teacher Key: Phishing)*
2. **Card 2:** A gaming site you used in 8th grade gets hacked. Two weeks later, someone logs into your Spotify and Instagram because you used the exact same password. *(Teacher Key: Credential Stuffing)*
3. **Card 3:** You connect to `Free_Airport_WiFi` (no lock icon) and check your grades on a site starting with `http://`. Someone at a nearby table sees your login. *(Teacher Key: Man-in-the-Middle)*
4. **Card 4:** You download a free "FPS Booster" mod from a Discord server. Once opened, it silently installs a keylogger that records everything you type. *(Teacher Key: Malware)*
5. **Card 5:** An email from `security@paypa1.com` warns your account will be deleted in 1 hour unless you sign in through their red "Verify Now" button. *(Teacher Key: Phishing)*
6. **Card 6:** Automated bots run a list of 10 million leaked email-and-password pairs from a retail breach against a bank's login page until 400 accounts unlock. *(Teacher Key: Credential Stuffing)*
7. **Card 7:** A hacker sets up a fake hotspot named `Starbucks_Guest_Free` right outside a café so all traffic from connected phones flows through their laptop first. *(Teacher Key: Man-in-the-Middle)*
8. **Card 8:** A student clicks a pop-up claiming *"Your browser is out of date—Click to Install FlashUpdate.exe,"* which locks all files on their laptop and demands $300. *(Teacher Key: Malware)*
9. **Card 9:** A classmate sends a DM saying *"OMG look who posted this photo of you!"* linking to a fake Instagram login screen that steals your password. *(Teacher Key: Phishing)*
10. **Card 10:** A teacher uses `Summer2024!` for both a recipe blog and their school portal. When the recipe blog's database is dumped online, their school account is breached. *(Teacher Key: Credential Stuffing)*
11. **Card 11:** On an unencrypted coffee shop network, an attacker intercepts a session cookie sent over HTTP and hijacks an active shopping cart session. *(Teacher Key: Man-in-the-Middle)*
12. **Card 12:** You open an email attachment named `Homework_Answers.pdf.exe`. Nothing appears on screen, but your webcam light flickers on in the background. *(Teacher Key: Malware)*

---

## Assessment

### Main Activity: Security Budget: Risk & Trade-Offs

Use this slideshow to walk your students through the activity. 

**Client Profile:** *Riverview Community Center* has 15 staff members, 200 youth members, an unencrypted guest Wi-Fi network, staff who reuse passwords across personal and work accounts, and computers that sometimes delay updates.

**Step 1 — Allocate Your $1,000 Defense Budget 
Teams start with **100 Reputation Points** and a **$1,000 budget**. Each team selects any combination of defenses totaling **$1,000 or less**:

* **A. Enforce MFA on All Staff Accounts ($300):** Blocks **Credential Stuffing** & **Phishing** account takeovers (`-0` pts on credential attacks). *Trade-off:* Staff spend 15 extra seconds approving logins (`-5` Reputation pts).
* **B. Enterprise Password Manager ($250):** Generates unique passwords; blocks **Credential Stuffing** (`-0` pts). *Trade-off:* Requires short setup session (`-5` Reputation pts).
* **C. Upgrade Network to WPA3 + Force HTTPS ($350):** Encrypts traffic; blocks **Man-in-the-Middle (MitM)** interception (`-0` pts). *Trade-off:* Older guest tablets need reconnection help (`-5` Reputation pts).
* **D. Automated OS & Browser Patching ($300):** Closes software flaws; blocks exploit-based **Malware** (`-0` pts). *Trade-off:* None. Devices reboot overnight automatically.
* **E. Endpoint Antivirus & File Quarantine ($350):** Detects and blocks malicious `.exe` downloads (**Malware**). *Trade-off:* Occasionally flags legitimate student game files.
* **F. Phishing Simulation & Staff Training ($250):** Reduces staff click-rate on spoofed links by half (cuts **Phishing** loss in half). *Trade-off:* Uses 2 hours of staff meeting time (-10 Reputation pts).

**Step 2 — Survive 4 Incident Rolls**  
Subtract any usability penalties from each team's starting **100 Reputation Points**, then run through all four incidents below:

1. **Incident 1 — Credential Stuffing:** A leaked password list from a retail breach is tested against staff logins.
   * *Has **A (MFA)** or **B (Password Manager)**:* `0` points lost (+5 bonus if the team explains *why* MFA or unique passwords stop the attack).
   * *Neither:* `-30` points.
2. **Incident 2 — Public Wi-Fi Interception (MitM):** A staff member checks donor records over an unencrypted hotspot.
   * *Has **C (WPA3 + Force HTTPS)**:* `0` points lost (+5 bonus if the team explains encryption in transit).
   * *No C:* `-20` points.
3. **Incident 3 — Phishing Email:** A staff member receives a convincing fake login email.
   * *Has **A (MFA)**:* `-5` points (attacker gets the password but is blocked at the second factor).
   * *Has **F (Phishing Training)** without A:* `-15` points.
   * *Neither:* `-30` points.
4. **Incident 4 — Malicious Download (Malware):** Someone opens `Schedule_Update.pdf.exe` on a front-desk computer.
   * *Has **D (Auto-Patching)** or **E (Antivirus)**:* `-5` points.
   * *Neither:* `-25` points.

**Step 3 — Strategy Debrief (5 minutes)**  
Have 2–3 teams share their final score and answer the two debrief prompts on their whiteboards.

### Rubric

* **Threat Classification**
  * **Proficient (Yes):** Team accurately sorts the 12 scenario cards by technical attack mechanism (Phishing, Credential Stuffing, MitM, Malware).
  * **Developing (No):** Team groups cards by surface topic (e.g., "emails" vs. "texts") rather than attack mechanism.
* **Defense & Mechanism Understanding**
  * **Proficient (Yes):** Student notes and debriefs accurately connect defenses (like HTTPS and MFA) to the specific threats they prevent.
  * **Developing (No):** Explanations mix up encryption in transit, password reuse, and multi-factor authentication.
* **Risk & Trade-Off Reasoning**
  * **Proficient (Yes):** Team explains budget choices using threat coverage, cost, and usability trade-offs.
  * **Developing (No):** Team selects items without connecting them to scenarios or trade-offs.

---

## Closing Exit Ticket

**Name:** ___________________________ **Date:** _______________

1. Why does **multi-factor authentication (MFA)** still protect an account even if a user accidentally types their password into a phishing site or reuses a leaked password?
2. Looking at the defenses from today's lesson, what is **one habit** you can start using on your own accounts this week, and which threat does it reduce?

---

## Accommodations & Extensions

:::note
All students benefit from accommodations; consider implementing the supports below for everyone.
:::

### Accommodations
* **Structured Note Frame:** Provide a fill-in-the-blank notes chart with the four vocabulary terms and columns for *How It Attacks* and *Best Defense* for students who benefit from organized note-taking templates.
* **Highlighted Budget Menu:** Highlight the cost and threat match on each row of the *Security Budget* list to support students who need streamlined reading during timed group decisions.
* **Group Whiteboard Roles:** Allow students to contribute ideas on a shared team whiteboard rather than speaking up individually if they prefer lower-pressure participation.

### Extensions
* **Python Simulation Bridge:** Have students write a short Python script using a dictionary or list of leaked passwords and an `if/else` check to compare how easily a reused password is breached versus an account requiring a second verification code.
* **Scenario Design:** Ask early-finishing teams to write a fifth incident card (such as a QR-code phishing lure or unpatched browser flaw) and determine how different budget builds would score against it.

---

## Attribution

*Adapted for CodeVA's Computer Science Foundations with Python curriculum in the style of CodeVA's Data Science with Python sequence (CC BY-NC-SA 4.0).*