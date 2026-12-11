# Stage 1: Discovery and Planning -- Product Owner Tasks

**Time: Full 1.5 hours**

## Tasks

Before writing backlog stories, review feature ideas and trade-offs with your Product and Analysis Agent.

1. **Read the stakeholder brief** -- Open the [stakeholder brief](../../../challenges/challenge-9-team-sprint/docs/stakeholder-brief.md) and learn the requirements. It is your specification from the "client."

2. **Prototype with Copilot** -- In the team repository, use Copilot in the GitHub Copilot app or VS Code to build a quick interactive prototype of CityPulse on a branch. Work with the frontend developer, who scaffolds the project first. Describe the screens in natural language and use mocked data:
   - A form where residents submit issue reports (title, description, category, location)
   - A page listing all reported issues with colored status badges
   - A page showing upcoming community events
   - A dashboard with basic stats

3. **Review and merge the prototype (the baseline)** -- Run the prototype in a browser and check each screen against the stakeholder brief. Open a PR, get the frontend developer's review, and merge it.

   The merged prototype is the **baseline** between the PO and the developers. Its screens and user flows define what the team agreed to build. The frontend developer decides what to keep, rewrite, or discard.

   > **After the merge, change the prototype only through branches, PRs, and code review.** The repository is the source of truth.

4. **Write the product vision** -- Create `docs/product-vision.md` in the challenge folder. Include: problem statement, target users, key features for this sprint, and what success looks like.

5. **Define epics and user stories** -- Write at least 10 user stories across these epics:
   - **Issue Reporting** -- creating, viewing, and updating reports
   - **Community Events** -- browsing and creating events
   - **Dashboard** -- viewing neighborhood statistics
   - **User Accounts** -- registration and authentication (stretch goal for Sprint 2)

6. **Create GitHub Issues** -- Convert each story into a GitHub Issue. Use the template in `challenges/challenge-9-team-sprint/templates/user-story-issue.md`. For each:
   - Add a descriptive title and body with acceptance criteria
   - Label by epic (`epic:reporting`, `epic:events`, `epic:dashboard`, `epic:accounts`)
   - Label by priority (`priority:must`, `priority:should`, `priority:could`)
   - Add a size estimate label (`size:S`, `size:M`, `size:L`)
   - Assign to the team member whose role matches the work

7. **Set up GitHub Project board** -- Create a project board with columns: Backlog, Sprint 1, In Progress, In Review, Done. Move Sprint 1 stories into the Sprint 1 column.

8. **Sprint planning** -- At the 1-hour mark, walk the team through the backlog. Each role picks their Sprint 1 stories. Settle open questions about scope and acceptance criteria.

## Verification

- [ ] Prototype built with Copilot on a branch in the team repository
- [ ] Prototype reviewed in a browser, approved by the frontend developer, and merged
- [ ] Product vision document written
- [ ] At least 10 GitHub Issues created with labels, priorities, and assignments
- [ ] GitHub Project board set up with Sprint 1 column populated

---

Previous: [Stages](../stages.md) | Next: [Stage 2: Sprint 1 -- Product Owner Tasks](../stage-2-sprint-1-build/product-owner.md)
