Hello everyone. Let’s put on our product-building hats.

As a designer, I don’t just draw screens. I build systems. But before I open Figma, and before an engineer writes a single line of code, we need a map. In the SaaS world, that map is the **PRD**.

Here is the breakdown of what it is, why it matters, and what goes inside.

***

### 1. What is a PRD? (Product Requirements Document)

A PRD is the **Single Source of Truth** for a specific feature or product.

Think of building software like building a skyscraper. You don’t just bring a pile of bricks and tell the construction crew to "make it look cool." You need blueprints, structural calculations, and safety regulations.

The PRD is that blueprint. It translates high-level business goals ("We need to increase revenue") into specific, executable instructions for the design and engineering teams ("We need a one-click checkout flow that accepts Apple Pay").

**In short:** It tells the team **what** we are building, **who** we are building it for, and **why** it matters.

***

### 2. What makes a "Good" PRD?

I have seen hundreds of PRDs. The bad ones are vague lists of wishes. The good ones are strategic tools. A good PRD separates **problem space** from **solution space**.

*   **It creates alignment, not just instructions.** A good PRD explains the *context*. If I know *why* we are building a feature, I can design a better solution than what was asked for.
*   **It defines "Done."** It includes clear acceptance criteria. There is no debate at the end about whether the feature works or not.
*   **It addresses the "Unhappy Path."** Bad PRDs only describe what happens when everything goes right. Good PRDs describe what happens when the user has no internet, when the credit card fails, or when the data is missing (Edge cases).
*   **It represents a negotiation.** It balances what the user wants (UX), what the business needs (Viability), and what the developers can actually build (Feasibility).
*   **It is a living document.** It evolves as we uncover technical constraints or user insights during the design phase.

***

### 3. The Anatomy of a Stellar PRD

If you are writing or reading a PRD, these are the essential blocks. If any are missing, you are likely heading toward "Scope Creep" or a bad user experience.

#### A. The Header (Meta Data)
*   **Feature Name:** (e.g., "Team Permissions Upgrade")
*   **Status:** Draft, In Review, Ready for Dev, Released.
*   **Owner:** Who is the Product Manager responsible?
*   **Target Release Date:** When does this need to ship?

#### B. Problem Statement & Background
*   **The "Why":** What pain point are we solving?
*   **Data/Insight:** "We noticed 40% of users drop off at this step." Or "Support tickets regarding billing increased by 20%."
*   **Business Goal:** Are we trying to increase retention? Drive upgrades? Reduce churn?

#### C. User Personas (Who)
*   Specific roles. In SaaS, this is critical.
*   *Example:* "This feature is for the **Admin User**, not the **Viewer**. The Admin needs to see the settings cog; the Viewer should not even know it exists."

#### D. User Stories (Jobs-to-be-Done)
The format usually looks like this:
> *As a [User Role], I want to [Action], so that I can [Benefit].*
*   *Example:* "As a Marketing Manager, I want to export analytics to CSV, so that I can present weekly reports to my VP."

#### E. Functional Requirements (The Logic)
This is the meat of the document for developers.
*   **Inputs:** What data is the user entering?
*   **Behavior:** What happens when they click the button?
*   **Outputs:** What does the system return?
*   **Permissions:** Who is allowed to do this?

#### F. Non-Functional Requirements (The Constraints)
*   **Performance:** "Search results must load in under 200ms."
*   **Scalability:** "Must support up to 50,000 concurrent users."
*   **Compatibility:** "Must work on Mobile Safari and Desktop Chrome."

#### G. UX/UI Requirements (The Experience)
*   **This is where I come in.** The PRD links to the design files (Figma).
*   **States:** It must explicitly list requirements for:
    *   *Empty State:* What does the screen look like before data exists?
    *   *Loading State:* Skeletons? Spinners?
    *   *Error State:* What happens if the API fails?
    *   *Success State:* How do we celebrate the action?

#### H. Analytics & Success Metrics
*   How will we know this was successful?
*   *Example:* "We track the conversion rate of the 'Sign Up' button. Success = >5% conversion."

#### I. Out of Scope (The "No" List)
*   Equally important as what we *are* building is what we are *not* building right now.
*   *Example:* "We are building the CSV export, but **PDF export is out of scope** for this release." (This saves the team from distractions).

***

### A Designer's Advice to Students

When you enter the industry, do not treat the PRD as a set of handcuffs. Treat it as a hypothesis.

If you read a PRD and think, *"This user flow is going to cause high cognitive load,"* or *"This requirement conflicts with our design system patterns,"* it is your job to challenge it.

**The best products are built when Design, Product, and Engineering refine the PRD together.**