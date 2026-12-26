---
name: talent-management-playbook
description: >-
  Build a free Talent Management module on Semantius. Use for requests to
  build a Talent Management, performance review, goal setting or employee
  feedback system, in any wording. Typical entities: Performance Review,
  Review Cycle, Department, Employee, Review Answer, Review Question, Review
  Template, Goal, One-on-One Meeting, Talking Point, Feedback, Survey, Survey
  Response, Survey Answer, Survey Question, Review Skill Rating, Skill, Goal
  Update, Recognition, Development Plan, Development Activity, Goal Period.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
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

- Performance reviews. Entities: Performance Review, Review Cycle,
  Department, Employee, Review Answer, Review Question, Review Template.
  Enums: Rating Level.
- Goals. Entities: Goal, Department, Employee. Enums: Goal Category.

**Common:**

- One-on-one meetings. Entities: One-on-One Meeting, Talking Point.
- Ongoing feedback. Entities: Feedback.
- Employee surveys. Entities: Survey, Survey Response, Department, Survey
  Answer, Survey Question. Enums: Survey Topic.
- Skill ratings in reviews. Entities: Review Skill Rating, Performance
  Review, Skill.
- Goal progress updates. Entities: Goal Update, Goal.
- Recognition. Entities: Recognition. Enums: Company Value.
- Development plans. Entities: Development Plan, Development Activity.
  Enums: Development Activity Type.
- Goal periods. Entities: Goal, Goal Period.

**Also available:**

- Peer and upward reviews. Entities: Peer Review, Performance Review, Review
  Answer, Review Cycle, Review Question, Review Template.
- Feedback requests. Entities: Feedback Request, Feedback.
- Training records. Entities: Training Course, Training Record. Enums:
  Course Category.
- Job levels. Entities: Job Level, Job Role.
- Certifications and licenses. Entities: Certification, Employee
  Certification.
- Pay ranges. Entities: Pay Range, Job Role, Location. Enums: Job Family.
- Compensation reviews. Entities: Compensation Cycle, Compensation
  Recommendation. Enums: Pay Change Reason.
- Performance improvement plans. Entities: Improvement Target, Performance
  Improvement Plan.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Goals rated in reviews. Entities: Goal, Goal Rating, Performance Review.
- Objectives and key results. Entities: Goal, Key Result.
- Rating calibration. Entities: Calibration Session, Performance Review,
  Rating Adjustment, Review Cycle.
- Required training. Entities: Department, Job Role, Training Course,
  Training Record, Training Requirement.
- Survey templates. Entities: Survey, Survey Question, Survey Template.
- Employee skills. Entities: Employee Skill, Skill.
- Goal milestones. Entities: Goal, Goal Milestone.
- Shared goals. Entities: Goal, Goal Contributor.
- Talent reviews. Entities: Talent Assessment, Talent Review.
- Meeting agenda templates. Entities: Agenda Template, Agenda Template
  Item, One-on-One Meeting, Talking Point.
- Survey invitations. Entities: Survey, Survey Participant.
- Weekly check-ins. Entities: Check-in.
- Raise budgets. Entities: Compensation Budget, Compensation Cycle,
  Compensation Recommendation, Department.
- Succession planning. Entities: Job Role, Succession Plan, Successor.
- Additional managers. Entities: Reporting Relationship.
- Bonuses. Entities: Bonus Award, Bonus Plan, Compensation Cycle, Employee
  Salary.
- Career interests. Entities: Career Interest, Job Role.
- Career paths. Entities: Career Path, Career Path Step, Job Role.
- Cross-department teams. Entities: Team, Team Member.
- Custom check-in questions. Entities: Check-in, Check-in Answer, Check-in
  Question.
- Improvement plan checkpoints. Entities: Improvement Checkpoint,
  Performance Improvement Plan.
- Internal job openings. Entities: Internal Application, Internal Opening,
  Job Role, Location.
- Learning paths. Entities: Learning Path, Learning Path Course, Training
  Course, Training Record.
- Market pay benchmarks. Entities: Job Role, Location, Pay Benchmark, Pay
  Range.
- Pay approval steps. Entities: Compensation Cycle, Compensation
  Recommendation, Pay Approval Step.
- Promotions. Entities: Job Role, Promotion Nomination.
- Raise guidelines. Entities: Compensation Cycle, Compensation
  Recommendation, Job Role, Pay Range, Performance Review, Raise Guideline.
- Role skill requirements. Entities: Job Role, Role Skill Requirement,
  Skill.
- Scheduled training sessions. Entities: Session Enrollment, Training
  Course, Training Record, Training Session.
- Skill level descriptions. Entities: Skill, Skill Level.
- Survey action plans. Entities: Department, Survey, Survey Action Plan.
- Work and education background. Entities: Education, Work Experience.
- Employee Q&A boards. Entities: Board Question, Q&A Board.
- Mentoring. Entities: Mentorship.
- Succession by position. Entities: Department, Job Role, Position,
  Succession Plan, Successor.
- Talent pools. Entities: Talent Pool, Talent Pool Member.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Recruiting (Department, Employee, Job Level, Job Role, Location,
  Position, Skill)
- Core HR (Department, Employee, Employee Salary, Job Level, Job Role,
  Location, Position)
- Payroll (Department, Employee, Employee Salary, Job Role, Location,
  Position)
- Learning management (Department, Employee, Job Role, Skill)
- Onboarding and offboarding (Employee)
- Internal communications
- Workforce planning (Department, Employee, Job Level, Job Role)

Similar products: 15Five, Culture Amp, Lattice, Leapsome, PerformYard,
ClearCo, Engagedly, BambooHR.

**Notes (modeling facts the build applies):**

- Employee records the end date of employment (state personnel record laws).
- Training Record records the resulting certification or qualification
  (California personnel records law).
- Training Record records the trainer (federal safety training rules).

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
   Goals rated in reviews, Objectives and key results, Rating calibration,
   Required training, Survey templates and 31 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (One-on-one meetings, Ongoing
   feedback, Employee surveys, Skill ratings in reviews, Goal progress
   updates, Recognition, Development plans, Goal periods), and apply any
   feature choices already named in the request. Also available features
   (Peer and upward reviews, Feedback requests, Training records, Job
   levels, Certifications and licenses, Pay ranges, Compensation reviews,
   Performance improvement plans) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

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
