
## **Module 0:**

| Pattern (Good Practice) | Antipattern Example | Fix (What You Teach / Do Instead) |
| ----- | ----- | ----- |
| Start from a **simple, clear goal** | “Build a full Jira clone with auth, teams, analytics, dark mode, and AI assistant.” | Define a **tiny, realistic system** (e.g., simple Issue Tracker with list \+ add \+ status) and write a 1–2 paragraph goal. |
| Define the **user and use case** | “Make something cool with AI” (no idea who it’s for or why). | Ask: *Who* will use this? *What problem* are we solving? Write 3–5 bullet points describing user \+ use case. |
| Treat AI as a **tool, not magic** | “AI will figure it all out, I don’t need to think about architecture or scope.” | Explain vibe coding as **collaboration**: you set direction, constraints, and review; AI handles boilerplate \+ drafts. |
| Use **small, concrete examples** to explain vibes | Only showing huge, complex demos that students can’t relate to or reproduce. | Show a tiny example: “Render a list of 3 hard-coded issues in React” and walk through prompt → code → run. |
| Make **constraints explicit** | “Just do whatever is best” (no tech stack, no limits, no non-goals). | State constraints: simple stack, local-only, no auth, max 3–5 core features. Put them in a mini README. |
| Focus on **learning the loop**, not features | “We must finish 10 features today or the course failed.” | Emphasize the core loop: **describe → generate → run → debug → refine**. Success \= mastering the loop, not bloat. |
| Normalize **failure & iteration** from day one | Acting like errors mean “AI is bad” or “I’m bad at this.” | Frame errors as part of vibe coding: every bug is a prompt opportunity. Show a real error and how you talk AI through it. |

## **Module 1 – “Don’t Just Start Coding”:**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| Start with vibe PMing (lightweight spec) | “Hey AI, build me an issue tracker app in React with everything we’ll ever need.” | Ask AI: “Write a short README for a simple Issue Tracker with requirements, tech stack, and up to 5 milestones. Keep it minimal and local-only.” Edit it by hand to simplify. |
| Define 3–5 clear milestones | One giant goal: “Make a production-ready app.” | Break into steps: e.g., (1) Basic layout, (2) Static issue list, (3) Add new issue, (4) Persist to localStorage, (5) Basic styling. Put this list at the top of the README. |
| Keep the scope tiny and concrete | “It should support multiple teams, roles, search, filters, and analytics from day one.” | For v1: single user, one board, no auth, no filters. Explicitly write: “Out of scope for v1: auth, multi-user, advanced filters, analytics.” |
| Use natural language requirements, not vague wishes | “Make it intuitive and powerful.” | Write specific behaviors: “User can add an issue with title \+ description. New issues appear at the top of the list. Status defaults to ‘Todo’.” |
| Ask AI to plan before coding | First message: “Write all the React code for the complete app.” | Prompt: “Based on the README, outline your implementation plan in 3–7 steps. Don’t write any code yet.” Only after reviewing the plan do you ask: “Now implement step 1 only.” |
| Make assumptions explicit | Letting AI silently decide on routing, state management, file structure, etc. | Ask: “List the assumptions you’re making about file structure, state management, and styling. Keep it simple.” Approve or correct these assumptions before coding. |
| Iterate on the spec with AI like a PM | Accepting the AI’s first README/spec as gospel. | Ask follow-ups: “Simplify the milestones.” / “Remove anything that requires a backend.” / “Rewrite the requirements for a beginner-friendly app we can build in a few hours.” |
| Align on success criteria for v1 | “We’ll know it’s done when it feels good.” | Define done: “V1 is done when: we can add issues, see them in a list, change status, refresh the page and still see data (localStorage), and there are no obvious console errors.” |
| Use the spec as a living document, not static fluff | Writing a README once, never touching it again while the app drifts away from reality. | After each milestone, update the README: mark completed steps, adjust next milestone if needed. You can even ask AI: “Update the README milestones based on what we’ve already built.” |

##  **Module 2 – “Overcomplicated Tech Stack”:**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| Choose a minimal stack | “Let’s use Next.js, Prisma, Postgres, Redis, Docker, and Kubernetes for this tiny Issue Tracker.” | Standardize on: React \+ Vite \+ localStorage. For the course, explicitly say: “No backend, no DB, no auth in v1. Single-page app only.” |
| Prefer local-only for v1 | “We need user accounts, multi-tenant support, and role-based access for this internal tool.” | Define v1 as single-user, local-only. Data is stored in localStorage. Anything multi-user or cloud-sync is explicitly “future work,” not part of this course. |
| Use built-in or basic state management | “Let’s use Redux, Zustand, and React Query together for a three-component app.” | Keep it simple: use useState / useReducer in a few components. Only consider more complex state patterns if the app genuinely needs it (spoiler: this course app doesn’t). |
| Start with one page / one route | “We’ll need routing, nested layouts, and a full navigation system from the start.” | Build everything in a single main view first. Later, if needed, refactor into separate components—but still keep it one page for the course project. |
| Keep dependencies minimal | “Install 10 UI libraries, 3 date libraries, and 5 helper packages because we might need them later.” | For UI, pick one approach (e.g., Tailwind or simple CSS). Only add a package if you hit a real problem that core React/JS can’t solve simply. |
| Match library versions to reality | “Let’s use this Tailwind config I found online from 3 years ago and hope it works.” | Ask AI explicitly: “Assume Tailwind vX / React vY. Generate config for that version only.” Verify against docs before accepting. Keep config files as small and simple as possible. |
| Generate a tiny starter app, not a full template | “Give me a production-ready template with auth, theming, layouts, and a design system.” | Prompt: “Create the smallest possible React \+ Vite starter for the Issue Tracker: one App component with a placeholder title. No routing, no auth, no extra pages.” |
| Keep file structure flat at first | “Let’s create src/modules/issues/domain, src/modules/issues/infrastructure, src/shared/ui, src/core, etc.” | Use a flat structure: e.g., src/App.tsx, src/components/IssueList.tsx, src/components/IssueForm.tsx. Only move to folders when it’s truly needed—and even then, keep it shallow. |
| Avoid premature API/backend design | “Before we render anything, we need a REST/GraphQL API spec and DB schema for future features.” | For this course: no API. Simulate “data” as an array in state, then persist it with localStorage. Save backend thinking for later courses or v2 of the project. |
| Validate stack decisions with one simple scenario | “We’ll know if the stack works once 10 features are done.” | Test stack by implementing one tiny feature: hard-coded list of 3 issues. If that’s painful, the stack is too heavy. If it’s easy, proceed—but keep everything as small and simple as in that step. |

## **Module 3 – “Prompt & Pray” (All-at-once Coding):**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| Ask AI to plan before coding | “Write all the React code for the entire Issue Tracker app.” | First prompt: “Based on this README, outline your implementation plan in 3–7 steps. Don’t write any code yet.” Only after reviewing/adjusting the plan do you say: “Now implement step 1 only.” |
| Work in tiny, testable steps | “Add the issue list, form, filters, status changes, and localStorage in one go.” | Break it down: “Implement just a static issue list with hard-coded data.” Next: “Now add a basic form that only logs the input.” Next: “Now wire the form to update the list.” |
| Limit each prompt to one clear goal | “Fix the layout, add validation, and also refactor the state management while you’re at it.” | Use tight prompts: “Only add client-side validation to the issue form for required fields. Don’t change layout or state logic.” |
| Tell AI what not to change | “Here’s my repo, improve it.” (AI edits 10 files at once.) | Be explicit: “Modify only IssueForm.tsx. Do not touch any other files.” If more files are needed, list them: “You may edit IssueForm.tsx and IssueList.tsx only.” |
| Ask for options, not just code | “Give me the best way to implement this feature” (AI picks a complex approach). | Prompt: “Give me 2–3 ways to implement this feature, from simplest to most complex. Don’t write code yet.” Then choose the simplest option that meets the need. |
| Start with dummy/static data | “Connect everything to localStorage and complex state from the start.” | Step 1: hard-code 2–3 example issues. Step 2: add create/edit logic in memory. Step 3: only then introduce localStorage persistence. |
| Keep prompts concrete and observable | “Make it more robust and clean up the code.” | Tie prompts to behavior: “When I submit the form with an empty title, show an error under the input and don’t add the issue to the list.” |
| Use feedback loops after each change | “Paste code, don’t run it, ask for the next feature anyway.” | After AI changes code: run the app, test one thing, then say: “Here’s what happened when I tried it…” Paste errors/output and ask for a focused fix on that behavior only. |
| Stop scope creep inside a single prompt | “While you’re fixing the bug, also redesign the layout and add search.” | If you catch yourself stacking asks, split them: “First: fix this specific error. Second (separate prompt): add a simple text filter for the issue title.” |
| Use the word “minimal” aggressively in prompts | AI generates huge components with extra features, props, and abstractions “just in case.” | Add constraints: “Create the minimal component that satisfies this behavior. No extra props, no config objects, no reusable abstractions unless strictly necessary.” |

## **Module 4 – “Context Starvation” (No Docs, No Screenshots, No Versions):**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| State your stack \+ versions clearly | “Here’s my code, fix it.” (No mention of React/Tailwind versions, build tool, etc.) | Start with: “I’m using React 18 with Vite and Tailwind v3. Data is in localStorage, no backend.” Ask AI to assume those versions and stick to them. |
| Share exact error messages | “It’s not working, please fix” (no error text, no logs). | Copy-paste the full error message \+ relevant code: “Here’s the console error and the IssueForm.tsx file. Fix only what’s needed to resolve this error.” |
| Paste small, focused code snippets | Dumping the entire repo into one prompt and saying “What’s wrong?” | Send only the relevant file or function first. If needed, follow with: “If you need another file, ask me specifically.” |
| Provide relevant docs or snippets | Letting AI guess API or library behavior from memory, even if it’s outdated. | Paste the small piece of docs you’re using: “Here’s the Tailwind docs for flexbox layout. Use this style to fix the IssueList layout.” Tell AI to follow those docs, not its own assumptions. |
| Use screenshots for UI/layout issues | “The layout looks weird, fix it” with no visual, just vague descriptions like “it’s ugly” or “off.” | Take a screenshot of the broken UI and say: “Here’s how it looks. The cards are squished and too close together. Adjust spacing in IssueList.tsx only so cards are evenly spaced.” |
| Repeat key constraints regularly | “Improve the app” after 20 messages, expecting AI to remember it’s local-only with no backend. | Remind AI: “Quick recap: local-only Issue Tracker, single page, no auth, localStorage for persistence. Keep any changes within this scope.” |
| Tell AI what you already tried | “It’s still broken” without mentioning previous attempts or changes. | Say: “I tried your last fix, but now I get this new error. Here’s the updated code and the new error message. Don’t change anything unrelated to this error.” |
| Use “here is the current state” summaries | Long back-and-forth where AI loses track and suggests changes to old code that no longer exists. | Occasionally ask: “Summarize what you think the current app structure and behavior are.” Correct it, then say: “Use this corrected summary as the source of truth going forward.” |
| Give concrete visual/behavioral goals | “Make the UI nicer” or “Improve the layout” with no specifics. | Be specific: “Make the issue cards align in a single column on mobile and two columns on desktop. Don’t change colors, only spacing and layout.” |
| Clarify file names and locations | “Change the list component” when there are multiple similar components (List, IssueList, TaskList, etc.). | Refer to files explicitly: “Edit src/components/IssueList.tsx only. That’s the component that renders the list of issues.” |
| Start a fresh chat when context is polluted | Very long conversation where AI keeps misremembering the codebase and suggesting outdated fixes. | Open a new chat and paste: (1) short project summary, (2) current key files, (3) current bug or goal. Tell students: “Fresh context is often faster than fighting a confused model.” |
| Ask AI to state its assumptions before changing code | AI silently assumes different versions, patterns, or layouts than what you’re actually using. | Prompt: “Before suggesting a fix, list your assumptions about the stack, file structure, and current layout. I’ll confirm or correct them first.” |

## **Module 5 – “Never Testing, Just Trusting”:**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| Run the app after every meaningful AI change | Paste new code, don’t start the dev server, immediately ask for the next feature. | Make it a rule: “After each AI code change, run the app and try the new behavior once.” No new prompts until you’ve actually seen what happens. |
| Check the console/logs every time | “It doesn’t work” but no one has even opened the browser console or terminal. | Teach: open DevTools / terminal and look for red errors. Copy the exact message \+ relevant code into your prompt: “Here’s the error and the file. Fix just this.” |
| Test one thing at a time | Click around randomly, try everything at once, then say “something is broken somewhere.” | After a change, test only the newly added behavior: e.g., “Only test adding a new issue via the form, nothing else.” This isolates where the bug is. |
| Reproduce the bug clearly | “Sometimes it breaks, idk why” with no steps to reproduce. | Write a short script: “Steps: 1\) Open app, 2\) Click ‘Add issue’, 3\) Leave title empty, 4\) Click Save → app crashes.” Send this along with the error/stack trace. |
| Keep tests manual but focused at first | Trying to set up a full, perfect automated test suite before the app even renders a list. | Start with simple manual checks: “Can I see the list? Can I add an issue? Does it stay on refresh?” Once stable, ask AI: “Generate 2–3 basic tests for this function/component.” |
| Use AI to help debug, not guess | “Something’s wrong, fix it” without any evidence, hoping AI magically knows. | Provide inputs and outputs: “When I submit this data, I expect X but get Y. Here is the code and the actual result.” Ask: “What are the likely causes? Suggest a minimal fix.” |
| Keep changes small so failures are small | Let AI refactor multiple components \+ logic layers in a single giant patch. | Enforce: “Change only this component / function for now.” If the change is big, split it into 2–3 prompts and test after each one. |
| Revert quickly when things get messy | Spend an hour trying to patch a broken, over-modified codebase instead of rolling back to the last good state. | Show how to use Git/IDE history: “If 2–3 fixes fail and code gets ugly, revert to the last working commit/checkpoint and ask AI for a simpler approach.” |
| Add simple guards/validation early | Only realize input edge cases (empty title, super long text) break things once users hit them. | Prompt: “Add minimal validation so the issue title is required; show an inline error instead of crashing. Don’t add any extra libraries.” Then test those edge cases explicitly. |
| Use “test checklist” per milestone | Declare a milestone “done” after eyeballing the UI once. | For each milestone, define 3–5 checks: e.g., for the Issue Tracker: “Can I: (1) see default issues, (2) add one, (3) change status, (4) refresh and still see data?” Only mark done when all pass. |
| Ask AI to explain failing behavior | Stare at failing code, feel lost, ask AI for a full rewrite. | Instead of “rewrite everything,” ask: “Given this function and these steps to reproduce, explain why it fails and propose the smallest change to fix it.” |
| Treat red errors as information, not disasters | Panic or give up when a big red stack trace appears. | Normalize: “Good, now we know what’s wrong.” Copy the message, highlight the important part, and feed it back: “Focus on this part of the error; what does it mean and how do we fix just that?” |

## **Module 6 – “Ghost Projects” (No Version Control, No Safety Net):**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| Initialize Git from the start | “I’ll put everything in one folder and zip it if I need a backup.” | As soon as the project exists: run git init, git add ., git commit \-m "Initial Issue Tracker setup" and tell students this is non-negotiable for vibe coding projects. |
| Commit at meaningful milestones | Coding for hours with no commits, then everything breaks at once. | Define milestones (layout, list, form, localStorage) and commit after each: e.g., git commit \-m "Add static issue list", \-m "Add issue form", etc. |
| Write clear commit messages | “fix”, “stuff”, “changes” as commit messages. | Teach a simple pattern: \<scope\>: \<what changed\> like issues: add basic form or storage: persist issues to localStorage. |
| Use Git as a rollback button | Spending an hour trying to undo a bad AI-generated refactor manually. | Show: git log → pick previous commit → git reset \--hard \<hash\> (or IDE rollback). Message: “If AI wrecks it twice, revert and try a simpler prompt.” |
| Create small, focused branches (optional, later) | Doing risky changes directly on main with no isolation. | For slightly bigger experiments: git checkout \-b feature/localstorage, work there, then merge back when stable. Keep this lightweight; no need to teach full GitFlow. |
| Use GitHub as a remote backup & portfolio | Project only lives on local machine; lost or forgotten once the course ends. | Show how to create a GitHub repo and push: git remote add origin ..., git push \-u origin main. Explain it’s both a backup and proof of work for their learning. |
| Commit before major AI edits | Letting AI change multiple files without a clean snapshot to go back to. | Habit: “Before asking AI for a big change, make a commit.” If the change fails, reset to that commit instead of hand-undoing. |
| Use diffs to understand AI changes | Accepting whatever AI pasted without seeing what actually changed. | Teach viewing diffs: git diff or IDE diff. Ask AI: “Here is the diff: explain what changed and whether anything looks risky or unnecessary.” |
| Document progress in README \+ history | README written once at the start, never updated; code and docs quickly drift apart. | After each milestone, update README (or let AI do it from git log) and commit: docs: update README for localStorage support. |
| Tag or mark course completion points | Finishing the app but having no clear markers of “v1 done” in the repo. | At the end, make a final commit like release: v1 simple issue tracker or add a Git tag. This becomes the clean baseline for any future experiments or refactors. |

## **Module 7 – “Copy-Paste Zombie” (No Understanding of the Code):**

| Pattern (Good Practice) | Antipattern Example | Fix (What to Do / Teach Instead) |
| :---- | :---- | :---- |
| Ask AI to explain code in plain language | “I have no idea what this file does, but it works, so I’ll never touch it.” | Prompt: “Explain this file like I’m a beginner. What are the main parts and what do they do?” Then paraphrase the explanation in your own words to check understanding. |
| Use AI as a code tutor, not just a generator | Only using AI to spit out new code, never to clarify concepts or patterns. | Regularly ask: “Why did you choose this pattern? What are the trade-offs? Is there a simpler alternative?” Treat responses as mini-lessons, not just instructions. |
| Add inline comments for key logic | Large functions with no comments, future-you has no clue what’s happening. | Ask: “Add minimal, helpful comments to this function explaining inputs, outputs, and main steps. Don’t over-comment trivial lines.” Review and keep only comments that genuinely help. |
| Summarize components and data flow | “Data somehow appears in the UI; I don’t know where it comes from or where it’s stored.” | Prompt: “Summarize how data flows through this app in 5 bullet points. Where is state created, how is it passed, and where is it saved (e.g., localStorage)?” |
| Name things clearly and consistently | Variables like x, data1, arr, components named MyComponent for everything. | Ask AI: “Propose clearer names for these variables and components based on what they actually represent. Then show the refactored code.” Approve/adjust, then adopt the better names. |
| Refactor messy code with guidance | Keeping a huge “God component” because you’re afraid to touch it. | Prompt: “This component feels too big. Suggest a refactor plan to split it into 2–3 smaller components. Show the smallest, safest change first.” Implement one small refactor at a time and test after each. |
| Use small Q\&A loops on confusing blocks | Staring at a complex hook or condition and just hoping it doesn’t break. | Copy the block and ask: “What does this condition/hook do? In what cases will it run, and what’s the expected outcome?” Follow up with: “Can we simplify this?” |
| Keep a “mental map” or notes of the system | Every time you return to the project, you have to re-ask AI “what is this app again?” | Maintain a short section in README: “Architecture overview”. Ask AI to generate/update it: “Summarize the current architecture in 5–7 bullets, then I’ll paste it into the README.” |
| Learn one concept per feature | Adding features without understanding any new idea (state, props, effects, storage) behind them. | For each milestone, pick one concept to actually learn: e.g., when adding localStorage, ask: “Explain how this localStorage logic works and what happens on initial load vs re-render.” |
| Treat confusion as a signal to slow down | Feeling lost, so you speed up and ask AI for bigger and bigger rewrites. | When you’re confused, pause feature work and ask: “Before we add anything else, help me understand this file. Then propose one small clean-up to make it easier to read.” |

