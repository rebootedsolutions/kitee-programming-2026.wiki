This is a classic SaaS product design challenge. You have a clear set of user pain points, a highly motivated user base (they are already proposing solutions!), and a messy ecosystem of disjointed tools (personal emails, WhatsApp, university systems). 

As a product designer, my first rule is: **Do not build what users ask for; build what solves their root problems.** 

If we build a new LMS (like a Google Classroom clone) or a custom email forwarding server, we are going to drown in **technical debt** and duplicate tools the university likely already pays for (like Moodle, Canvas, or Microsoft 365). 

Instead, we need to look at the **Jobs-To-Be-Done (JTBD)** and design a lightweight, outcome-driven SaaS solution that bridges the gap between *Admissions*, *IT Provisioning*, and *Student Life*.

Here is how I would synthesize their ideas into a viable, scalable, and user-centric SaaS product strategy.

---

### Phase 1: Diagnosing the Root Causes
1. **The IT Provisioning Gap:** Why are teachers using personal emails? Because the university’s official email generation happens *too late* or isn't synced with the teacher’s class rosters.
2. **The Community Trust Gap:** International students arrive anxious and isolated. A WhatsApp group full of random phone numbers creates high cognitive load and zero psychological safety. They need context (faces, names, countries) to build trust.
3. **The Tool Fragmentation:** Classes use different tools (WhatsApp, Canvas, Zoom, Teams). Students don't need *another* messaging app; they need a **single source of truth** for where those external tools live.

---

### Phase 2: The Product Strategy (The "Cohort Hub")
Instead of building a heavy learning platform, we design a **"Pre-Arrival & Cohort Onboarding Hub."** This platform acts as the connective tissue between being accepted and the first day of class. 

#### 1. The Onboarding Flow (Activation & IT Automation)
**Concept:** The "Magic Link" Onboarding.
When Admissions marks a student as "Admitted," the system sends a magic link to their personal email.
*   **Progressive Disclosure UI:** We don't overwhelm them with forms. 
    *   *Step 1 (The Basics):* Confirm First/Last Name, preferred name, and country of origin.
    *   *Step 2 (The Face):* Upload a profile picture (with simple crop/rotate UI). 
    *   *Step 3 (The Socials):* Opt-in to share a WhatsApp number, LinkedIn, or Instagram. (Crucial: Clear GDPR consent checkboxes for data visibility).
    *   *Step 4 (The Magic):* The system **automatically generates their official student email** (e.g., `firstname.lastname@school.fi`) and provisions their account. 

#### 2. The Cohort Directory (Solving Problem 2)
**Concept:** A visual, searchable "Face-book" (in the literal sense) restricted to their cohort.
*   **Card-Based UI:** Grid of student cards showing Photo, Preferred Name, Country Flag, and Study Program. 
*   **Delightful UX Feature:** "Audio Name Pronunciation." Add a tiny record button so students can record how to say their name. This deeply reduces social friction for international students.
*   **Frictionless Connectivity:** Clicking a student's card reveals their opted-in social links. A "Message on WhatsApp" button uses the `wa.me` API to instantly open a chat with that person, completely bypassing the "who is this number?" problem.

#### 3. The Classroom "Link Tree" (Solving Problem 1 & fragmentation)
**Concept:** We do not build messaging. We build a central router.
*   **For Teachers (Role-based UI):** Teachers see their assigned classes. The system automatically maintains an up-to-date mailing list (e.g., `programming-fall2024@school.fi`) based on the onboarding data. The teacher clicks one button to copy this official email.
*   **For Students:** A "My Classes" dashboard. Instead of an LMS, this is just a beautiful list of links. 
    *   *Course:* Intro to Programming
    *   *Official Comms:* [Link to Moodle/Canvas]
    *   *Student Chat:* [Join WhatsApp Group Button]
    *   *Teacher Email:* [Copy button]

---

### Phase 3: Information Architecture & Multitenancy
To make this scalable (and potentially sellable to other Finnish universities), we must design a strict permissions model.

*   **Admissions/Admin Role:** Sees a dashboard of the funnel. *Invited → Profile Completed → Arrived.* Can resend magic links.
*   **Teacher Role:** Can only see students assigned to their specific classes. Can edit the "Classroom Link Tree" to paste the WhatsApp group link or syllabus link.
*   **Student Role:** Can view the directory, edit their own privacy settings (e.g., "Hide my phone number from directory"), and access class links. 

---

### Phase 4: Validating Before Building (Next Steps)
If I were leading this team, I would stop the developers from writing code today. We need to validate these concepts to avoid building the wrong thing.

1.  **Low-Fidelity Prototyping:** I would map out the Onboarding Flow and Directory in Figma using wireframes.
2.  **Usability Testing:** Run a 30-minute test with 5 current international students and 3 teachers. 
    *   *Hypothesis to test:* Will students voluntarily upload their photos and WhatsApp numbers to a university-branded app?
    *   *Hypothesis to test:* Is a "Link Tree" interface enough for teachers, or do they absolutely demand in-app messaging?
3.  **Check the API Landscape (Tech Alignment):** Speak with the school's IT department. Can we hook into their existing Active Directory/Microsoft Entra to automatically generate those emails upon profile completion? If yes, Problem 1 is solved natively.

### Why this approach wins:
*   **Business Logic:** It reduces IT support tickets (missing emails) and Admissions manual labor.
*   **Psychology:** It turns a sterile "student database" into a welcoming community tool, reducing anxiety for foreigners arriving in Finland.
*   **UX/UI:** It embraces the tools students already want to use (WhatsApp) by acting as a secure bridge to them, rather than forcing them to use a clunky new school messaging system.




***




Here is a structured, professional UX Discovery assignment designed to help your students test our product hypotheses. 

As a product designer, I always remind my team: **"Our goal in user interviews is not to sell our idea. Our goal is to find out if our idea is wrong."** 

This homework assignment will teach your students how to conduct proper, unbiased user research.

***

# UX Research Task: Validating the "Cohort Hub"

### 🎯 The Mission
Before we write a single line of code or draw any high-fidelity screens, we must validate that our proposed solution actually solves the root problems for our users. 

**Your task:** Conduct a 15-to-20 minute Discovery Interview with **at least one teacher** and **two international students**. You will ask them behavioral questions to understand their current pain points, and then get their feedback on our proposed concept.

### 🧠 The 3 Golden Rules for this Assignment
1. **Focus on past behavior, not future promises:** People are terrible at predicting what they *will* do. Ask them what they *actually did* in the past. (e.g., Instead of "Would you use this app?", ask "How did you find your classmates' names last semester?")
2. **Ask open-ended questions:** Never ask questions that can be answered with a simple "Yes" or "No." Always ask "How," "Why," or "Tell me about a time when..."
3. **Embrace the awkward silence:** After you ask a question, wait. Let them think. Do not interrupt them or finish their sentences. 

---

### 📝 Interview Guide: The Student Persona
**Goal:** Understand the friction of arriving in Finland, connecting with classmates, and their boundaries regarding privacy and data sharing.

**Part 1: Discovering Current Behavior (Pain Points)**
*   "Think back to your first two weeks arriving in Finland. Walk me through how you met the people in your class."
*   "Tell me about the WhatsApp or Telegram groups you use for school. How did you get added to them?"
*   "When you look at your class WhatsApp group, how easy or difficult is it to know who is who? Can you give me an example of a time that was frustrating?"
*   "How do you currently find out where the links for your class materials, Zoom calls, or chat groups are located?"

**Part 2: Concept Validation (The Idea)**
*   "Imagine the university sent you a link the day you were accepted. It asked you to upload a photo, your preferred name, and a link to your WhatsApp to create a private 'Class Directory' so you could see your classmates before you arrived. What are your immediate thoughts on that?"
*   "What information would you be *uncomfortable* sharing in a directory like that?" *(Testing for privacy/GDPR concerns)*
*   "If you wanted to message a classmate to ask about homework, how would you prefer to do it?"

---

### 📝 Interview Guide: The Teacher Persona
**Goal:** Understand the administrative nightmare of starting a new semester, managing rosters, and communicating with students who don't have official emails yet.

**Part 1: Discovering Current Behavior (Pain Points)**
*   "Walk me through your exact process for sending the very first welcome message or announcement to a brand new class."
*   "Tell me about a time when a student missed an important email or announcement. Why did that happen?"
*   "When you have international students who just arrived, how long does it usually take for them to get their official school email working? How do you handle communication before then?"
*   "Students mentioned they use WhatsApp groups. Do you interact with those? Why or why not?"

**Part 2: Concept Validation (The Idea)**
*   "We are exploring a concept where students fill out a profile before they arrive, and the system automatically generates a single, official email list for your class (e.g., `programming-class@school.fi`). How would that change your workflow?"
*   "If you had a dashboard for your class where you could just paste the link to your Moodle/Canvas and the link to the students' WhatsApp group, would you use it? Why or why not?"
*   "What is the biggest risk or reason this system might fail for you?"

---

### 📊 The Deliverable (How to hand in this homework)
After your interviews, you must synthesize your findings into a **1-page Discovery Report**. Do not just submit the transcript of the interview. Structure your report like this:

1. **Who I Interviewed:** (e.g., 1 IT Teacher, 2 First-Year Business Students from Vietnam and Germany).
2. **Validated Hypotheses:** What did we guess *right*? (e.g., "Teachers confirmed that generating emails takes 3 weeks and they hate it.")
3. **Invalidated Hypotheses:** What did we guess *wrong*? (e.g., "We thought students wanted a new messaging app, but they absolutely do not. They only want to use WhatsApp.")
4. **Surprises & Edge Cases:** What is something new we didn't think about? (e.g., "A student mentioned they go by a completely different English name, so sorting by their legal passport name confuses everyone.")
5. **My Product Recommendation:** Based on these interviews, should we build this idea exactly as planned, change it, or abandon it?