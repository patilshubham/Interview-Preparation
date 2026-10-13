# Staff Engineering & Technical Leadership — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Staff-level engineering scope, technical leadership without authority, decision making, communication, mentoring, cross-team initiative leadership, technical strategy, and organizational influence for senior engineers, Staff engineers, technical leads, and architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and organizational implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering or organizational situation. Questions marked **(Code)** include a snippet or artifact to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on Staff engineering and technical leadership as disciplines; system design, architecture patterns, and Agile/SDLC have separate banks, though cross-references are noted where useful.

---

## Table of Contents

1. [Staff-Level Scope & Career Expectations](#1-staff-level-scope--career-expectations)
2. [Leadership Without Authority](#2-leadership-without-authority)
3. [Problem Framing & Discovery](#3-problem-framing--discovery)
4. [Technical Communication & Decision Making](#4-technical-communication--decision-making)
5. [Technical Proposals & Architecture Decision Records](#5-technical-proposals--architecture-decision-records)
6. [Stakeholder Collaboration & Alignment](#6-stakeholder-collaboration--alignment)
7. [Mentoring, Sponsorship & Growing Leaders](#7-mentoring-sponsorship--growing-leaders)
8. [Code & Design Review Leadership](#8-code--design-review-leadership)
9. [Team Health & Inclusive Collaboration](#9-team-health--inclusive-collaboration)
10. [Cross-Team Initiative Leadership](#10-cross-team-initiative-leadership)
11. [Conflict Resolution & Influence Across Disagreement](#11-conflict-resolution--influence-across-disagreement)
12. [Technical Strategy, Roadmaps & Vision](#12-technical-strategy-roadmaps--vision)
13. [Technical Debt, Risk & Prioritization](#13-technical-debt-risk--prioritization)
14. [Delegation & Decision Authority](#14-delegation--decision-authority)
15. [Incident Leadership & Project Recovery](#15-incident-leadership--project-recovery)
16. [Platform, Standards & Build-Buy Decisions](#16-platform-standards--build-buy-decisions)
17. [Organizational Design, Change & Leverage](#17-organizational-design-change--leverage)
18. [Executive Partnership & Metrics](#18-executive-partnership--metrics)
19. [Staff-Level Failure Modes & Archetypes](#19-staff-level-failure-modes--archetypes)
20. [Personal Operating System & Sustainable Leadership](#20-personal-operating-system--sustainable-leadership)
21. [Code Reading & Situation Analysis](#21-code-reading--situation-analysis)
22. [Scenario-Based Interviews](#22-scenario-based-interviews)

---

## 1. Staff-Level Scope & Career Expectations

**Q1.1 [J]** What does it mean to operate at a Senior level in software engineering, and how does that differ from a mid-level engineer?

**Q1.2 [J]** What is system design, and how does it differ from architecture?

**Q1.3 [M]** What does production ownership mean, and what does an on-call rotation teach you?

**Q1.4 [M]** Why is incident response a leadership skill, and what does a blameless post-incident review reveal about a team?

**Q1.5 [S]** What does clear technical communication look like, and why does it matter more at Staff level than at Senior level?

**Q1.6 [S]** What is Agile product delivery, and how does technical leadership interact with it?

**Q1.7 [S]** What does it mean to lead a project within one team, and what changes when the scope spans multiple teams?

**Q1.8 [J]** What is impact beyond one team, and why is it the defining characteristic of Staff work?

**Q1.9 [J]** What does technical leadership without people management look like, and how do you get things done when no one reports to you?

**Q1.10 [M]** What makes a problem ambiguous, and what makes it cross-cutting?

**Q1.11 [M]** What is long-term system health, and how would you measure it?

**Q1.12 [S]** What is organizational leverage, and how would you create it?

**Q1.13 [S]** What does "outcomes over personal code volume" mean, and how would you know if a Staff engineer is following this principle?

**Q1.14 [S] (Scenario)** A Staff engineer writes more code than anyone else on the team, but no one else is growing.

Follow-up questions:

- **Q1.14.1:** What is wrong with this pattern?
- **Q1.14.2:** How would you change it?

**Q1.15 [S] (Scenario)** A Senior engineer is promoted to Staff but continues to only deliver assigned work.

Follow-up questions:

- **Q1.15.1:** What coaching is needed?
- **Q1.15.2:** How would you measure progress?

**Q1.16 [S] (Scenario)** A Staff engineer cannot go deep on critical technical problems when the team is stuck.

Follow-up questions:

- **Q1.16.1:** What is the risk?
- **Q1.16.2:** How would you address it?

**Q1.17 [L] (Scenario)** You are defining Staff-level scope for a specific role.

Follow-up questions:

- **Q1.17.1:** What would you explicitly exclude?
- **Q1.17.2:** How would you communicate the scope to the organization?

**Q1.18 [L] (Scenario)** You are differentiating Senior and Staff expectations in a career framework.

Follow-up questions:

- **Q1.18.1:** What behaviors would you document?
- **Q1.18.2:** How would you prevent the framework from becoming a checklist?

**Q1.19 [A] (Scenario)** You are governing Staff-level scope and career progression across an organization.

Follow-up questions:

- **Q1.19.1:** What guardrails would you put in place?
- **Q1.19.2:** How would you prevent title inflation?

---

## 2. Leadership Without Authority

**Q2.1 [J]** What is credibility, and how do you build it when you have no formal authority?

**Q2.2 [J]** What is follow-through, and why does it matter more than technical brilliance?

**Q2.3 [M]** What are stakeholder incentives, and how would you learn them without being intrusive?

**Q2.4 [M]** What does "listening before proposing" mean, and why is it counterintuitive for engineers?

**Q2.5 [S]** What is building alignment, and how would you do it across teams that report to different managers?

**Q2.6 [S]** What does "making participation easy" mean, and how would you apply it to a cross-team initiative?

**Q2.7 [S]** What does "respecting decision ownership" mean, and what would you do if you disagreed with the decision owner?

**Q2.8 [S]** When should you escalate, and what should you bring to the escalation?

**Q2.9 [S] (Scenario)** Two teams disagree on an API contract and neither reports to you.

Follow-up questions:

- **Q2.9.1:** How would you move from positions to a decision?
- **Q2.9.2:** What would you do if they still disagreed after your facilitation?

**Q2.10 [S] (Scenario)** A respected principal engineer publicly opposes your proposal.

Follow-up questions:

- **Q2.10.1:** How would you test the disagreement without turning it into a contest?
- **Q2.10.2:** What would you do if their concern turned out to be valid?

**Q2.11 [L] (Scenario)** You are leading without authority across an organization.

Follow-up questions:

- **Q2.11.1:** What patterns would you teach others?
- **Q2.11.2:** How would you scale your influence beyond personal relationships?

**Q2.12 [A] (Scenario)** You are governing leadership without authority across an enterprise.

Follow-up questions:

- **Q2.12.1:** How would you ensure it scales beyond a few individuals?
- **Q2.12.2:** How would you measure effectiveness?

---

## 3. Problem Framing & Discovery

**Q3.1 [J]** What is a user problem, and what is a business problem?

**Q3.2 [J]** What is current state, and what is desired outcome?

**Q3.3 [M]** What are constraints, and how would you identify them?

**Q3.4 [M]** What are stakeholders, and how would you map them?

**Q3.5 [S]** What are success measures, and how would you define them before starting?

**Q3.6 [S]** What are explicit non-goals, and why are they as important as goals?

**Q3.7 [S] (Scenario)** A team is asked to "improve performance" but no one has defined what that means.

Follow-up questions:

- **Q3.7.1:** How would you frame the problem?
- **Q3.7.2:** What questions would you ask first?

**Q3.8 [S] (Scenario)** A problem has many stakeholders with conflicting goals.

Follow-up questions:

- **Q3.8.1:** How would you frame it so that progress is possible?
- **Q3.8.2:** How would you handle a stakeholder who refuses to engage?

**Q3.9 [S] (Scenario)** Your organization asks you to improve developer productivity.

Follow-up questions:

- **Q3.9.1:** How would you discover the highest-leverage constraint before choosing tools?
- **Q3.9.2:** What would you do if the constraint was cultural rather than technical?

**Q3.10 [S]** How do you identify recurring organizational pain, and what signals would you look for?

**Q3.11 [S]** How do you separate symptoms from system causes, and how would you avoid solving the wrong problem?

**Q3.12 [S]** How do you quantify impact when the impact is difficult to measure?

**Q3.13 [S]** How do you test whether a technical solution is needed, and what if the problem is organizational?

**Q3.14 [L] (Scenario)** You are framing an ambiguous problem at the organizational level.

Follow-up questions:

- **Q3.14.1:** What would you do first?
- **Q3.14.2:** How would you build a coalition?

**Q3.15 [A] (Scenario)** You are governing problem framing across an enterprise.

Follow-up questions:

- **Q3.15.1:** How would you prevent teams from solving the wrong problems?
- **Q3.15.2:** How would you measure effectiveness?

---

## 4. Technical Communication & Decision Making

**Q4.1 [J]** What is audience-aware detail, and how would you adjust the same message for engineers, product managers, and executives?

**Q4.2 [J]** What is a clear recommendation, and how would you write one that is easy to act on?

**Q4.3 [J]** What is a reversible decision, and what is an irreversible decision?

**Q4.4 [M]** What are alternatives and trade-offs, and how would you present them without overwhelming the reader?

**Q4.5 [M]** What are assumptions and uncertainty, and how would you state them without undermining confidence?

**Q4.6 [M]** What is evidence, and what is an experiment?

**Q4.7 [M]** What is time-boxing analysis, and why is it important when a decision is blocking progress?

**Q4.8 [S]** What is a decision request, and how would you phrase one that makes it easy for a leader to say yes or no?

**Q4.9 [S]** What is a concise status update, and what would you include and exclude?

**Q4.10 [S]** What is a written record, and why is it important for decisions that outlive the people who made them?

**Q4.11 [S]** What is a decision owner, and why does it matter to name one explicitly?

**Q4.12 [S]** What does "disagree and commit" mean, and how would you practice it when you strongly disagree?

**Q4.13 [S]** When would you revisit a decision, and how would you know that assumptions have changed?

**Q4.14 [S] (Scenario)** Leadership announces a technical direction before consulting affected teams.

Follow-up questions:

- **Q4.14.1:** How would you surface risks while preserving momentum?
- **Q4.14.2:** What would you do if the direction was already public?

**Q4.15 [S] (Scenario)** You believe an executive's deadline creates substantial operational risk.

Follow-up questions:

- **Q4.15.1:** How would you communicate options and consequences?
- **Q4.15.2:** What would you do if the executive disagreed?

**Q4.16 [S] (Scenario)** A decision is blocked because everyone expects consensus.

Follow-up questions:

- **Q4.16.1:** How would you identify the decision owner and close the debate?
- **Q4.16.2:** What would you do if the team still resisted?

**Q4.17 [S] (Scenario)** A decision you opposed is made, and you must support it.

Follow-up questions:

- **Q4.17.1:** How would you disagree and commit without undermining the decision?
- **Q4.17.2:** What would you do if you saw the decision failing?

**Q4.18 [L] (Scenario)** You are leading decision making across multiple teams.

Follow-up questions:

- **Q4.18.1:** What decision-making patterns would you teach?
- **Q4.18.2:** How would you prevent decision paralysis?

**Q4.19 [A] (Scenario)** You are governing decisions across an enterprise.

Follow-up questions:

- **Q4.19.1:** What governance would you put in place?
- **Q4.19.2:** How would you measure effectiveness?

---

## 5. Technical Proposals & Architecture Decision Records

**Q5.1 [J]** What is a problem statement, what are goals, and what are non-goals?

**Q5.2 [J]** What is an Architecture Decision Record, and what problem does it solve?

**Q5.3 [J]** What is decision context, and why is it important?

**Q5.4 [M]** What are options considered, and how many options would you include?

**Q5.5 [M]** What is a recommendation, and how would you justify it?

**Q5.6 [M]** What is the chosen option, and what are consequences?

**Q5.7 [M]** What is status in an ADR, and why does it matter for superseded decisions?

**Q5.8 [S]** What are risks and mitigations, and how would you present them?

**Q5.9 [S]** What is rollout, and what is rollback?

**Q5.10 [S]** What are open questions, and how would you document them?

**Q5.11 [S]** What does it mean to supersede an old decision, and how would you do it without losing history?

**Q5.12 [S] (Scenario)** A technical proposal has no non-goals, and scope expands endlessly.

Follow-up questions:

- **Q5.12.1:** How would you fix it?
- **Q5.12.2:** How would you prevent it from happening again?

**Q5.13 [S] (Scenario)** A proposal recommends a solution but does not explain alternatives.

Follow-up questions:

- **Q5.13.1:** What is missing?
- **Q5.13.2:** Why does this matter to decision makers?

**Q5.14 [S] (Scenario)** A cross-team meeting repeatedly revisits settled questions.

Follow-up questions:

- **Q5.14.1:** Which decision records and facilitation changes would you introduce?
- **Q5.14.2:** How would you handle a team that refuses to follow the ADR process?

**Q5.15 [S] (Scenario)** An old ADR conflicts with current architecture.

Follow-up questions:

- **Q5.15.1:** How would you handle it?
- **Q5.15.2:** What would you do if no one remembers why the decision was made?

**Q5.16 [S]** What does lightweight ADR use look like, and how would you avoid making ADRs a bureaucratic burden?

**Q5.17 [L] (Scenario)** You are writing a technical proposal that needs approval from multiple stakeholders.

Follow-up questions:

- **Q5.17.1:** What would you include?
- **Q5.17.2:** How would you handle a stakeholder who wants a different solution?

**Q5.18 [L] (Scenario)** You are using ADRs across an organization.

Follow-up questions:

- **Q5.18.1:** What would you standardize, and what would you leave to teams?
- **Q5.18.2:** How would you measure their value?

**Q5.19 [A] (Scenario)** You are governing technical proposals and ADRs across an enterprise.

Follow-up questions:

- **Q5.19.1:** How would you ensure quality without slowing teams down?
- **Q5.19.2:** How would you handle teams that resist the process?

---

## 6. Stakeholder Collaboration & Alignment

**Q6.1 [J]** Who is product, and who is engineering management?

**Q6.2 [J]** Who is security, and who is operations?

**Q6.3 [M]** Who are data and platform teams, and who are customer-facing teams?

**Q6.4 [S]** Who are executive sponsors, and how would you work with them?

**Q6.5 [S]** What is one-on-one pre-alignment, and how would you do it without appearing manipulative?

**Q6.6 [S]** What is a working session, and how would you run one that produces a decision?

**Q6.7 [S]** What is a written request for comments, and how would you use it effectively?

**Q6.8 [S]** What is a decision matrix, and how would you use one without oversimplifying?

**Q6.9 [S]** What is time-boxed debate, and how would you facilitate it?

**Q6.10 [S] (Scenario)** A stakeholder refuses to engage until a decision is made.

Follow-up questions:

- **Q6.10.1:** How would you bring them into the process?
- **Q6.10.2:** What would you do if they continued to disengage?

**Q6.11 [S] (Scenario)** Two stakeholder groups have conflicting priorities.

Follow-up questions:

- **Q6.11.1:** How would you align them?
- **Q6.11.2:** What would you do if alignment was not possible?

**Q6.12 [S] (Scenario)** A team agrees in meetings but does not adopt the shared platform.

Follow-up questions:

- **Q6.12.1:** How would you distinguish communication, product fit, incentives, and trust problems?
- **Q6.12.2:** What would you do for each diagnosis?

**Q6.13 [S]** Who is the decision maker, and how would you identify them when it is unclear?

**Q6.14 [S]** Who are contributors, reviewers, affected teams, and operators?

**Q6.15 [S] (Scenario)** A key stakeholder is not engaged and blocks progress later.

Follow-up questions:

- **Q6.15.1:** How would you map and engage them earlier?
- **Q6.15.2:** What would you do if they refused to engage until it was too late?

**Q6.16 [L] (Scenario)** You are collaborating with stakeholders across an organization.

Follow-up questions:

- **Q6.16.1:** What patterns would you establish?
- **Q6.16.2:** How would you handle stakeholders who bypass the process?

**Q6.17 [L] (Scenario)** You are driving alignment across an organization.

Follow-up questions:

- **Q6.17.1:** What techniques would you teach others?
- **Q6.17.2:** How would you handle misalignment between business units?

**Q6.18 [L] (Scenario)** You are mapping stakeholders for a complex initiative.

Follow-up questions:

- **Q6.18.1:** What would you do differently for an enterprise-wide change?
- **Q6.18.2:** How would you ensure no critical stakeholder is missed?

**Q6.19 [A] (Scenario)** You are governing stakeholder collaboration and alignment across an enterprise.

Follow-up questions:

- **Q6.19.1:** What governance would you put in place?
- **Q6.19.2:** How would you measure effectiveness?

---

## 7. Mentoring, Sponsorship & Growing Leaders

**Q7.1 [J]** What is asking guiding questions, and why is it better than giving answers?

**Q7.2 [J]** What is actionable feedback, and how would you give it without demotivating the person?

**Q7.3 [M]** What does it mean to adapt to the engineer's goals, and how would you do it when their goals differ from what the team needs?

**Q7.4 [M]** What is creating ownership opportunities, and how would you do it without setting someone up to fail?

**Q7.5 [S]** What does it mean to avoid creating dependency, and how would you know if you have failed?

**Q7.6 [S]** How would you recognize progress, and how would you do it authentically?

**Q7.7 [S] (Scenario)** A strong Senior engineer wants Staff scope but still solves every problem personally.

Follow-up questions:

- **Q7.7.1:** How would you coach the transition?
- **Q7.7.2:** What would you do if they resisted the feedback?
- **Q7.7.3:** How would you measure whether they are growing?

**Q7.8 [S] (Scenario)** A new technical lead avoids decisions for fear of being wrong.

Follow-up questions:

- **Q7.8.1:** How would you provide support without taking ownership back?
- **Q7.8.2:** What would you do if the team started losing confidence in them?
- **Q7.8.3:** How would you build their decision-making confidence?

**Q7.9 [S]** What is advice, and what is skill development?

**Q7.10 [S]** What is visibility, and what is opportunity?

**Q7.11 [S]** What is advocacy in decision rooms, and how would you do it without appearing to play favorites?

**Q7.12 [S]** What is credit and attribution, and why does it matter?

**Q7.13 [S] (Scenario)** High-visibility work repeatedly goes to the same people.

Follow-up questions:

- **Q7.13.1:** How would you broaden opportunity without risking delivery?
- **Q7.13.2:** What would you do if the same people were also the most capable?
- **Q7.13.3:** How would you measure whether opportunity is fairly distributed?

**Q7.14 [S] (Scenario)** A mentee rejects repeated feedback, and impact is growing.

Follow-up questions:

- **Q7.14.1:** How would you make expectations and consequences clear?
- **Q7.14.2:** What would you do if the behavior continued?
- **Q7.14.3:** How would you balance being supportive with being honest?

**Q7.15 [S] (Scenario)** An engineer's proposal is weak, but owning the project would accelerate their growth.

Follow-up questions:

- **Q7.15.1:** How would you balance coaching and risk?
- **Q7.15.2:** What would you do if the project was critical to the business?
- **Q7.15.3:** How would you structure the project so they can grow while managing risk?

**Q7.16 [L] (Scenario)** You are mentoring engineers across an organization.

Follow-up questions:

- **Q7.16.1:** How would you scale your mentoring beyond a few individuals?
- **Q7.16.2:** How would you build a pipeline of technical leaders?

**Q7.17 [L] (Scenario)** You are growing technical leaders across an organization.

Follow-up questions:

- **Q7.17.1:** How would you delegate ambiguous scope and coach decision making?
- **Q7.17.2:** How would you make yourself non-critical?

**Q7.18 [A] (Scenario)** You are governing mentoring and leadership development across an enterprise.

Follow-up questions:

- **Q7.18.1:** How would you ensure fairness and opportunity for all?
- **Q7.18.2:** How would you measure impact?

---

## 8. Code & Design Review Leadership

**Q8.1 [J]** What is correctness, and what is risk in code review?

**Q8.2 [J]** What does it mean to separate preference from requirement, and why is it important?

**Q8.3 [M]** What does it mean to explain reasoning, and how would you do it without writing a novel?

**Q8.4 [M]** What does it mean to invite alternatives, and why is it important?

**Q8.5 [S]** What does it mean to avoid redesigning everything, and how would you focus review on what matters?

**Q8.6 [S]** What does it mean to resolve blocking disagreements promptly, and how would you do it without steamrolling the reviewer?

**Q8.7 [S] (Scenario)** A design review becomes a redesign session that blocks progress.

Follow-up questions:

- **Q8.7.1:** How would you refocus it?
- **Q8.7.2:** What would you do if the redesign concerns were legitimate?

**Q8.8 [S] (Scenario)** A reviewer blocks a change based on personal preference.

Follow-up questions:

- **Q8.8.1:** How would you resolve it?
- **Q8.8.2:** How would you prevent it from happening again?

**Q8.9 [L] (Scenario)** You are leading design reviews across an organization.

Follow-up questions:

- **Q8.9.1:** What standards would you set?
- **Q8.9.2:** How would you balance speed and quality?

**Q8.10 [A] (Scenario)** You are governing review practices across an enterprise.

Follow-up questions:

- **Q8.10.1:** What governance would you put in place?
- **Q8.10.2:** How would you measure effectiveness?

---

## 9. Team Health & Inclusive Collaboration

**Q9.1 [J]** What is psychological safety, and why does it matter for technical teams?

**Q9.2 [J]** What is clear ownership, and why is it important?

**Q9.3 [M]** What is sustainable pace, and how would you maintain it during a crisis?

**Q9.4 [M]** What is inclusive discussion, and how would you ensure quieter voices are heard?

**Q9.5 [S]** What is credit sharing, and why is it important for Staff engineers?

**Q9.6 [S]** What is blameless learning, and how does it work in practice?

**Q9.7 [S]** What does it mean to raise difficult issues respectfully, and how would you do it?

**Q9.8 [S] (Scenario)** One engineer dominates design discussions, and quieter experts stop contributing.

Follow-up questions:

- **Q9.8.1:** How would you change the interaction?
- **Q9.8.2:** What would you do if the dominant engineer was also the most technically capable?
- **Q9.8.3:** How would you ensure all voices are heard without silencing the strong ones?

**Q9.9 [S] (Scenario)** A team depends on you for every production incident.

Follow-up questions:

- **Q9.9.1:** How would you distribute context and decision authority?
- **Q9.9.2:** What would you do if the team was resistant to taking ownership?
- **Q9.9.3:** How would you measure whether dependency decreased?

**Q9.10 [L] (Scenario)** You are contributing to team health across an organization.

Follow-up questions:

- **Q9.10.1:** What patterns would you establish?
- **Q9.10.2:** How would you measure team health without being intrusive?

**Q9.11 [A] (Scenario)** You are governing team health across an enterprise.

Follow-up questions:

- **Q9.11.1:** What governance would you put in place?
- **Q9.11.2:** How would you handle teams that resist?

---

## 10. Cross-Team Initiative Leadership

**Q10.1 [M]** What is a shared outcome, and why is it important for cross-team work?

**Q10.2 [M]** Who are named owners, and how would you define their responsibilities?

**Q10.3 [S]** What are milestones and dependencies, and how would you track them without creating bureaucracy?

**Q10.4 [S]** What is a decision log, and how would you maintain it?

**Q10.5 [S]** What is a risk register, and how would you use it without it becoming a checkbox exercise?

**Q10.6 [S]** What is an integration plan, and how would you create one?

**Q10.7 [S]** What is operational readiness, and how would you assess it before launch?

**Q10.8 [S]** What are explicit completion criteria, and why are they important?

**Q10.9 [S] (Scenario)** A critical cross-team program is six months late, and status reports remain green.

Follow-up questions:

- **Q10.9.1:** How would you establish reality and reset it?
- **Q10.9.2:** What would you do if the program sponsor resisted your assessment?

**Q10.10 [S] (Scenario)** One dependency team cannot meet your timeline.

Follow-up questions:

- **Q10.10.1:** Would you change scope, create a temporary adapter, add support, or escalate?
- **Q10.10.2:** What would you do if none of those options worked?

**Q10.11 [S] (Scenario)** Teams deliver components on schedule, but the integrated system fails.

Follow-up questions:

- **Q10.11.1:** Which milestones and testing model were missing?
- **Q10.11.2:** What would you change about how the program was structured?

**Q10.12 [S] (Scenario)** A high-profile project lacks a clear owner because several directors sponsor it.

Follow-up questions:

- **Q10.12.1:** How would you establish accountability?
- **Q10.12.2:** What would you do if no one wanted to own it?

**Q10.13 [L] (Scenario)** You are leading a cross-team initiative.

Follow-up questions:

- **Q10.13.1:** What would you do differently for a program that spans the organization?
- **Q10.13.2:** How would you ensure it delivers outcomes?

**Q10.14 [A] (Scenario)** You are governing cross-team initiatives across an enterprise.

Follow-up questions:

- **Q10.14.1:** What governance would you put in place?
- **Q10.14.2:** How would you prevent status blindness?

---

## 11. Conflict Resolution & Influence Across Disagreement

**Q11.1 [S]** How do you clarify the actual disagreement, and what questions would you ask?

**Q11.2 [S]** How do you separate goals from proposed solutions, and why is this important?

**Q11.3 [S]** How do you surface constraints and incentives without putting people on the defensive?

**Q11.4 [S]** How do you test disputed assumptions, and how would you design a small experiment to resolve the disagreement?

**Q11.5 [S]** How do you find reversible experiments, and when would you use one?

**Q11.6 [S]** How do you escalate with options, not complaints, and what would you bring to the escalation?

**Q11.7 [S]** How do you preserve working relationships, and what would you do if the relationship was already damaged?

**Q11.8 [S] (Scenario)** A respected principal engineer publicly opposes your proposal.

Follow-up questions:

- **Q11.8.1:** How would you test the disagreement without turning it into a contest?
- **Q11.8.2:** What would you do if their opposition was based on information you did not have?

**Q11.9 [S] (Scenario)** Two leaders give a team contradictory technical direction.

Follow-up questions:

- **Q11.9.1:** How would you resolve the leadership interface?
- **Q11.9.2:** What would you do if they continued to disagree?
- **Q11.9.3:** How would you protect the team from being caught in the middle?

**Q11.10 [S]** What is steelmanning alternatives, and how would you do it?

**Q11.11 [S]** What does it mean to name shared goals, and why is it important?

**Q11.12 [S]** What does it mean to separate facts, assumptions, and values, and how would you do it?

**Q11.13 [S]** What is documented dissent, and why is it important?

**Q11.14 [S]** What does it mean to commit after decision, and how would you do it?

**Q11.15 [L] (Scenario)** You are resolving conflict across an organization.

Follow-up questions:

- **Q11.15.1:** What patterns would you establish?
- **Q11.15.2:** How would you handle conflict between senior leaders?

**Q11.16 [A] (Scenario)** You are governing conflict resolution across an enterprise.

Follow-up questions:

- **Q11.16.1:** What governance would you put in place?
- **Q11.16.2:** How would you ensure disagreement leads to better decisions?

---

## 12. Technical Strategy, Roadmaps & Vision

**Q12.1 [S]** What is current-state diagnosis, and how would you perform it?

**Q12.2 [S]** What are target capabilities, and how would you define them?

**Q12.3 [S]** What are guiding principles, and how would you use them to make decisions?

**Q12.4 [S]** What are prioritized investments, and how would you prioritize them?

**Q12.5 [S]** What is a sequenced roadmap, and how would you create one?

**Q12.6 [S]** What is an adoption plan, and how would you create one?

**Q12.7 [S]** What are outcome metrics, and how would you measure them?

**Q12.8 [S]** What is a review cadence, and how would you set one?

**Q12.9 [S] (Scenario)** Every team uses a different solution for authentication, telemetry, and deployment.

Follow-up questions:

- **Q12.9.1:** Which capabilities should be standardized first?
- **Q12.9.2:** How would you decide what not to standardize?
- **Q12.9.3:** How would you drive adoption without mandates?

**Q12.10 [S]** What is future capability, and how would you describe it?

**Q12.11 [S]** What is architectural direction, and how would you set it?

**Q12.12 [S]** What is a migration path, and how would you create one?

**Q12.13 [S] (Scenario)** Leadership asks for a three-year technology roadmap in a rapidly changing market.

Follow-up questions:

- **Q12.13.1:** How would you express direction and uncertainty?
- **Q12.13.2:** What would you do if leadership demanded false precision?

**Q12.14 [S] (Scenario)** A vendor product meets most requirements but creates significant lock-in.

Follow-up questions:

- **Q12.14.1:** How would you lead the build-versus-buy decision?
- **Q12.14.2:** What would you do if leadership preferred the vendor for non-technical reasons?

**Q12.15 [S]** What does it mean to focus on outcomes rather than features, and why does it matter?

**Q12.16 [S]** What is near-term detail, and what is long-term direction?

**Q12.17 [S]** What are stopping conditions, and how would you define them before starting?

**Q12.18 [L] (Scenario)** You are creating a technical strategy for an organization.

Follow-up questions:

- **Q12.18.1:** What would you do first?
- **Q12.18.2:** How would you ensure it stays aligned with business goals?

**Q12.19 [L] (Scenario)** You are creating a roadmap for an organization.

Follow-up questions:

- **Q12.19.1:** How would you handle conflicting priorities?
- **Q12.19.2:** How would you ensure it stays connected to strategy?

**Q12.20 [L] (Scenario)** You are creating a technical vision for an organization.

Follow-up questions:

- **Q12.20.1:** How would you get buy-in?
- **Q12.20.2:** How would you ensure it stays relevant?

**Q12.21 [A] (Scenario)** You are governing technical strategy across an enterprise.

Follow-up questions:

- **Q12.21.1:** What governance would you put in place?
- **Q12.21.2:** How would you handle misalignment between business units?

**Q12.22 [A] (Scenario)** You are governing roadmaps across an enterprise.

Follow-up questions:

- **Q12.22.1:** What standards would you set?
- **Q12.22.2:** How would you handle teams that resist?

**Q12.23 [A] (Scenario)** You are governing technical vision across an enterprise.

Follow-up questions:

- **Q12.23.1:** How would you measure success?
- **Q12.23.2:** How would you evolve the vision over time?

---

## 13. Technical Debt, Risk & Prioritization

**Q13.1 [S]** What is business impact, and what is operational impact?

**Q13.2 [S]** What is debt principal, and what is recurring interest?

**Q13.3 [S]** What is risk evidence, and what is change-frequency evidence?

**Q13.4 [S]** What is incremental remediation, and how would you implement it?

**Q13.5 [S]** What does it mean to modernize alongside delivery, and how would you do it?

**Q13.6 [S]** What does it mean to avoid undifferentiated cleanup backlogs, and how would you prioritize?

**Q13.7 [S]** What does it mean to measure improved outcomes, and how would you measure?

**Q13.8 [S] (Scenario)** A modernization proposal promises broad benefits but has no baseline metrics.

Follow-up questions:

- **Q13.8.1:** Which outcomes should be measured before investment?
- **Q13.8.2:** What would you do if the sponsor wanted to skip measurement?

**Q13.9 [S]** What is technical risk, what is delivery risk, and what is operational risk?

**Q13.10 [S]** What is security risk, what is compliance risk, and what is organizational risk?

**Q13.11 [S]** What are early proof points, and how would you create them?

**Q13.12 [S]** What is contingency, and what is rollback?

**Q13.13 [S]** What is an accepted-risk owner, and how would you assign one?

**Q13.14 [S] (Scenario)** An urgent executive request displaces reliability work after repeated incidents.

Follow-up questions:

- **Q13.14.1:** How would you make the trade-off explicit?
- **Q13.14.2:** What would you do if the executive dismissed the reliability concern?
- **Q13.14.3:** How would you protect reliability work from being repeatedly displaced?

**Q13.15 [L] (Scenario)** You are managing technical debt across an organization.

Follow-up questions:

- **Q13.15.1:** How would you balance debt reduction with feature delivery?
- **Q13.15.2:** How would you prevent it from accumulating invisibly?

**Q13.16 [L] (Scenario)** You are prioritizing technical work across an organization.

Follow-up questions:

- **Q13.16.1:** What framework would you use?
- **Q13.16.2:** How would you handle competing priorities between business units?

**Q13.17 [L] (Scenario)** You are managing risk across an organization.

Follow-up questions:

- **Q13.17.1:** How would you balance risk across multiple initiatives?
- **Q13.17.2:** How would you ensure risks are visible and owned?

**Q13.18 [A] (Scenario)** You are governing technical debt and risk across an enterprise.

Follow-up questions:

- **Q13.18.1:** What governance would you put in place?
- **Q13.18.2:** How would you measure effectiveness?

---

## 14. Delegation & Decision Authority

**Q14.1 [S]** How do you match scope to readiness, and what signals would you look for?

**Q14.2 [S]** How do you set clear outcomes and constraints, and what would you include?

**Q14.3 [S]** How do you define decision authority, and how would you make it explicit?

**Q14.4 [S]** What is a checkpoint cadence, and how would you set one without micromanaging?

**Q14.5 [S]** How do you provide context access, and what would you share and what would you hold back?

**Q14.6 [S]** How do you support without takeover, and what would you do if the person was struggling?

**Q14.7 [S]** What is retrospective feedback, and how would you give it?

**Q14.8 [S] (Scenario)** An engineer's proposal is weak, but owning the project would accelerate their growth.

Follow-up questions:

- **Q14.8.1:** How would you balance coaching and risk?
- **Q14.8.2:** What would you do if the project was critical to the business?

**Q14.9 [S]** How do you design a decision meeting, a working meeting, an information meeting, and a relationship meeting?

**Q14.10 [S]** Who are required participants, and how would you decide who to invite?

**Q14.11 [S]** What is a pre-read, and why is it important?

**Q14.12 [S]** What is a time-boxed agenda, and how would you create one?

**Q14.13 [S]** What are recorded decisions and actions, and how would you track them?

**Q14.14 [S]** What does it mean to cancel meetings without purpose, and why is it important?

**Q14.15 [S] (Scenario)** A recurring meeting exists, but no decisions are made.

Follow-up questions:

- **Q14.15.1:** How would you redesign or cancel it?
- **Q14.15.2:** What would you do if attendees resisted the change?

**Q14.16 [L] (Scenario)** You are delegating across an organization.

Follow-up questions:

- **Q14.16.1:** What would you delegate, and what would you keep?
- **Q14.16.2:** How would you ensure accountability without micromanagement?

**Q14.17 [L] (Scenario)** You are designing meetings across an organization.

Follow-up questions:

- **Q14.17.1:** What standards would you set?
- **Q14.17.2:** How would you reduce meeting load without losing alignment?

**Q14.18 [A] (Scenario)** You are governing delegation and decision authority across an enterprise.

Follow-up questions:

- **Q14.18.1:** What governance would you put in place?
- **Q14.18.2:** How would you measure effectiveness?

---

## 15. Incident Leadership & Project Recovery

**Q15.1 [S]** What is clear incident command, and how would you establish it?

**Q15.2 [S]** What does it mean to mitigate before root-cause certainty, and why does it matter?

**Q15.3 [S]** What are parallel workstreams, and how would you coordinate them?

**Q15.4 [S]** What is a communication cadence, and how would you set one?

**Q15.5 [S]** What is a decision log during an incident, and how would you maintain it?

**Q15.6 [S]** What are safe handoffs, and how would you do them across time zones?

**Q15.7 [S]** What is blameless follow-up, and how would you conduct it?

**Q15.8 [S] (Scenario)** During a major outage, senior leaders propose conflicting fixes in the incident channel.

Follow-up questions:

- **Q15.8.1:** How would you preserve incident command?
- **Q15.8.2:** What would you do if they ignored your authority?

**Q15.9 [S] (Scenario)** The immediate mitigation is risky, but customer impact is increasing.

Follow-up questions:

- **Q15.9.1:** How would you frame and authorize the decision?
- **Q15.9.2:** What would you do if the mitigation failed?

**Q15.10 [S] (Scenario)** A post-incident review blames one engineer's deployment.

Follow-up questions:

- **Q15.10.1:** How would you redirect it toward system conditions without avoiding accountability?
- **Q15.10.2:** What would you do if the engineer was genuinely at fault?

**Q15.11 [S] (Scenario)** Corrective actions accumulate after incidents but are rarely completed.

Follow-up questions:

- **Q15.11.1:** How would you connect risk to portfolio priority?
- **Q15.11.2:** What would you do if the team had no capacity for corrective actions?

**Q15.12 [S] (Scenario)** A recurring failure spans three teams, and no one owns the end-to-end path.

Follow-up questions:

- **Q15.12.1:** How would you establish durable ownership?
- **Q15.12.2:** What would you do if no team wanted to own the problem?

**Q15.13 [S]** How do you revalidate the objective, and what would you do if the objective no longer made sense?

**Q15.14 [S]** How do you establish actual status, and what would you do if the team disagreed with your assessment?

**Q15.15 [S]** How do you identify the critical path, and what would you do if the critical path was outside your control?

**Q15.16 [S]** How do you reduce scope, and how would you decide what to cut?

**Q15.17 [S]** How do you reset stakeholder expectations, and how would you handle a stakeholder who refused to accept the new reality?

**Q15.18 [S] (Scenario)** A project should be stopped despite significant sunk cost.

Follow-up questions:

- **Q15.18.1:** How would you build and communicate the case?
- **Q15.18.2:** What would you do if leadership insisted on continuing?

**Q15.19 [S] (Scenario)** You inherit an initiative whose previous leader left and whose decisions are undocumented.

Follow-up questions:

- **Q15.19.1:** What would you do first?
- **Q15.19.2:** How would you rebuild trust with the team and stakeholders?

**Q15.20 [L] (Scenario)** You are leading an incident across an organization.

Follow-up questions:

- **Q15.20.1:** What would you do differently for a multi-service outage?
- **Q15.20.2:** How would you ensure consistent incident leadership?

**Q15.21 [L] (Scenario)** You are recovering a failing project across an organization.

Follow-up questions:

- **Q15.21.1:** What would you do differently for a program versus a project?
- **Q15.21.2:** How would you prevent projects from failing in the first place?

**Q15.22 [L] (Scenario)** You are leading a turnaround.

Follow-up questions:

- **Q15.22.1:** What would you do differently for a technical versus organizational turnaround?
- **Q15.22.2:** How would you prevent future crises?

**Q15.23 [A] (Scenario)** You are governing incident response and project recovery across an enterprise.

Follow-up questions:

- **Q15.23.1:** What governance would you put in place?
- **Q15.23.2:** How would you measure effectiveness?

---

## 16. Platform, Standards & Build-Buy Decisions

**Q16.1 [S]** Who are internal users, and how would you understand them?

**Q16.2 [S]** What is user research, and how would you conduct it for an internal platform?

**Q16.3 [S]** What are paved roads, and how would you build them?

**Q16.4 [S]** What is self-service, and how would you implement it?

**Q16.5 [S]** What is a reliability and support model, and how would you design it?

**Q16.6 [S]** What are adoption and satisfaction metrics, and how would you measure them?

**Q16.7 [S]** What does it mean to avoid mandatory low-value platforms, and how would you prevent it?

**Q16.8 [S] (Scenario)** A platform is technically strong but harder to use than teams' local solutions.

Follow-up questions:

- **Q16.8.1:** How would you treat it as a product?
- **Q16.8.2:** What would you change first?
- **Q16.8.3:** How would you measure whether adoption improved?

**Q16.9 [S] (Scenario)** A proposed enterprise standard solves a problem only two teams have.

Follow-up questions:

- **Q16.9.1:** What evidence would justify or stop it?
- **Q16.9.2:** What would you do if the sponsor insisted on proceeding?

**Q16.10 [S] (Scenario)** A successful platform has become mandatory and stopped responding to users.

Follow-up questions:

- **Q16.10.1:** How would you restore product accountability?
- **Q16.10.2:** What would you do if users had no alternative?

**Q16.11 [S] (Scenario)** Architecture review has become a central bottleneck.

Follow-up questions:

- **Q16.11.1:** How would you replace approvals with appropriate guardrails?
- **Q16.11.2:** What would you do if teams continued to seek approval?

**Q16.12 [S] (Scenario)** Teams keep bypassing an architecture guardrail during urgent work.

Follow-up questions:

- **Q16.12.1:** Is the problem enforcement, usability, ownership, or the guardrail itself?
- **Q16.12.2:** What would you do if the guardrail was genuinely too restrictive?

**Q16.13 [S]** What is strategic differentiation, and how would you assess it?

**Q16.14 [S]** What is capability fit, and how would you evaluate it?

**Q16.15 [S]** What is total cost of ownership, and how would you calculate it?

**Q16.16 [S]** What is vendor viability, and what is lock-in?

**Q16.17 [S]** What is an exit strategy, and how would you create one?

**Q16.18 [S] (Scenario)** A vendor product meets most requirements but creates significant lock-in.

Follow-up questions:

- **Q16.18.1:** How would you lead the build-versus-buy decision?
- **Q16.18.2:** What would you do if leadership preferred the vendor for non-technical reasons?
- **Q16.18.3:** How would you mitigate lock-in if the vendor was chosen?

**Q16.19 [S] (Scenario)** A proposed enterprise standard solves a problem only two teams have.

Follow-up questions:

- **Q16.19.1:** What evidence would justify or stop it?
- **Q16.19.2:** What would you do if the sponsor insisted on proceeding?

**Q16.20 [S] (Scenario)** A strategic technology choice proves wrong after one year.

Follow-up questions:

- **Q16.20.1:** How would you reverse course and retain trust?
- **Q16.20.2:** What would you do if leadership resisted the change?

**Q16.21 [L] (Scenario)** You are building a platform as a product.

Follow-up questions:

- **Q16.21.1:** How would you ensure it meets user needs?
- **Q16.21.2:** How would you avoid creating a platform that becomes a bottleneck?

**Q16.22 [L] (Scenario)** You are driving standardization across an organization.

Follow-up questions:

- **Q16.22.1:** How would you decide what to standardize?
- **Q16.22.2:** How would you handle standards that become outdated?

**Q16.23 [L] (Scenario)** You are making a build-buy-partner decision.

Follow-up questions:

- **Q16.23.1:** What framework would you use?
- **Q16.23.2:** How would you ensure consistency in decision making?

**Q16.24 [A] (Scenario)** You are governing platforms, standards, and build-buy decisions across an enterprise.

Follow-up questions:

- **Q16.24.1:** What governance would you put in place?
- **Q16.24.2:** How would you measure effectiveness?

---

## 17. Organizational Design, Change & Leverage

**Q17.1 [S]** What is Conway's Law, and how does it apply to your organization?

**Q17.2 [S]** What is cognitive load, and how does it affect architecture?

**Q17.3 [S]** What is a stream-aligned team, and how does it work?

**Q17.4 [S]** What is a platform team, and what does it optimize?

**Q17.5 [S]** What is an enabling team, and how does it work?

**Q17.6 [S]** What is complicated-subsystem ownership, and when would you use it?

**Q17.7 [S]** What does it mean to avoid structure changes as the only solution, and why is it important?

**Q17.8 [S] (Scenario)** A reorganization is proposed to fix tightly coupled architecture.

Follow-up questions:

- **Q17.8.1:** How would you reason about Conway's Law in both directions?
- **Q17.8.2:** What would you do if the reorganization would disrupt high-performing teams?

**Q17.9 [S]** What is a reusable platform capability, and how would you build one?

**Q17.10 [S]** What are better defaults, and how would you set them?

**Q17.11 [S]** What are automated guardrails, and how would you implement them?

**Q17.12 [S]** What is shared knowledge, and how would you create it?

**Q17.13 [S]** What is a clear ownership model, and how would you design it?

**Q17.14 [S]** What does it mean to remove coordination costs, and how would you do it?

**Q17.15 [S]** What does it mean to enable independent decisions, and how would you do it?

**Q17.16 [S]** What are incentives, and how would you align them?

**Q17.17 [S]** What are habits, and what is workflow?

**Q17.18 [S]** What are skills, and what is support?

**Q17.19 [S]** Who are local champions, and how would you find them?

**Q17.20 [S]** What are rollout waves, and how would you sequence them?

**Q17.21 [S]** What does it mean to avoid announcement-only change, and how would you do it?

**Q17.22 [S]** What is a team API, and how would you design one?

**Q17.23 [S]** What is a stable contract, and how would you maintain it?

**Q17.24 [S] (Scenario)** Five teams must coordinate every release because of tightly coupled architecture.

Follow-up questions:

- **Q17.24.1:** Would process scaling solve the underlying problem?
- **Q17.24.2:** What would you do if the teams resisted architectural change?

**Q17.25 [S] (Scenario)** A successful platform has become mandatory and stopped responding to users.

Follow-up questions:

- **Q17.25.1:** How would you restore product accountability?
- **Q17.25.2:** What would you do if users had no alternative?

**Q17.26 [S] (Scenario)** A reorganization is proposed to fix tightly coupled architecture.

Follow-up questions:

- **Q17.26.1:** How would you reason about Conway's Law in both directions?
- **Q17.26.2:** What would you do if the reorganization would disrupt high-performing teams?

**Q17.27 [L] (Scenario)** You are applying organizational design.

Follow-up questions:

- **Q17.27.1:** What factors would you consider?
- **Q17.27.2:** How would you ensure it supports technical strategy?

**Q17.28 [L] (Scenario)** You are creating organizational leverage.

Follow-up questions:

- **Q17.28.1:** What would you do first?
- **Q17.28.2:** How would you measure it?

**Q17.29 [L] (Scenario)** You are reducing coordination across an organization.

Follow-up questions:

- **Q17.29.1:** What patterns would you establish?
- **Q17.29.2:** How would you measure improvement?

**Q17.30 [L] (Scenario)** You are leading organizational change.

Follow-up questions:

- **Q17.30.1:** What would you do differently for a cultural change versus a technical one?
- **Q17.30.2:** How would you ensure it sticks?

**Q17.31 [A] (Scenario)** You are governing organizational design, change, and leverage across an enterprise.

Follow-up questions:

- **Q17.31.1:** What governance would you put in place?
- **Q17.31.2:** How would you measure effectiveness?

---

## 18. Executive Partnership & Metrics

**Q18.1 [S]** What does it mean to lead with business outcome, and why does it matter?

**Q18.2 [S]** What is customer impact, and what is operational impact?

**Q18.3 [S]** What are options and recommendation, and how would you present them?

**Q18.4 [S]** What is cost, and what is risk?

**Q18.5 [S]** What is decision needed, and how would you state it clearly?

**Q18.6 [S]** What is confidence level, and how would you communicate it without undermining your recommendation?

**Q18.7 [S]** What does it mean to avoid unnecessary implementation detail, and how would you know when you have gone too deep?

**Q18.8 [S] (Scenario)** You believe an executive's deadline creates substantial operational risk.

Follow-up questions:

- **Q18.8.1:** How would you communicate options and consequences?
- **Q18.8.2:** What would you do if the executive said "make it work"?

**Q18.9 [S] (Scenario)** Cost reduction targets threaten reliability and security.

Follow-up questions:

- **Q18.9.1:** How would you identify sustainable savings and non-negotiable controls?
- **Q18.9.2:** What would you do if the executive dismissed your concerns?

**Q18.10 [S] (Scenario)** Security discovers a critical vulnerability during a major launch.

Follow-up questions:

- **Q18.10.1:** How would you coordinate containment, product impact, and communication?
- **Q18.10.2:** What would you do if leadership wanted to launch anyway?

**Q18.11 [S]** What are user outcomes, and how would you measure them?

**Q18.12 [S]** What is reliability, and what is security?

**Q18.13 [S]** What is delivery performance, and how would you measure it?

**Q18.14 [S]** What is developer experience, and how would you measure it?

**Q18.15 [S]** What is adoption, and how would you measure it?

**Q18.16 [S]** What are leading indicators, and what are lagging indicators?

**Q18.17 [S]** What is metric gaming, and how would you avoid it?

**Q18.18 [S] (Scenario)** A modernization proposal promises broad benefits but has no baseline metrics.

Follow-up questions:

- **Q18.18.1:** Which outcomes should be measured before investment?
- **Q18.18.2:** What would you do if the sponsor wanted to skip measurement?

**Q18.19 [S]** What is strategy translation, and how would you do it?

**Q18.20 [S]** What is decision-quality improvement, and how would you achieve it?

**Q18.21 [S]** What is early risk visibility, and how would you provide it?

**Q18.22 [S]** What is honest uncertainty, and how would you communicate it?

**Q18.23 [S]** What is no-surprise communication, and how would you ensure it?

**Q18.24 [S]** What is trusted challenge, and how would you build it?

**Q18.25 [L] (Scenario)** You are partnering with executives.

Follow-up questions:

- **Q18.25.1:** How would you build trust?
- **Q18.25.2:** How would you ensure technical leadership has a seat at the table?

**Q18.26 [L] (Scenario)** You are using metrics and evidence.

Follow-up questions:

- **Q18.26.1:** How would you avoid using metrics as a weapon?
- **Q18.26.2:** How would you ensure they drive the right behavior?

**Q18.27 [L] (Scenario)** You are partnering with engineering management.

Follow-up questions:

- **Q18.27.1:** How would you handle a manager who does not value technical leadership?
- **Q18.27.2:** How would you ensure the partnership works at scale?

**Q18.28 [A] (Scenario)** You are governing executive partnership and metrics across an enterprise.

Follow-up questions:

- **Q18.28.1:** What governance would you put in place?
- **Q18.28.2:** How would you measure effectiveness?

---

## 19. Staff-Level Failure Modes & Archetypes

**Q19.1 [S]** What is excessive breadth without depth, and why is it a failure mode?

**Q19.2 [S]** What is invisible strategy work, and how would you make it visible?

**Q19.3 [S]** What are too many initiatives, and how would you focus?

**Q19.4 [S]** What is centralizing decisions, and how would you avoid it?

**Q19.5 [S]** What is neglecting implementation details, and why is it a risk?

**Q19.6 [S]** What is creating followers instead of leaders, and how would you change it?

**Q19.7 [S]** What is avoiding conflict, and why is it a failure mode?

**Q19.8 [S]** What is failing to close or retire work, and how would you address it?

**Q19.9 [S] (Scenario)** Your strategy succeeds, but all key decisions still depend on you.

Follow-up questions:

- **Q19.9.1:** Why is that a leadership failure, and how would you correct it?
- **Q19.9.2:** What would you do if the organization expected you to be the decision maker?

**Q19.10 [S]** What is a Staff engineer as approval gate, and why is it problematic?

**Q19.11 [S]** What is heroic individual execution, and why is it an anti-pattern at Staff level?

**Q19.12 [S]** What is architecture without delivery ownership, and what problems does it cause?

**Q19.13 [S]** What are mandates without stakeholder input, and why do they fail?

**Q19.14 [S]** What is endless consensus seeking, and how would you avoid it while still being inclusive?

**Q19.15 [S]** What is solving every problem personally, and how would you change this behavior?

**Q19.16 [S]** What does it mean to measure impact by meetings or documents, and how would you measure differently?

**Q19.17 [S]** What is technology strategy disconnected from product outcomes, and how would you connect them?

**Q19.18 [S]** What is a Staff engineer involved in every decision, and how would you change the operating model?

**Q19.19 [S] (Scenario)** A Staff engineer is involved in every decision and becomes a bottleneck.

Follow-up questions:

- **Q19.19.1:** How would you change the operating model?
- **Q19.19.2:** What would you do if the organization expected them to be involved in everything?

**Q19.20 [S]** What is a Tech Lead, an Architect, a Solver, and a Right Hand?

**Q19.21 [S] (Scenario)** A team needs a Tech Lead, but the Staff engineer operates as a Solver.

Follow-up questions:

- **Q19.21.1:** How would you address the mismatch?
- **Q19.21.2:** What would you do if the Staff engineer preferred the Solver role?

**Q19.22 [L] (Scenario)** You are eliminating Staff-level anti-patterns across an organization.

Follow-up questions:

- **Q19.22.1:** What would you do first?
- **Q19.22.2:** How would you detect them early?

**Q19.23 [L] (Scenario)** You are applying Staff archetypes.

Follow-up questions:

- **Q19.23.1:** How would you help a Staff engineer choose the right mode?
- **Q19.23.2:** How would you ensure the right archetypes are in the right roles?

**Q19.24 [A] (Scenario)** You are governing against anti-patterns and archetype mismatches across an enterprise.

Follow-up questions:

- **Q19.24.1:** What governance would you put in place?
- **Q19.24.2:** How would you measure effectiveness?

---

## 20. Personal Operating System & Sustainable Leadership

**Q20.1 [S]** What is deliberate time allocation, and how would you do it?

**Q20.2 [S]** What is deep-work protection, and how would you achieve it?

**Q20.3 [S]** What is an information network, and how would you build one?

**Q20.4 [S]** What is decision tracking, and what is commitment tracking?

**Q20.5 [S]** What is regular priority review, and how would you do it?

**Q20.6 [S]** What is feedback from peers and partners, and how would you gather it?

**Q20.7 [S]** What is a sustainable workload, and how would you maintain it?

**Q20.8 [S] (Scenario)** Several important programs need your involvement.

Follow-up questions:

- **Q20.8.1:** How would you choose where your personal attention adds unique leverage?
- **Q20.8.2:** What would you do if you were the only person who could unblock all of them?

**Q20.9 [S] (Scenario)** A migration reaches 70 percent adoption and then stalls.

Follow-up questions:

- **Q20.9.1:** How would you address the difficult tail and legacy retirement?
- **Q20.9.2:** What would you do if the remaining 30 percent refused to migrate?

**Q20.10 [L] (Scenario)** You are designing your personal operating system.

Follow-up questions:

- **Q20.10.1:** How would you ensure you are spending time on what matters most?
- **Q20.10.2:** How would you help other Staff engineers be effective?

**Q20.11 [L] (Scenario)** You are leading a turnaround.

Follow-up questions:

- **Q20.11.1:** How do you stabilize the system and establish facts?
- **Q20.11.2:** How do you avoid permanent emergency process?

**Q20.12 [S]** What is user safety, and what is privacy?

**Q20.13 [S]** What is accessibility, and what is fairness?

**Q20.14 [S]** What is honest risk communication, and how would you do it?

**Q20.15 [S]** What is challenging harmful incentives, and how would you do it?

**Q20.16 [L] (Scenario)** You are leading ethically.

Follow-up questions:

- **Q20.16.1:** How would you handle an ethical dilemma?
- **Q20.16.2:** How would you ensure ethical behavior is rewarded?

**Q20.17 [A] (Scenario)** You are governing personal effectiveness and ethics across an enterprise.

Follow-up questions:

- **Q20.17.1:** What governance would you put in place?
- **Q20.17.2:** How would you measure effectiveness?

---

## 21. Code Reading & Situation Analysis

Read each situation. What is wrong, and how would you fix it?

**Q21.1 [S] (Code)** What is wrong with this pattern?

```
# Decision made in a meeting, no written record
# Six months later, no one remembers why the decision was made
```

Follow-up questions:

- **Q21.1.1:** How would you prevent this from happening again?

**Q21.2 [S] (Code)** What is wrong with this proposal?

```
# Technical proposal has goals but no non-goals
# Scope expands to include everything
```

Follow-up questions:

- **Q21.2.1:** How would you fix it?

**Q21.3 [S] (Code)** What is wrong with this proposal?

```
# Proposal recommends one solution with no alternatives considered
# Stakeholders cannot assess whether it is the best option
```

Follow-up questions:

- **Q21.3.1:** Why does this matter to decision makers?

**Q21.4 [S] (Code)** What is wrong with this proposal?

```
# Proposal has rollout but no rollback
# If something goes wrong, there is no way to revert
```

**Q21.5 [S] (Code)** What is wrong with this strategy?

```
# Strategy has no outcome metrics defined
# No one knows if the strategy is working
```

**Q21.6 [S] (Code)** What is wrong with this decision?

```
# Decision made without consulting affected teams
# Teams resist implementation because they were not involved
```

Follow-up questions:

- **Q21.6.1:** How would you rebuild trust with the affected teams?

**Q21.7 [S] (Code)** What is wrong with this initiative?

```
# Cross-team initiative has no named owner
# No one is accountable for progress
```

**Q21.8 [S] (Code)** What is wrong with this program?

```
# Program has no risk register
# Risks are discovered late and cause delays
```

**Q21.9 [S] (Code)** What is wrong with this initiative?

```
# Initiative has no decision log
# Decisions are revisited repeatedly
```

**Q21.10 [S] (Code)** What is wrong with this roadmap?

```
# Roadmap has no dependency visualization
# Critical path is invisible
```

**Q21.11 [S] (Code)** What is wrong with this platform?

```
# Platform built but no adoption plan
# Teams do not use it
```

Follow-up questions:

- **Q21.11.1:** How would you diagnose the adoption failure?

**Q21.12 [S] (Code)** What is wrong with this proposal?

```
# Modernization proposal has no baseline metrics
# Benefits cannot be measured
```

**Q21.13 [S] (Code)** What is wrong with this standard?

```
# Standard enforced with no exception process
# Teams work around it instead of using it
```

**Q21.14 [S] (Code)** What is wrong with this standard?

```
# Old standard still supported indefinitely
# Teams have no incentive to migrate
```

**Q21.15 [S] (Code)** What is wrong with this operating model?

```
# Staff engineer owns all critical decisions
# Team cannot operate without them
```

**Q21.16 [S] (Code)** What is wrong with this staffing plan?

```
# No plan for who takes over when Staff engineer leaves
# Critical knowledge is lost
```

**Q21.17 [S] (Code)** What is wrong with this strategy?

```
# Strategy has no review cadence
# Problems are discovered late
```

**Q21.18 [S] (Code)** What is wrong with this initiative?

```
# Initiative has no defined stop conditions
# It continues indefinitely without delivering value
```

**Q21.19 [S] (Code)** What is wrong with this proposal?

```
# Technical proposal starts with implementation details
# Executives cannot understand the business impact
```

**Q21.20 [S] (Code)** What is wrong with this escalation?

```
# Escalation presents complaint without options
# Decision maker cannot act on the escalation
```

**Q21.21 [S] (Code)** What is wrong with this decision?

```
# Debate continues with no one empowered to decide
# Progress is blocked indefinitely
```

**Q21.22 [S] (Code)** What is wrong with this team?

```
# Decision made but team continues to debate
# Implementation is delayed and inconsistent
```

**Q21.23 [S] (Code)** What is wrong with this review?

```
# Post-incident review focuses on individual blame
# People hide mistakes instead of learning from them
```

**Q21.24 [S] (Code)** What is wrong with this incident follow-up?

```
# Incident actions have no owners or deadlines
# The same incidents recur
```

**Q21.25 [S] (Code)** What is wrong with this leadership pattern?

```
# Staff engineer presents all work to executives
# Others do not get visibility or credit
```

**Q21.26 [S] (Code)** What is wrong with this growth pattern?

```
# Same engineers get all high-visibility work
# Others do not grow and may leave
```

**Q21.27 [S] (Code)** What is wrong with this team?

```
# Team members afraid to raise concerns
# Problems are hidden until they become crises
```

**Q21.28 [S] (Code)** What is wrong with this conflict pattern?

```
# Disagreement avoided rather than resolved
# Underlying issues persist
```

**Q21.29 [S] (Code)** What is wrong with this distributed team?

```
# Remote team decisions lost in chat
# Decisions cannot be found or understood later
```

**Q21.30 [S] (Code)** What is wrong with this distributed team?

```
# All decisions require synchronous meetings
# Distributed team members are excluded
```

---

## 22. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q22.1 [S] (Scenario)** Two teams disagree on an API contract, and neither reports to you.

*Short alternative (optional):* "Tell me how you've resolved a cross-team disagreement over an interface."

Follow-up questions:

- **Q22.1.1:** How would you move from positions to a decision?
- **Q22.1.2:** What would you do if they still disagreed after your facilitation?
- **Q22.1.3:** How would you prevent this from happening again?

**Q22.2 [S] (Scenario)** A respected principal engineer publicly opposes your proposal.

Follow-up questions:

- **Q22.2.1:** How would you test the disagreement without turning it into a contest?
- **Q22.2.2:** What would you do if their concern turned out to be valid?
- **Q22.2.3:** How would you preserve the relationship?

**Q22.3 [S] (Scenario)** Leadership announces a technical direction before consulting affected teams.

Follow-up questions:

- **Q22.3.1:** How would you surface risks while preserving momentum?
- **Q22.3.2:** What would you do if the direction was already public?
- **Q22.3.3:** How would you prevent this from happening again?

**Q22.4 [S] (Scenario)** A team agrees in meetings but does not adopt the shared platform.

Follow-up questions:

- **Q22.4.1:** How would you distinguish communication, product fit, incentives, and trust problems?
- **Q22.4.2:** What would you do for each diagnosis?
- **Q22.4.3:** How would you measure whether your intervention worked?

**Q22.5 [S] (Scenario)** You believe an executive's deadline creates substantial operational risk.

Follow-up questions:

- **Q22.5.1:** How would you communicate options and consequences?
- **Q22.5.2:** What would you do if the executive disagreed?
- **Q22.5.3:** How would you protect the system if overruled?

**Q22.6 [S] (Scenario)** A decision is blocked because everyone expects consensus.

Follow-up questions:

- **Q22.6.1:** How would you identify the decision owner and close the debate?
- **Q22.6.2:** What would you do if the team still resisted?
- **Q22.6.3:** How would you prevent decision paralysis in the future?

**Q22.7 [S] (Scenario)** Another engineer presents your idea without attribution.

Follow-up questions:

- **Q22.7.1:** How would you address credit while protecting the initiative and relationship?
- **Q22.7.2:** What would you do if it happened repeatedly?
- **Q22.7.3:** How would you handle it if the person was more senior than you?

**Q22.8 [S] (Scenario)** A cross-team meeting repeatedly revisits settled questions.

Follow-up questions:

- **Q22.8.1:** Which decision records and facilitation changes would you introduce?
- **Q22.8.2:** What would you do if the team refused to follow the process?
- **Q22.8.3:** How would you measure improvement?

**Q22.9 [S] (Scenario)** Every team uses a different solution for authentication, telemetry, and deployment.

Follow-up questions:

- **Q22.9.1:** Which capabilities should be standardized first?
- **Q22.9.2:** How would you decide what not to standardize?
- **Q22.9.3:** How would you drive adoption without mandates?

**Q22.10 [S] (Scenario)** A proposed enterprise standard solves a problem only two teams have.

Follow-up questions:

- **Q22.10.1:** What evidence would justify or stop it?
- **Q22.10.2:** What would you do if the sponsor insisted on proceeding?
- **Q22.10.3:** How would you prevent similar proposals in the future?

**Q22.11 [S] (Scenario)** The architecture is sound, but migration requires years of coordinated work.

Follow-up questions:

- **Q22.11.1:** How would you find smaller capability increments?
- **Q22.11.2:** What would you do if the business wanted a faster timeline?
- **Q22.11.3:** How would you measure progress and value along the way?

**Q22.12 [S] (Scenario)** A vendor product meets most requirements but creates significant lock-in.

Follow-up questions:

- **Q22.12.1:** How would you lead the build-versus-buy decision?
- **Q22.12.2:** What would you do if leadership preferred the vendor for non-technical reasons?
- **Q22.12.3:** How would you mitigate lock-in if the vendor was chosen?

**Q22.13 [S] (Scenario)** A platform is technically strong but harder to use than teams' local solutions.

Follow-up questions:

- **Q22.13.1:** How would you treat it as a product?
- **Q22.13.2:** What would you change first?
- **Q22.13.3:** How would you measure whether adoption improved?

**Q22.14 [S] (Scenario)** A modernization proposal promises broad benefits but has no baseline metrics.

Follow-up questions:

- **Q22.14.1:** Which outcomes should be measured before investment?
- **Q22.14.2:** What would you do if the sponsor wanted to skip measurement?
- **Q22.14.3:** How would you ensure measurement does not become a bureaucratic burden?

**Q22.15 [S] (Scenario)** Teams keep bypassing an architecture guardrail during urgent work.

Follow-up questions:

- **Q22.15.1:** Is the problem enforcement, usability, ownership, or the guardrail itself?
- **Q22.15.2:** What would you do if the guardrail was genuinely too restrictive?
- **Q22.15.3:** How would you balance safety and speed?

**Q22.16 [S] (Scenario)** A strategic technology choice proves wrong after one year.

Follow-up questions:

- **Q22.16.1:** How would you reverse course and retain trust?
- **Q22.16.2:** What would you do if leadership resisted the change?
- **Q22.16.3:** How would you prevent the same mistake in the future?

**Q22.17 [S] (Scenario)** A critical cross-team program is six months late, and status reports remain green.

Follow-up questions:

- **Q22.17.1:** How would you establish reality and reset it?
- **Q22.17.2:** What would you do if the program sponsor resisted your assessment?
- **Q22.17.3:** How would you prevent status blindness in the future?

**Q22.18 [S] (Scenario)** One dependency team cannot meet your timeline.

Follow-up questions:

- **Q22.18.1:** Would you change scope, create a temporary adapter, add support, or escalate?
- **Q22.18.2:** What would you do if none of those options worked?
- **Q22.18.3:** How would you prevent this dependency risk in the future?

**Q22.19 [S] (Scenario)** A migration reaches 70 percent adoption and then stalls.

Follow-up questions:

- **Q22.19.1:** How would you address the difficult tail and legacy retirement?
- **Q22.19.2:** What would you do if the remaining 30 percent refused to migrate?
- **Q22.19.3:** How would you measure success?

**Q22.20 [S] (Scenario)** A high-profile project lacks a clear owner because several directors sponsor it.

Follow-up questions:

- **Q22.20.1:** How would you establish accountability?
- **Q22.20.2:** What would you do if no one wanted to own it?
- **Q22.20.3:** How would you prevent ownership gaps in the future?

**Q22.21 [S] (Scenario)** Teams deliver components on schedule, but the integrated system fails.

Follow-up questions:

- **Q22.21.1:** Which milestones and testing model were missing?
- **Q22.21.2:** What would you change about how the program was structured?
- **Q22.21.3:** How would you prevent this from happening again?

**Q22.22 [S] (Scenario)** An urgent executive request displaces reliability work after repeated incidents.

Follow-up questions:

- **Q22.22.1:** How would you make the trade-off explicit?
- **Q22.22.2:** What would you do if the executive dismissed the reliability concern?
- **Q22.22.3:** How would you protect reliability work from being repeatedly displaced?

**Q22.23 [S] (Scenario)** A project should be stopped despite significant sunk cost.

Follow-up questions:

- **Q22.23.1:** How would you build and communicate the case?
- **Q22.23.2:** What would you do if leadership insisted on continuing?
- **Q22.23.3:** How would you ensure the decision is revisited if conditions change?

**Q22.24 [S] (Scenario)** You inherit an initiative whose previous leader left and whose decisions are undocumented.

Follow-up questions:

- **Q22.24.1:** What would you do first?
- **Q22.24.2:** How would you rebuild trust with the team and stakeholders?
- **Q22.24.3:** How would you ensure this does not happen again?

**Q22.25 [S] (Scenario)** A strong Senior engineer wants Staff scope but still solves every problem personally.

Follow-up questions:

- **Q22.25.1:** How would you coach the transition?
- **Q22.25.2:** What would you do if they resisted the feedback?
- **Q22.25.3:** How would you measure whether they are growing?

**Q22.26 [S] (Scenario)** A new technical lead avoids decisions for fear of being wrong.

Follow-up questions:

- **Q22.26.1:** How would you provide support without taking ownership back?
- **Q22.26.2:** What would you do if the team started losing confidence in them?
- **Q22.26.3:** How would you build their decision-making confidence?

**Q22.27 [S] (Scenario)** One engineer dominates design discussions, and quieter experts stop contributing.

Follow-up questions:

- **Q22.27.1:** How would you change the interaction?
- **Q22.27.2:** What would you do if the dominant engineer was also the most technically capable?
- **Q22.27.3:** How would you ensure all voices are heard without silencing the strong ones?

**Q22.28 [S] (Scenario)** A team depends on you for every production incident.

Follow-up questions:

- **Q22.28.1:** How would you distribute context and decision authority?
- **Q22.28.2:** What would you do if the team was resistant to taking ownership?
- **Q22.28.3:** How would you measure whether dependency decreased?

**Q22.29 [S] (Scenario)** A mentee rejects repeated feedback, and impact is growing.

Follow-up questions:

- **Q22.29.1:** How would you make expectations and consequences clear?
- **Q22.29.2:** What would you do if the behavior continued?
- **Q22.29.3:** How would you balance being supportive with being honest?

**Q22.30 [S] (Scenario)** High-visibility work repeatedly goes to the same people.

Follow-up questions:

- **Q22.30.1:** How would you broaden opportunity without risking delivery?
- **Q22.30.2:** What would you do if the same people were also the most capable?
- **Q22.30.3:** How would you measure whether opportunity is fairly distributed?

**Q22.31 [S] (Scenario)** An engineer's proposal is weak, but owning the project would accelerate their growth.

Follow-up questions:

- **Q22.31.1:** How would you balance coaching and risk?
- **Q22.31.2:** What would you do if the project was critical to the business?
- **Q22.31.3:** How would you structure the project so they can grow while managing risk?

**Q22.32 [S] (Scenario)** Two leaders give a team contradictory technical direction.

Follow-up questions:

- **Q22.32.1:** How would you resolve the leadership interface?
- **Q22.32.2:** What would you do if they continued to disagree?
- **Q22.32.3:** How would you protect the team from being caught in the middle?

**Q22.33 [S] (Scenario)** During a major outage, senior leaders propose conflicting fixes in the incident channel.

Follow-up questions:

- **Q22.33.1:** How would you preserve incident command?
- **Q22.33.2:** What would you do if they ignored your authority?
- **Q22.33.3:** How would you prevent this from happening in future incidents?

**Q22.34 [S] (Scenario)** The immediate mitigation is risky, but customer impact is increasing.

Follow-up questions:

- **Q22.34.1:** How would you frame and authorize the decision?
- **Q22.34.2:** What would you do if the mitigation failed?
- **Q22.34.3:** How would you communicate the decision to stakeholders?

**Q22.35 [S] (Scenario)** A post-incident review blames one engineer's deployment.

Follow-up questions:

- **Q22.35.1:** How would you redirect it toward system conditions without avoiding accountability?
- **Q22.35.2:** What would you do if the engineer was genuinely at fault?
- **Q22.35.3:** How would you prevent blame culture from taking root?

**Q22.36 [S] (Scenario)** Corrective actions accumulate after incidents but are rarely completed.

Follow-up questions:

- **Q22.36.1:** How would you connect risk to portfolio priority?
- **Q22.36.2:** What would you do if the team had no capacity for corrective actions?
- **Q22.36.3:** How would you measure whether corrective actions are effective?

**Q22.37 [S] (Scenario)** A recurring failure spans three teams, and no one owns the end-to-end path.

Follow-up questions:

- **Q22.37.1:** How would you establish durable ownership?
- **Q22.37.2:** What would you do if no team wanted to own the problem?
- **Q22.37.3:** How would you prevent this from happening again?

**Q22.38 [S] (Scenario)** An outage reveals that the documented architecture differs from production.

Follow-up questions:

- **Q22.38.1:** What operational and governance changes should follow?
- **Q22.38.2:** How would you prevent documentation drift in the future?
- **Q22.38.3:** How would you prioritize fixing the documentation versus fixing the system?

**Q22.39 [S] (Scenario)** Security discovers a critical vulnerability during a major launch.

Follow-up questions:

- **Q22.39.1:** How would you coordinate containment, product impact, and communication?
- **Q22.39.2:** What would you do if leadership wanted to launch anyway?
- **Q22.39.3:** How would you prevent this from happening again?

**Q22.40 [S] (Scenario)** Your organization asks you to improve developer productivity.

Follow-up questions:

- **Q22.40.1:** How would you discover the highest-leverage constraint before choosing tools?
- **Q22.40.2:** What would you do if the constraint was cultural, not technical?
- **Q22.40.3:** How would you measure success?

**Q22.41 [S] (Scenario)** Architecture review has become a central bottleneck.

Follow-up questions:

- **Q22.41.1:** How would you replace approvals with appropriate guardrails?
- **Q22.41.2:** What would you do if teams continued to seek approval?
- **Q22.41.3:** How would you measure improvement?

**Q22.42 [S] (Scenario)** A reorganization is proposed to fix tightly coupled architecture.

Follow-up questions:

- **Q22.42.1:** How would you reason about Conway's Law in both directions?
- **Q22.42.2:** What would you do if the reorganization would disrupt high-performing teams?
- **Q22.42.3:** How would you ensure the reorganization achieves its goals?

**Q22.43 [S] (Scenario)** Leadership asks for a three-year technology roadmap in a rapidly changing market.

Follow-up questions:

- **Q22.43.1:** How would you express direction and uncertainty?
- **Q22.43.2:** What would you do if leadership demanded false precision?
- **Q22.43.3:** How would you update the roadmap as conditions change?

**Q22.44 [S] (Scenario)** Several important programs need your involvement.

Follow-up questions:

- **Q22.44.1:** How would you choose where your personal attention adds unique leverage?
- **Q22.44.2:** What would you do if you were the only person who could unblock all of them?
- **Q22.44.3:** How would you reduce the dependency on you personally?

**Q22.45 [S] (Scenario)** A successful platform has become mandatory and stopped responding to users.

Follow-up questions:

- **Q22.45.1:** How would you restore product accountability?
- **Q22.45.2:** What would you do if users had no alternative?
- **Q22.45.3:** How would you prevent a platform from becoming disconnected from its users?

**Q22.46 [S] (Scenario)** Cost reduction targets threaten reliability and security.

Follow-up questions:

- **Q22.46.1:** How would you identify sustainable savings and non-negotiable controls?
- **Q22.46.2:** What would you do if the executive dismissed your concerns?
- **Q22.46.3:** How would you communicate the risk in business terms?

**Q22.47 [S] (Scenario)** Your strategy succeeds, but all key decisions still depend on you.

Follow-up questions:

- **Q22.47.1:** Why is that a leadership failure, and how would you correct it?
- **Q22.47.2:** What would you do if the organization expected you to be the decision maker?
- **Q22.47.3:** How would you transition decision authority to others?

**Q22.48 [L] (Scenario)** You are leading a large migration that spans multiple years and business units.

Follow-up questions:

- **Q22.48.1:** How would you find smaller capability increments?
- **Q22.48.2:** What would you do if the business wanted a faster timeline?
- **Q22.48.3:** How would you measure progress and value along the way?

**Q22.49 [L] (Scenario)** You are leading a turnaround of a failing program in a large organization.

Follow-up questions:

- **Q22.49.1:** How would you establish facts and stabilize the system?
- **Q22.49.2:** How would you rebuild stakeholder trust?
- **Q22.49.3:** How would you prevent the same crisis from happening again?

**Q22.50 [A] (Scenario)** You are governing Staff engineering and technical leadership across an enterprise with many teams, legacy systems, and regulatory obligations.

Follow-up questions:

- **Q22.50.1:** What would you standardize, and what would you leave to teams?
- **Q22.50.2:** How would you handle regulated workloads?
- **Q22.50.3:** How would you measure whether the standards are succeeding?
- **Q22.50.4:** How would you evolve the standards over time without breaking teams?

---

*End of question bank.*