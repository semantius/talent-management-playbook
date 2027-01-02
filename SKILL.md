---
name: talent-management-playbook
description: >-
  Build a free Talent Management module on Semantius. Also use for requests to
  build performance review, goal setting or employee feedback systems, in any
  wording. Typical entities: Performance Reviews, Review Cycles, Departments,
  Employees, Review Answers, Review Questions, Goals, Development Actions,
  Development Plans, Performance Improvement Plans, Improvement Plan
  Check-Ins, Improvement Targets, Review Templates, Competencies, Competency
  Ratings, Feedback, One-on-One Meetings, Talking Points, Peer Reviews, Goal
  Updates. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# Talent Management Playbook

Build a Talent Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Performance reviews. Run review cycles in which employees and managers
  answer questions and the manager gives a rating. Entities: Performance
  Reviews, Review Cycles, Departments, Employees, Review Answers, Review
  Questions. Enums: Performance Rating, Review Type.
- Goals. Set goals for employees, departments and the company, link them to
  each other and record how far they are. Entities: Goals, Departments. Enums:
  Goal Category.

**Common:**

- Development plans. Agree on development goals and activities with an
  employee and follow them. Entities: Development Actions, Development Plans.
  Enums: Development Activity Type.
- Performance improvement plans. Agree a written plan with expectations and
  dates for an employee who does not meet them, and record each check and the
  outcome. Entities: Performance Improvement Plans, Improvement Plan
  Check-Ins, Improvement Targets.
- Review templates. Build a set of review questions once and use it for
  whole groups of employees or kinds of review. Entities: Review Questions,
  Review Templates.
- Competency ratings. Describe the competencies the organization expects and
  rate each employee on them in the review. Entities: Competencies, Competency
  Ratings, Performance Reviews. Enums: Competency Category.
- Feedback. Give an employee written feedback at any time, outside the
  review, and choose who can see it. Entities: Feedback.
- One-on-one meetings. Prepare and record regular meetings between a manager
  and an employee with shared talking points. Entities: One-on-One Meetings,
  Talking Points.
- Peer reviews. Choose and approve peers and others who also review an
  employee. Entities: Peer Reviews, Performance Reviews, Review Answers,
  Review Cycles, Review Questions. Enums: Reviewer Relationship.
- Goal updates. State the status and progress of a goal for a date and say
  what is in the way. Entities: Goal Updates, Goals.

**Also available:**

- Employee surveys. Ask employees about their work, on a fixed date or
  regularly, and keep the answers. Entities: Survey Responses, Surveys,
  Departments, Survey Answers, Survey Questions. Enums: Survey Topic.
- Training records. Keep the list of courses and record which employee has
  to take or has completed which one, when, and with what result. Entities:
  Courses, Training Records. Enums: Course Category.
- Recognition. Praise a colleague in the open and link it to a company
  value. Entities: Recognitions. Enums: Company Value.
- Succession planning. Name the key jobs, the people who could take them
  over and how ready they are. Entities: Succession Plans, Successors, Jobs.
  Enums: Readiness Level.
- Compensation reviews. Propose and approve raises and bonuses for all
  employees in one yearly cycle. Entities: Compensation Cycles, Pay
  Recommendations, Performance Reviews. Enums: Pay Change Reason.
- Rating calibration. Compare ratings across managers in a meeting and
  record each change with its reason. Entities: Calibration Sessions, Rating
  Adjustments, Performance Reviews, Review Cycles. Enums: Performance Rating.
- Talent reviews. Rate employees on performance, potential and the risk of
  losing them, and discuss them in a leadership meeting. Entities: Talent
  Assessments, Talent Reviews, Performance Reviews. Enums: Performance Rating,
  Potential Rating.
- Pay ranges. Keep the lowest, middle and highest pay for each job, level
  and location, and compare employees with it. Entities: Pay Ranges, Job
  Levels, Jobs, Locations.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Promotion requests. Entities: Job Levels, Jobs, Promotion Requests.
- Career paths. Entities: Career Path Steps, Career Paths, Job Levels,
  Jobs.
- Competencies by job. Entities: Competencies, Job Competencies, Jobs.
- Key results. Entities: Goals, Key Results.
- Required training. Entities: Courses, Departments, Jobs, Training
  Records, Training Requirements.
- Certifications. Entities: Certifications, Employee Certifications.
- Skills inventory. Entities: Employee Skills, Skills.
- Compensation budgets. Entities: Compensation Budgets, Compensation
  Cycles, Departments, Pay Recommendations.
- Goal ratings in reviews. Entities: Goal Ratings, Goals, Performance
  Reviews.
- Survey action plans. Entities: Departments, Survey Action Plans,
  Surveys.
- Weekly check-ins. Entities: Check-In Answers, Check-In Questions,
  Check-Ins.
- Feedback requests. Entities: Feedback, Feedback Requests.
- Training sessions. Entities: Courses, Training Records, Training
  Sessions.
- Market pay rates. Entities: Jobs, Locations, Market Pay Rates, Pay
  Ranges.
- Meeting templates. Entities: Meeting Template Topics, Meeting Templates,
  One-on-One Meetings, Talking Points.
- Training requests. Entities: Training Requests.
- Career interests. Entities: Career Interests, Jobs.
- Learning paths. Entities: Courses, Learning Path Courses, Learning
  Paths, Training Records.
- Mentorships. Entities: Mentorships.
- Merit guidelines. Entities: Compensation Cycles, Jobs, Merit Guidelines,
  Pay Ranges, Pay Recommendations, Performance Reviews.
- Shared goals. Entities: Goal Contributors, Goals.
- Survey templates. Entities: Survey Questions, Survey Template Questions,
  Survey Templates, Surveys.
- Talent pools. Entities: Talent Pool Members, Talent Pools.
- Q&A boards. Entities: Board Questions, Q&A Boards.
- Goal periods. Entities: Goal Periods, Goals.
- Group recognition. Entities: Recognitions, Recognized Employees.
- Succession by position. Entities: Jobs, Positions, Succession Plans,
  Successors.
- Weekly priorities. Entities: Check-Ins, Weekly Priorities.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Core HR (Departments, Employees, Jobs, Locations, Positions)
- Recruiting (Departments, Employees, Jobs, Locations, Positions)
- Employee Onboarding (Employees)
- Learning Management (Employees)
- Payroll (Departments, Employees, Jobs, Locations)
- Workforce Planning (Departments, Employees, Jobs, Positions)
- Employee Relations

Similar products: 15Five, ClearCo, Culture Amp, Lattice, Leapsome,
PerformYard, Engagedly.

**Notes (modeling facts the build applies):**

- Employees records sex, race and ethnic group (equal employment and equal
  pay law).
- Training Records records the trainer (workplace safety law).
- Compensation Cycles records the written merit rules its raises follow (age
  discrimination law).
- When Pay Ranges is built, Employees records the location and current pay
  it is compared with.

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Employee sync from the HR system (Departments, Employees, Jobs): Take
  employees, managers, departments and job roles from the HR system every
  day.
- Calendar sync for one-on-ones (One-on-One Meetings): Create and move
  one-on-one meetings in Google Calendar or Outlook.
- Feedback and recognition in team chat (Feedback, Recognitions): Give
  feedback and recognition from Slack or Microsoft Teams and post it there.
- Review drafts written by AI (Feedback, Goals, Performance Reviews):
  Draft or summarize a review from goals, feedback and answers with an AI
  model.
- Review start by hire date (Performance Reviews, Review Cycles): Start a
  review by itself a set number of days after the hire date, such as after
  90 days.
- Approved pay changes to payroll (Pay Recommendations): Send approved
  raises and bonuses to the payroll or HR system.
- Scheduled surveys (Survey Responses, Surveys): Send recurring surveys
  and check-ins by themselves to the chosen employees.
- Course completions from the learning system (Courses, Training Records):
  Take completed courses and certificates from the learning system.
- AI summary of survey comments (Survey Answers): Sum up open survey
  comments by topic with an AI model.
- Survey comparison data (Survey Questions, Surveys): Bring in outside
  comparison scores to set survey results against.
- AI notes from one-on-ones (One-on-One Meetings): Write a summary of a
  one-on-one meeting with AI and keep it with the meeting.
- Review results to the HR system (Performance Reviews): Send final
  ratings and review data to the HR system.
- Salary benchmark data (Pay Ranges): Read market pay by role and region
  from a provider such as Mercer or Payscale to compare it with the pay
  ranges.
- AI goal drafting (Goals, Key Results): Suggest wording and measures for
  a goal with an AI model.
- Goal progress from other tools (Goals, Key Results): Take the current
  value of a goal from tools such as Jira or Salesforce.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `talent-management` ("Talent Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Promotion requests, Career paths, Competencies by job, Key results,
   Required training and 23 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Development plans, Performance
   improvement plans, Review templates, Competency ratings, Feedback,
   One-on-one meetings, Peer reviews, Goal updates), and apply any feature
   choices already named in the request. Also available features (Employee
   surveys, Training records, Recognition, Succession planning, Compensation
   reviews, Rating calibration, Talent reviews, Pay ranges) are included
   only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Talent Management" with slug `talent-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `talent-management-automations-requirements.md` with the implementation
   notes whose entities are all in the module now, in the folder you work
   in, or hand it to the user as a file when there is none. Leave out every
   note with an entity that was not built. For each one: what has to happen,
   the entities it works with, how the work is done by hand until then, and
   what is to be decided (the tool, the connection, how often). Set nothing
   up and ask nothing. When no note is left, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
