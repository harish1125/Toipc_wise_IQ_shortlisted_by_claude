# Git Interview Questions

120 unique questions (duplicates across source PDFs removed).

---

## 1. How do you roll back a bad deployment in a GitOps model?

```text
Revert the offending commit in Git (via `git revert` to preserve history) and let ArgoCD/Flux automatically re-
  sync the cluster to the previous known-good state — the rollback is a Git operation, not a manual kubectl/helm
  command against the cluster.

9. Monitoring, Logging & Observability
```

<sub>Source: 100devopsinterview</sub>

## 2. Explain git reset vs git revert.

```text
`git reset` moves the branch pointer backward, optionally discarding commits (--hard) or keeping changes
staged/unstaged (--soft/--mixed) — rewrites history, unsafe on shared branches. `git revert` creates a new
commit that undoes a previous commit's changes — safe for shared history.
```

<sub>Source: 100devopsinterview</sub>

## 3. What's the difference between git merge and git rebase?

```text
Merge creates a new commit combining two branch histories, preserving full history but adding merge
commits. Rebase replays your commits on top of the target branch, producing a linear history — cleaner but
rewrites commit hashes, so avoid rebasing shared/public branches.
```

<sub>Source: 100devopsinterview</sub>

## 4. What is a detached HEAD state?

```text
It happens when you check out a specific commit instead of a branch — HEAD points directly to a commit, not
a branch reference. Any new commits made here aren't attached to a branch and can be lost unless you create a
new branch to save them.
```

<sub>Source: 100devopsinterview</sub>

## 5. How do you resolve a merge conflict?

```text
Git marks conflicting sections with <<<<<<<, =======, >>>>>>> markers in the file. You manually edit to
keep the correct code, remove the markers, then `git add` the resolved file and `git commit` (or `git rebase --
continue` if mid-rebase).
```

<sub>Source: 100devopsinterview</sub>

## 6. How do you undo the last commit but keep the changes?

```text
`git reset --soft HEAD~1` removes the commit but keeps changes staged. Use `--mixed` (default) to unstage
  them too, or `--hard` only if you want to discard the changes entirely.

3. CI/CD Pipelines
```

<sub>Source: 100devopsinterview</sub>

## 7. Explain the Git branching strategy.

```text
Most common: Gitflow

     • main/master → Stable production
     • develop → Active development
     • feature/ → New features
     • release/ → Pre-production
     • hotfix/ → Quick patches on production
```

<sub>Source: 2/DevOps Interview Cheat Sheet; devops over all/1785088617045; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. Difference between git clone vs git fork, merge vs rebase

```text
• Clone: Copy repo locally
• Fork: Copy repo under your account
• Merge: Combines changes with merge commit
• Rebase: Rewrites commit history for cleaner log
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 9. If you lost .git folder — how to restore?

```text
You cannot fully restore.
You must reinitialize:

git init
git remote add origin <url>
git fetch
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 10. What is .git folder?

```text
It stores:
     • Repo history
     • Branches
     • Objects
     • Configuration
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 11. How to combine multiple commits into single commit?

```text
git rebase -i HEAD~n
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 12. What’s the difference between git reset and git revert ?

```text
• reset rewrites history (danger in shared branches)
        • revert makes a new commit to undo changes (safe)
Commands:

   git reset --hard <commit>
   git revert <commit>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 13. How do you handle merge conflicts?

```text
Pull latest, resolve conflict markers, then commit.

   git pull
   # edit files
   git add .
   git commit -m "Resolve conflicts"
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 14. When to use rebase?

```text
Rebase keeps clean linear history but should be avoided on public/shared branches.

   git rebase main
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 15. How do you save work temporarily?

```text
git stash
   git stash list
   git stash pop
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 16. How do you undo a commit already pushed to main?

```text
A (safe):

   git revert <commit_id>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 17. How do you apply one commit from another branch?

```text
git cherry-pick <commit_id>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 18. Document & Communicate

```text
• ✅ Record which files caused conflicts and how they were resolved
    • ✅ Notify team members if multiple contributors are affected
    • ✅ Encourage smaller, frequent merges to reduce future conflicts

✅ Tip:

    • Use feature branches and pull requests to reduce direct conflicts on the main branch.
         Consider code ownership, clear responsibilities, and pre-merge pipeline checks to minimize
         conflicts in critical areas.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 19. Attempt Merge Locally

```text
git merge <other-branch>

• ✅ Identify conflicting files
• ✅ Conflicts are marked in files with:

      <<<<<<< HEAD
      <your changes>
      =======
      <other branch changes>
      >>>>>>> branch-name
```

<sub>Source: 2/devops-interview-part-04</sub>

## 20. Stage and Commit Resolved Files

```text
NAVEEN R

     git add <resolved-files>
     git commit -m "Resolved merge conflict with <branch-name>"

    • ✅ Ensure all resolved files are included in the commit
```

<sub>Source: 2/devops-interview-part-04</sub>

## 21. Fetch Latest Changes

```text
git fetch origin
      git checkout <branch>
      git pull origin <branch>

• ✅ Ensure your branch is up to date with remote
```

<sub>Source: 2/devops-interview-part-04</sub>

## 22. Push Changes

```text
git push origin <branch>

• ✅ Pipeline can now resume with a clean merge
```

<sub>Source: 2/devops-interview-part-04</sub>

## 23. What is GitFlow branching strategy?

```text
Akhilesh Chaudhari  Page 47  TechShiksha

 Ans: GitFlow is a branching model with main, develop, feature, release, and hotfix
 branches. Main contains production code; develop is integration branch. Features
 branch from develop (feature/login), merged back via PR. Release branches
 (release/1.0) branch from develop, receive only bug fixes, merged to both main and
 develop. Hotfix branches (hotfix/security-patch) branch from main for urgent
 production fixes, merged to both main and develop. GitFlow suits release-based
 delivery with scheduled releases. For continuous delivery, Trunk-Based Development
 (TBD) is preferred — developers commit to main/trunk daily using feature flags, with
 short-lived feature branches < 1 day.
```

<sub>Source: 300 aws questions</sub>

## 24. How does AWS CodeCommit compare to GitHub?

```text
CodeCommit is AWS's fully managed Git repository service — private repos with
 IAM-based authentication, no third-party dependencies, and tight AWS service
 integration. Data is encrypted at rest with KMS. GitHub is the industry-standard
 platform with a broader ecosystem, better collaboration features (PRs, code review,
 Actions CI/CD), and larger community. Most organizations choose GitHub for
 developer experience and CodePipeline + GitHub integration. CodeCommit is preferred
 when data residency, compliance, or strict AWS-only tooling is required.
```

<sub>Source: 300 aws questions</sub>

## 25. How do you resolve conflicts during a rebase in Git?

```text
To resolve conflicts during a rebase:

    • Identify the conflicting files: Git will indicate which files have conflicts.
    • Manually resolve conflicts: Edit the conflicting files to resolve the differences.
    • Stage the resolved files: Use git add <filename> to mark conflicts as resolved.
    • Continue the rebase: Use git rebase --continue to proceed with the rebase.
    • If necessary, abort the rebase: Use git rebase --abort to revert to the state before

         the rebase started.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 26. Explain the concept of Git hooks and provide an example.

```text
Git hooks are scripts that run automatically at specific points in the
         Git workflow, such as before or after commits, merges, and pushes. They can
         be used to enforce policies, run tests, or automate tasks. For example, a pre-
         commit hook can be used to run linting checks on the code before allowing a
         commit. You can create a pre-commit hook by adding a script to
         the .git/hooks/pre-commit file.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 27. What is Git rebase, and how is it different from Git merge?

```text
Git rebase is a command that allows you to move or combine a
         sequence of commits to a new base commit. It is different from Git merge in
         that rebase rewrites the commit history to create a linear sequence of
         commits, while merge preserves the history as is and creates a new merge
         commit. Rebase is useful for keeping a clean and linear project history.
```

<sub>Source: 300 devops ; devops interview; devops interview1; devops over all/300+ Devops scenario</sub>

## 28. How do you use Git tags, and what are they used for?

```text
Git tags are used to mark specific points in the repository's history as
         important. They are commonly used to mark release points (e.g., v1.0.0). Tags
         can be lightweight (a simple reference) or annotated (with additional

         metadata). You can create a tag using git tag <tagname> and push it to the
         remote repository using git push origin <tagname>.
```

<sub>Source: 300 devops ; devops interview; devops over all/300+ Devops scenario</sub>

## 29. What are Git submodules, and how are they used?

```text
Git submodules are a way to include and manage external
         repositories within a main repository. They are useful for keeping
         dependencies or libraries as separate repositories while maintaining a
         reference to them. You can add a submodule using git submodule add
         <repository> and update it with git submodule update.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 30. Explain the concept of branching and merging in Git.

```text
Branching allows developers to create a separate copy of the
         codebase to work on new features or bug fixes without affecting the main
         codebase. Merging is the process of integrating changes from different
         branches back into the main branch.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 31. How do you handle conflicts in Git?

```text
Conflicts in Git occur when changes from different branches clash. To
         resolve conflicts, you need to manually edit the conflicted files, marking the
         changes to keep and removing the conflicting markers, and then commit the
         resolved changes.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 32. What is a pull request?

```text
A pull request is a method of submitting contributions to a project. It
         allows developers to notify team members that they have completed a feature
         or bug fix and request that their changes be reviewed and merged into the
         main branch.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 33. What is Git, and how is it used in DevOps?

```text
Git is a distributed version control system used to track changes in
         source code during software development. It enables multiple developers to
         work on the same project simultaneously and helps manage code versions.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 34. What is a Git repository?

```text
A Git repository is a storage location for the project's code and its
         version history. It contains all the files and directories for the project, as well as
         metadata about the project’s revisions.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 35. A secret (API key) was accidentally committed and picked up by your pipeline and pushed into a public Docker image. What's your immediate response and long-term fix?

```text
Immediately rotate/revoke the leaked credential, remove the image from the registry or
mark it private, and purge the secret from git history (git filter-repo/BFG). Long-term: add
pre-commit and pipeline secret-scanning (gitleaks/truffleHog), move secrets to a vault
(AWS Secrets Manager/HashiCorp Vault), and never bake secrets into images.
```

<sub>Source: 50 real time production</sub>

## 36. A teammate force-pushed to main and overwrote several commits. How do you recover and prevent this in the future?

```text
Recover the lost commits using 'git reflog' on a local clone that still has them, or restore
from the last known-good commit hash, then push the fix. Prevent recurrence by
protecting the main branch (require PRs, disable force-push, require status checks) in
the repo settings.
```

<sub>Source: 50 real time production</sub>

## 37. How do you structure a Git branching strategy for a team doing frequent production releases?

```text
Trunk-based development with short-lived feature branches works well for frequent
releases: small PRs merged into main behind feature flags, automated CI on every PR,
and tagged releases cut directly from main, avoiding long-lived branches that cause
painful merge conflicts.
```

<sub>Source: 50 real time production</sub>

## 38. You need to hotfix production but your main branch has unfinished, unstable feature work merged in. What's your approach?

```text
Cherry-pick just the hotfix commit onto a branch created from the last stable production
tag/release branch, deploy that, then separately ensure the fix also gets merged forward
into main so it isn't lost in the next release.
```

<sub>Source: 50 real time production</sub>

## 39. EngiDock has 8 developers working on the same repo. Two hotfixes, one new feature, and one refactor are all in progress simultaneously. What Git branching strategy do you recommend and why?

```text
I recommend GitHub Flow (simplified) for EngiDock's team size, or GitFlow if they have
     scheduled releases. Let me compare both and recommend the right one.

     GitHub Flow: Only two permanent branches (main and feature branches). Simple, fast, great
     for teams doing continuous deployment. Every feature branch → PR → merge to main →
     deploy. Hotfixes are just feature branches with priority.

     GitFlow: Has main, develop, feature/*, release/*, hotfix/*. Better for teams with
     scheduled releases and multiple versions in production.

     For EngiDock (web SaaS, continuous deployment): GitHub Flow is recommended.

GitHub Flow for EngiDock:

main ──────────────────────────────────────────────────▶ PRODUCTION

Feature:   main ──▶ feature/course-search ──▶ PR ──▶ merge to main
Hotfix:
Refactor:  main ──▶ hotfix/payment-bug ──▶ PR ──▶ merge to main

           main ──▶ refactor/db-layer     ──▶ PR ──▶ merge to main

Rules:

✅ Always branch from main
✅ Open PR early (draft PRs for WIP)
✅ CI must pass before merge
✅ Minimum 2 approvals
✅ Merge = immediate deploy to production
❌ No direct commits to main

•••••• Memory Tip — Highway On-ramp: main is the highway. Feature branches are on-ramps. You build

up speed on the on-ramp (develop your feature), then merge into the highway (main). You need
clearance (PR approval + CI) before merging.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 40. A developer accidentally merged broken code to main on Friday evening. EngiDock's site went down. How do you prevent this from happening again using Azure DevOps branch policies?

```text
Branch policies are like security checkpoints at an airport — no one gets through without
     clearing all checks. Here are the policies I would configure on the main branch in Azure
     DevOps → Repos → Branches → Branch Policies:

   BRANCH POLICIES FOR EngiDock → main branch

   ┌─────────────────────────────────────────────────────────────┐

   │ ✅ Require minimum 2 reviewers               │

   │ ✅ Require linked work item (trace to Jira/Boards ticket) │

   │ ✅ Build must succeed (CI pipeline gate)     │

   │ ✅ Comment resolution required before merge  │

   │ ✅ No direct pushes — PR only                │

   └─────────────────────────────────────────────────────────────┘

   Developer Flow:
      feature/* ──→ Pull Request ──→ CI Build runs ──→ 2 approvals ──→ Merge to mai
                                                                    ↑
                                                           [GATE: if build fails, merge is BLOCKED]

                                                                                                           

   •••••• Memory Tip — Airport Security: Every passenger (PR) must pass all scanners (policies). If one

   scanner fails, you don't board (merge). No exceptions, even for the pilot.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 41. A developer ran git push --force on the main branch and lost 3 commits that were already in production. How do you recover?

```text
Git's reflog is the rescue mechanism — it keeps a local history of every HEAD movement,
even after a force push. Think of reflog as a CCTV footage of your git history.

# Step 1: Find the lost commits via reflog
git reflog

# Output shows something like:                   ← lost commit
# abc1234 HEAD@{0}: push --force (destructive)    ← lost commit
# def5678 HEAD@{1}: commit: add payment feature
# ghi9012 HEAD@{2}: commit: fix login bug

# Step 2: Create a recovery branch from the lost state
git checkout -b recovery/force-push-fix ghi9012

# Step 3: Cherry-pick or merge lost commits back to main
git checkout main
git cherry-pick def5678
git cherry-pick ghi9012

# Step 4: Push to remote with --force-with-lease (safer than --force)
git push origin main --force-with-lease

# Prevention: Protect main branch in GitHub

# Settings → Branch protection → ✅ Require PR, ✅ Block force pushes

•••••• Memory Tip — CCTV Recovery: git reflog = CCTV footage. Even if someone destroys evidence

(force push), the camera recorded every moment. cherry-pick = going back to the footage, picking the
specific scenes you need, and replaying them.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 42. How can you ensure a script runs every time repository gets new commits through git push?

```text
There are three means of setting up a script on the destination repository to get
executed depending on when the script has to be triggered exactly. These means are
called hooks and they are of three types:

                                                                                                 DevOps Interview Questions

      Pre-receive hook: This hook is invoked before the references are updated when
      commits are being pushed. This hook is useful in ensuring the scripts related to
      enforcing development policies are run.
      Update hook: This hook triggers the script to run before any updates are
      actually made. This hook is called once for every commit which has been pushed
      to the repository.
      Post-receive hook: This hook helps trigger the script a er the updates or
      changes have been accepted by the destination repository. This hook is ideal for
      configuring deployment scripts, any continuous integration-based scripts or
      email notifications process to the team, etc.

Conclusion

DevOps is a culture-shi ing practice that has and is continuing to help lots of
businesses and organizations in a tremendous manner. It helps in bridging the gap
between the conflict of goals and priorities of the developers (constant need for
change) and the operations (constant resistance to change) team by creating a
smooth path for Continuous Development and Continuous Integration. Being a
DevOps engineer has huge benefits due to the ever-increasing demand for DevOps
practice.

Links to More Interview
Questions

C Interview Questions       Php Interview Questions  C Sharp Interview Questions

Web Api Interview           Hibernate Interview      Node Js Interview Questions
Questions                   Questions

Cpp Interview Questions     Oops Interview Questions Devops Interview Questions

Machine Learning Interview Docker Interview Questions Mysql Interview Questions
Questions

Css Interview Questions     Laravel Interview Questions Asp Net Interview Questions

Django Interview Questions Dot Net Interview Questions Kubernetes Interview
                                                                              Questions

Operating System Interview React Native Interview    Aws Interview Questions

Questions                   Questions

Git Interview Questions     Java 8 Interview Questions Mongodb Interview
                                                                   Questions

Dbms Interview Questions    Spring Boot Interview    Power Bi Interview Questions
                            Questions

Pl Sql Interview Questions  Tableau Interview        Linux Interview Questions
                            Questions

Ansible Interview Questions Java Interview Questions Jenkins Interview Questions
```

<sub>Source: Important DevOps Interview Questions</sub>

## 43. What are the various branching strategies used in the version control system?

```text
Branching is a very important concept in version control systems like git which
facilitates team collaboration. Some of the most commonly used branching types
are:
Feature branching

      This branching type ensures that a particular feature of a project is maintained
      in a branch.
      Once the feature is fully validated, the branch is then merged into the main
      branch.
Task branching

      Here, each task is maintained in its own branch with the task key being the
      branch name.
      Naming the branch name as a task name makes it easy to identify what task is
      getting covered in what branch.
Release branching

                                                                                                 DevOps Interview Questions

      This type of branching is done once a set of features meant for a release are
      completed, they can be cloned into a branch called the release branch. Any
      further features will not be added to this branch.
      Only bug fixes, documentation, and release-related activities are done in a
      release branch.
      Once the things are ready, the releases get merged into the main branch and are
      tagged with the release version number.
      These changes also need to be pushed into the develop branch which would
      have progressed with new feature development.
The branching strategies followed would vary from company to company based on
their requirements and strategies.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 44. What are the steps to be undertaken to configure git repository so that it runs the code sanity checking tooks

```text
before any commits? How do you prevent it from happening
     again if the sanity testing fails?

                                                                                                 DevOps Interview Questions

Sanity testing, also known as smoke testing, is a process used to determine if it’s
reasonable to proceed to test.
Git repository provides a hook called pre-commit which gets triggered right before a
commit happens. A simple script by making use of this hook can be written to
achieve the smoke test.

The script can be used to run other tools like linters and perform sanity checks on the
changes that would be committed into the repository.

The following snippet is an example of one such script:

   #!/bin/sh
   files=$(git diff –cached –name-only –diff-filter=ACM | grep ‘.py$’)
   if [ -z files ]; then
   exit 0
   fi
   unfmtd=$(pyfmt -l $files)
   if [ -z unfmtd ]; then
   exit 0
   fi
   echo “Some .py files are not properly fmt’d”
   exit 1

The above script checks if any .py files which are to be committed are properly
formatted by making use of the python formatting tool pyfmt. If the files are not
properly formatted, then the script prevents the changes to be committed to the
repository by exiting with status 1.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 45. What are the steps to be undertaken to configure git repository so that it runs

```text
the code sanity checking tooks before any commits? How do you prevent it from
happening again if the sanity testing fails?
```

<sub>Source: Important DevOps Interview Questions</sub>

## 46. What is the difference between Git and GitHub?

```text
• Git is a distributed version control system (DVCS) — a piece of software, run locally,
         that tracks changes to files over time (commits, branches, merges, diffs, history) and
         allows distributed collaboration without requiring a central server. It’s a command-line
         tool (and library) that works entirely offline.

   • GitHub is a cloud-hosted platform/service built around Git — it hosts remote Git
         repositories and adds collaboration and DevOps tooling on top: pull requests/code
         review, Issues, GitHub Actions (CI/CD), GitHub Packages/Container Registry, project
         boards, wikis, access control, and integrations. GitHub is one of several such platforms
         — GitLab and Bitbucket are direct competitors offering similar hosting-plus-tooling
         around the same underlying Git protocol.

In short: Git is the version-control tool itself; GitHub is a company/product that hosts
Git repositories in the cloud and layers collaboration and automation features on top
of it. You can use Git without ever touching GitHub (e.g., a self-hosted Git server), but GitHub
cannot exist without Git.

AI in DevOps (AIOps)

Bonus Production Scenario

Incident: At 2:00 AM, multiple services are continuously restarting their Pods, and no engineer
is immediately available. How can AI-driven automation detect, diagnose, and remediate this
without human intervention?
1. Detection (Intelligent Monitoring / Anomaly Detection) - Prometheus/metrics pipelines
feed an AIOps anomaly-detection layer (e.g., machine-learning-based baselining in
Datadog/Dynatrace, or open-source tools like Prometheus’s anomaly-detection exporters) that
flags the restart-count spike as anomalous against historical baselines — faster and more
precisely than static thresholds, and without needing an engineer to have pre-defined “restart
count > X” for every service. - Correlated signals (CPU/memory saturation, OOMKilled events,
readiness probe failures, error-rate spikes in traces) are automatically clustered so the system
recognizes this as one incident spanning multiple services, not many independent alerts —
reducing alert noise (alert correlation/deduplication).
2. Diagnosis (Root-Cause Analysis) - An AIOps/log-analysis layer (e.g., LLM-assisted log
summarization, or platforms like Dynatrace Davis/BigPanda) automatically correlates the
timing of the restarts with recent changes: a deployment rollout, a ConfigMap/Secret change, a
dependent database going unavailable, or a node running out of memory. - Kubernetes events
(OOMKilled, CrashLoopBackOff, Liveness probe failed) plus trace data pinpoint
whether it’s an application bug, resource exhaustion, or an upstream dependency failure — an
LLM-based assistant can summarize the relevant logs/events into a plain-language likely-cause
hypothesis for the eventual on-call review, even if it also acts immediately.

3. Self-Healing (Automated Remediation) - Kubernetes’ own built-in self-healing is the
first line of defense: restartPolicy, liveness/readiness probes, and the ReplicaSet controller
already attempt to recover automatically (Q4) — often the incident partially resolves itself. - If
restarts continue, GitOps-based automated rollback: Argo CD/Flux (or Argo Rollouts’
automated analysis) detects that the current sync’d revision correlates with the failure and
automatically rolls back to the last known-good Git revision — no human needed to git
revert or kubectl rollout undo manually. - Operators encode remediation logic
directly: a custom Operator (Q7) watching for a specific failure signature can take an
automated action (e.g., restart a StatefulSet member cleanly, fail over a database primary, scale
resources). - Predictive autoscaling: if the pattern is resource exhaustion, an ML-driven
autoscaler (predictive HPA/VPA, or cloud-native predictive scaling) can pre-emptively add
capacity based on learned traffic patterns rather than reacting only after saturation. - Circuit
breaking / traffic shifting: a service mesh (Istio/Linkerd) can automatically eject unhealthy
endpoints from the load-balancing pool and shift traffic to healthy replicas or a fallback/canary
version.
4. Escalation with Context (When Full Auto-Remediation Isn’t Enough) - If automated
remediation doesn’t resolve the issue within a defined window, an AIOps platform pages the
on-call engineer — but with a pre-built incident summary (affected services, likely root
cause, correlated changes, remediation already attempted) generated automatically,
dramatically cutting time-to-diagnose versus waking someone up with only a raw alert. -
Runbook automation platforms (Rundeck, PagerDuty Runbook Automation, or custom
operators) can execute a pre-approved remediation runbook automatically before ever paging a
human, reserving human intervention for genuinely novel failures.
5. Post-Incident Learning - The incident, its root cause, and the remediation that worked (or
didn’t) feed back into the anomaly-detection model and the runbook library, so the same
failure signature is recognized and auto-remediated even faster next time — closing the loop
that makes AIOps genuinely improve over time rather than just being a static rule engine.
Summary: the 2 a.m. incident is handled by a layered stack — Kubernetes-native self-healing
(restarts/replacement Pods) as the immediate first responder, GitOps-driven automated
rollback and service-mesh traffic shifting as the next layer, ML-based anomaly detection and
correlation to recognize and diagnose the issue quickly, and AI-assisted, context-rich escalation
only if automated remediation genuinely can’t resolve it — minimizing both downtime and the
need to wake an engineer at all.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 47. Implement — start a fresh context, feed in the approved plan, and let an implementation subagent execute it while an auto-invoked skill keeps documentation current.

```text
11. Verify — the agent runs tests and the linter, reads the results, and iterates until the checks pass.
    12. Review — you review logic, security, and edge cases; a code-review plugin or Reviewer agent

        adds a second pass; then commit and open a PR.
Why this works: planning stays in a focused context, heavy implementation happens in isolation, skills
handle documentation on their own, and hooks enforce quality deterministically. Each primitive does
exactly the job it is best at. For a job too big for one conversation, swap the single implementation step
for a dynamic workflow or an agent team (Part XI).

                                                                                                            The Practical Handbook of Claude Code & GitHub Copilot

Part XVII — Choosing Between and Combining the Tools

Chapter 41. Feature-by-Feature Comparison

The two tools share a vocabulary but differ in emphasis. This map pairs equivalents so you can move
fluently between them.

                      Figure. Concept map pairing Claude Code and GitHub Copilot equivalents.

Concept               Claude Code                              GitHub Copilot
Project memory        CLAUDE.md (hierarchical) + rules         copilot-instructions.md + *.instructions.md
                                                               Agent Skill (SKILL.md) — same open
Reusable workflow     Skill (SKILL.md)                         standard
                                                               Prompt file (*.prompt.md)
Named command         Slash command (unified with skills)      Custom agent (*.agent.md)
Persona / role        Subagent                                 Agent hooks (JSON, preview)
Lifecycle automation  Hooks (settings.json)                    Plan mode in CLI / agent mode
Planning safety       Plan mode + checkpoints                  Agent mode + cloud coding agent
Parallelism           Subagents, agent view, teams, workflows  Plugin / extension
Packaging             Plugin + marketplace                     MCP (.vscode/mcp.json)
External systems      MCP (stdio / HTTP)                       Cloud coding agent, agentic workflows
Background execution  Headless (claude -p), scheduled tasks

Chapter 42. Strengths, Fit, and Combining Them

                                                                                                            The Practical Handbook of Claude Code & GitHub Copilot

Where each tends to shine
    • Claude Code — terminal-native, general computer automation, deep agentic loops, plan mode
        plus checkpointing, rich parallel-orchestration options, and a clean skills-first extensibility model.
        Strong when the work spills beyond the editor.
    • GitHub Copilot — tight GitHub integration, best-in-class inline completion and Next Edit
        Suggestions, a broad product family (chat, agent mode, CLI, cloud agent, code review), and strong
        enterprise governance.

Because skills, MCP servers, and even instruction conventions increasingly follow shared open standards,
the tools are complementary rather than mutually exclusive. Many engineers use Copilot's inline
completion and PR integration for day-to-day flow while reaching for Claude Code's terminal agent for
larger automation — and a skill written once serves both.

  DECISION SHORTCUT Standardise on whichever integrates best with your existing platform (GitHub-
  centric teams lean Copilot; terminal- and automation-heavy work leans Claude Code), then invest in the
  shared layer — instructions, skills, and MCP — so your knowledge and assets are portable.

                                        The Practical Handbook of Claude Code & GitHub Copilot

Appendices

Appendix A. Claude Code Command Quick Reference

Command / shortcut                      Purpose
claude                                  Start an interactive session
claude --version                        Print the installed version
claude -p "..."                         Headless: run one task and print the result
claude -p ... --output-format json      Structured output (result, session_id, cost)
claude --bare -p ...                    Reproducible headless run (skips auto-discovery)
claude mcp add / list                   Register or list MCP servers
claude agents                           Open the agent-view control room (research preview)
/init · /memory                         Draft and refine CLAUDE.md
/plan                                   Enter read-only plan mode
/model · /effort · /status              Switch model; set reasoning effort; show current
/rewind (or Esc Esc)                    Open the checkpoint / rewind menu
/context · /compact · /clear            Inspect, compress, or reset the conversation
/hooks · /mcp · /permissions · /config  Configure hooks, servers, rules, settings
/sandbox                                Open the sandbox panel (mode, overrides, config)
/tasks · /background · /batch           Manage parallel and background work
/deep-research                          Run the built-in dynamic workflow
/code-review · /security-review         Multi-agent correctness and security review
/resume · /branch · /fork · /subtask    Return to, branch, copy, or fork a conversation
/schedule                               Create a scheduled cron task
Shift+Tab · Ctrl+T · Ctrl+B             Cycle modes; toggle task list; background a task

Appendix B. GitHub Copilot Keyboard and Surface Reference

Action                                  Shortcut / Location
Accept inline suggestion                Tab
Dismiss suggestion                      Esc
Cycle suggestions                       Alt+] / Alt+[
Navigate / accept Next Edit Suggestion  Tab (then Tab)
Open Chat view                          Ctrl+Alt+I (Cmd+Alt+I on macOS)

                                            The Practical Handbook of Claude Code & GitHub Copilot

Action                         Shortcut / Location
Inline chat                    Ctrl+I (Cmd+I)
Run a prompt file              /prompt-name in chat
Select a custom agent          Agents dropdown in Chat
Add MCP resource               Add Context > MCP Resources
Assign the cloud coding agent  Assign a GitHub Issue to Copilot

Appendix C. File and Directory Cheat Sheet

Purpose                        Claude Code                              GitHub Copilot
Project memory / instructions  ./CLAUDE.md                              .github/copilot-instructions.md
Path-scoped rules              ~/.claude/rules/, ./src/**/CLAUDE.md     .github/instructions/*.instructions.md
Skills                         .claude/skills/<name>/SKILL.md           .github/skills/<name>/SKILL.md
Commands / prompts             .claude/skills/ (or /commands)           .github/prompts/*.prompt.md
Agents                         (subagent skill frontmatter)             .github/agents/*.agent.md
Hooks                          .claude/settings.json                    .github/hooks/*.json
Sandbox / settings             .claude/settings.json (sandbox.enabled)  .vscode/mcp.json (sandboxEnabled)
MCP config                     claude mcp add / settings                .vscode/mcp.json
Personal library               ~/.claude/skills/                        ~/.copilot/skills/

Appendix D. A 30-Day Adoption Plan

    13. Days 1-3 — Install both tools, authenticate, and complete a first small task in each. Learn the
        accept/dismiss and context commands.

    14. Days 4-7 — Write a CLAUDE.md and a copilot-instructions.md for one real project. Watch how
        much better sessions become.

    15. Days 8-14 — Author your first skill and your first prompt file for a task you repeat weekly. Practise
        plan mode and model switching on a real change.

    16. Days 15-21 — Add a hook that lints or formats after edits. Build one custom agent / subagent for
        a specialised role such as reviewing.

    17. Days 22-27 — Connect one MCP server, enable sandboxing, and try a parallel-work mode
        (subagents or /batch). Try the cloud coding agent on an issue.

    18. Days 28-30 — Package your setup: a plugin (Claude Code) or a shared .github/ folder (Copilot).
        Write a short team runbook and metrics you will track.

                      The Practical Handbook of Claude Code & GitHub Copilot

Appendix E. Glossary

Term                  Meaning
                      A mode where the assistant plans and executes multi-step, multi-file work
Agent mode            autonomously
                      Experimental Claude Code feature: peer sessions with a shared task list and
Agent teams           messaging
                      A control screen for dispatching and monitoring background Claude sessions
Agent view            An automatic snapshot of files taken before an edit, restorable via /rewind
Checkpoint            The finite token budget holding the conversation, files read, and command output
Context window        A named Copilot persona with defined tools, model, and instructions
Custom agent          A script Claude writes to orchestrate many subagents and cross-check results
Dynamic workflow      A button that transitions a Copilot session to another agent with a pre-filled prompt
Handoff               Running Claude Code non-interactively with claude -p
Headless mode         A script that runs deterministically on a lifecycle event
Hook                  Always-on Markdown context injected into every chat request
Instructions          Model Context Protocol; an open standard connecting agents to external systems
MCP                   An enforced read-only state where the agent plans before it may edit
Plan mode             A distributable bundle of skills, agents, hooks, and metadata
Plugin                OS-level filesystem and network isolation for agent-run commands
Sandbox               A folder with a SKILL.md defining a reusable, auto-discoverable workflow
Skill                 A specialised persona in Claude Code with its own tools and separate context
Subagent              Giving a session its own git checkout so parallel edits don't conflict
Worktree isolation

                                                     The Practical Handbook of Claude Code & GitHub Copilot

Appendix F. Copy-Paste Template Pack

Drop these files into a repository to get most of the value described in this book in a single sitting. Trim
them to fit your stack; they are starting points, not gospel.

F.1 CLAUDE.md (Claude Code project memory)

  # CLAUDE.md

## Project Overview
<one or two lines: what this service is and its tech stack>

## Commands

<build>      # e.g. npm run build

<test>       # e.g. npm run test (must pass before commit)

<lint>       # e.g. npm run lint

## Conventions
- <architectural pattern, e.g. repository pattern for data access>
- Co-locate tests next to source as *.test.*

## Rules
- Do NOT commit until I approve.
- Write or update tests for every behaviour change.
- Ask for a plan before large, multi-file changes.

F.2 .github/copilot-instructions.md (Copilot instructions)

  # Project Guidelines

  ## Architecture
  - <framework + language, e.g. React 18 + TypeScript monorepo>
  - <data-access rule, e.g. all API calls go through /services>

  ## Code Style
  - <component style, e.g. arrow functions, named exports>
  - const over let; never var; always annotate types.

  ## Testing
  - <test framework and command>

  ## References
  - See ../ARCHITECTURE.md and ../CONTRIBUTING.md

F.3 A PostToolUse lint hook (Claude Code)

  // .claude/settings.json
  {

      "hooks": {
          "PostToolUse": [

                                                                                                         The Practical Handbook of Claude Code & GitHub Copilot

          { "matcher": "Edit|Write",
              "hooks": [
                 { "type": "command",
                     "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/lint.sh" }
              ]}

       ]
   }
}

           
...
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 48. Name tests by behaviour, not implementation.

```text
G.4 Planner custom agent (GitHub Copilot)

  # .github/agents/planner.agent.md
  ---
  name: Planner

                                                                                                         The Practical Handbook of Claude Code & GitHub Copilot

description: Produce an implementation plan; never edit code
tools: ['fetch', 'githubRepo', 'search', 'usages']
model: ['Claude Opus 4.5', 'GPT-5.2']
handoffs:

   - label: Implement Plan
       agent: agent
       prompt: Implement the plan outlined above.
       send: false

---
You are in planning mode. Output: overview, step-by-step approach,
files to create/modify, and a testing strategy. Make no code edits.

MAKE IT YOURS Start from these four, keep the ones your team actually uses, and package them into a
plugin (Claude Code) or a committed .github/ folder (Copilot) so the whole team inherits them on clone.

                                                                                                            The Practical Handbook of Claude Code & GitHub Copilot

Appendix H. Further Learning and Official Resources

Both ecosystems move quickly. Treat the official documentation as the source of truth and revisit it
whenever a feature in this book behaves differently than described.
Claude Code

    • Official documentation: quickstart, best practices, plan mode, permission modes, checkpointing,
        sandboxing, hooks, sub-agents, agent teams, workflows, and plugins references at
        code.claude.com/docs.

    • The official Anthropic skills and claude-code repositories for ready-to-use examples and plugin
        marketplaces.

    • Community collections of agents, skills, hooks, and commands — review permissions before
        installing any third-party resource.

GitHub Copilot
    • GitHub Docs: best practices, custom instructions, custom agents configuration, coding agent,
        code review, and the customization library.
    • The GitHub Blog for current guidance on agent mode, the cloud coding agent, code review,
        Copilot Spaces, model selection, and governance.
    • GitHub Skills interactive exercises for hands-on practice with agent mode and customisation.

A final word
The tools will keep changing — new models, new events, new surfaces. What will not change is the shape
of the work: put the right context in front of a capable agent, give it a way to check itself, keep humans in
the loop where judgement matters, and package what works so your team can reuse it. Master that loop
and you will stay productive no matter which assistant, or which version, you are using next quarter.

                                        — End of Handbook —
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 49. Why GIT is considered better than CVS for version control system?

```text
GIT is a distributed system. In GIT, any person can create its own branch and start checking in the code. Once the code is
tested, it is merged into main GIT repo. IN between, Dev, QA and product can validate the implementation of that code.
In CVS, there is a centralized system that maintains all the commits and changes.
GIT is open source software and there are plenty of extensions in GIT for use by our teams.
```

<sub>Source: adavance interview questions; quetions </sub>

## 50. How will you run a script automatically when a developer commits a change into GIT?

```text
GIT provides the feature to execute custom scripts when certain event occurs in GIT. This feature is called hooks.

We can write two types of hooks.
         I. Client-side hooks
        II. Server-side hooks

For this case, we can write a Client-side post-commit hook. This hook will execute a custom script in which we can add the
message and code that we want to run automatically with each commit.
```

<sub>Source: adavance interview questions; quetions </sub>

## 51. How many heads can you create in a GIT repository?

```text
There can be any number of heads in a GIT repository.
By default there is one head known as HEAD in each repository in GIT.
```

<sub>Source: adavance interview questions; quetions </sub>

## 52. What are the benefits of using version control systems like Git?

```text
Collaboration without overwriting each other's work, a full history of every change with who made it and when,
branching and merging so features can be developed independently, a remote backup so local loss isn't
catastrophic, the ability to revert to any previous version, and pull-request-based code review before anything
merges into the main codebase.

          KEY POINTS TO MENTION
          • Collaboration, tracked history, branching/merging, backup, version rollback, PR-based review
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 53. What is a rebase, and when would you use it instead of merging?

```text
Rebase replays your commits on top of another branch's latest commits, producing a clean, linear history instead of
the extra merge commits a regular merge creates. I use it to bring my feature branch up to date with main before
opening a PR, but I avoid rebasing anything that's already been pushed and shared, since rewriting shared history
causes real pain for collaborators.

                 Can you explain Git branching strategies (Git Flow, Trunk-Based
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 54. How do you resolve conflicts in Git?

```text
Git flags the conflicting files, and I open each one to find the <<<<<<<, =======, >>>>>>> markers showing both
versions. I edit the file to choose or combine the correct changes, remove the markers, stage the file with git add to
mark it resolved, then complete the operation with git commit for a merge or git rebase --continue for a rebase, and
finally push the resolved changes.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 55. GitHub Actions?

```text
Developers push code or manifest changes to Git, a GitHub Actions workflow validates those changes and updates
the Kubernetes manifests accordingly, and ArgoCD continuously monitors the repository, automatically syncing the
live cluster to match the desired state declared in Git.

                 How do you manage secrets for Kubernetes deployments in GitOps using
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 56. What is the difference between GitLab and GitHub?

```text
GitLab bundles integrated CI/CD, issue tracking, and project management natively in one platform, making it well
suited for full DevOps workflows, and offers strong self-hosting support. GitHub is more focused on
social/open-source coding, with GitHub Actions adding CI/CD capability more recently, and primarily operates as a
cloud service.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 57. What are runners in GitHub Actions?

```text
Runners are the servers that actually execute a workflow's jobs. GitHub-hosted runners come with common tooling
pre-installed across Linux, macOS, and Windows, and I'd switch to self-hosted runners when a job needs to reach
internal infrastructure or requires a specific environment GitHub-hosted runners don't provide.
```

<sub>Source: all devops interview; devops interview; devops over all/1785088563664; devops over all/Ace Your DevOps Interview</sub>

## 58. Can you explain the GitLab branching strategy?

```text
A common approach is Git Flow -- Master/Main as the stable production version, Develop as the integration branch,
feature branches created from Develop for specific work, release branches for preparing production releases, and
hotfix branches for urgent fixes directly off Master.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 59. GitHub Actions and ArgoCD?

```text
GitHub Actions secrets handle anything the CI workflow itself needs, while in the cluster I use Sealed Secrets or
HashiCorp Vault, or native Kubernetes Secret management, so actual secret values are never committed as
plaintext into the Git repository ArgoCD is watching.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 60. How do you handle merge conflicts in GitLab?

```text
Merge the conflicting branch into the current branch locally, use git merge or git rebase to resolve conflicts in an
editor, commit the resolved changes, and push back to the repository -- or resolve conflicts directly through GitLab's
web interface on the merge request.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 61. Explain the concept of tags in GitLab.

```text
Tags reference specific points in a repository's history, typically marking release versions or milestones. They're
immutable snapshots of a particular commit, either annotated with extra information or lightweight, and are useful for
managing releases and deployments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 62. How do you create a GitHub Actions workflow?

```text
I add a YAML file under .github/workflows/, specifying on for the triggering event, jobs for the units of work, and steps
within each job for individual actions -- checking out the repo, running a script, or invoking a pre-built action from the
marketplace.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 63. What is a GitLab Runner?

```text
A GitLab Runner is the application that processes CI/CD jobs, installable on various platforms and capable of running
jobs in different environments like Docker or shell, either shared across projects or dedicated to a specific one.
```

<sub>Source: all devops interview; devops interview; devops over all/1785088563664</sub>

## 64. What is GitLab?

```text
GitLab is a web-based DevOps lifecycle tool providing Git repository management alongside CI/CD, issue tracking,
and monitoring, integrating multiple stages of the software development lifecycle into a single application.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 65. How do you securely store secrets in GitHub Actions?

```text
GitHub's Secrets feature encrypts values like API keys and credentials, accessible in a workflow via ${{
secrets.MY_SECRET }} with the actual value automatically masked in logs so it never gets echoed out accidentally.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 66. How does SonarQube handle multiple branches in a project?

```text
Branch analysis lets me analyze different branches independently and track code quality evolution per branch,
ensuring new feature branches or hotfixes meet the same standard as the main branch before merging.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 67. What is the purpose of GitLab Issues?

```text
GitLab Issues track tasks, bugs, and feature requests within a project, letting teams create, assign, comment on, and
close them, with labels, milestones, and due dates helping prioritize and organize work.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 68. Install Git

```text
apt-get install git
```

<sub>Source: cloud_computing/comands</sub>

## 69. How do you write a reusable workflow in GitHub Actions?

```text
a

rm Reusable workflows are GitHub Actions' equivalent of shared libraries. Instead of copying the
e same YAML across dozens of repositories, you define the workflow once and call it from other
V workflows.
ind Defining a reusable workflow (in a shared repo):
Arv # .github/workflows/reusable-docker-build.yml
by name: Reusable Docker Build and Push
on:

 ed workflow_call: # This makes it reusable
  ar inputs:
   p ecr-repository:

    re required: true
    P type: string

aws-region:

         required: false

         type: string

         default: 'ap-south-1'

environment:

         required: true

         type: string

secrets:

aws-role-arn:

         required: true

      outputs:
         image-uri:
             description: "The full URI of the pushed Docker image"
             value: ${{ jobs.build.outputs.image-uri }}

jobs:
   build:
      runs-on: ubuntu-latest
      environment: ${{ inputs.environment }}
      outputs:
         image-uri: ${{ steps.build-push.outputs.image-uri }}
      steps:
         - uses: actions/checkout@v4

   a - name: Configure AWS credentials
    m uses: aws-actions/configure-aws-credentials@v4
    er with:
     V role-to-assume: ${{ secrets.aws-role-arn }}
     d aws-region: ${{ inputs.aws-region }}
   in - name: Login to ECR
    v id: login-ecr
    Ar uses: aws-actions/amazon-ecr-login@v2
   y - name: Build and push
    b id: build-push
    d run: |
     re IMAGE_URI="${{ steps.login-ecr.outputs.registry }}/${{ inputs.ecr-
a repository }}:${{ github.sha }}"
     p docker build -t $IMAGE_URI .
     Pre docker push $IMAGE_URI

                echo "image-uri=$IMAGE_URI" >> $GITHUB_OUTPUT

Calling the reusable workflow from another repo:

          # .github/workflows/deploy.yml (in any repo)  Page 16P2aogfe271642 of 274
          name: Deploy My App
          on:

             push:
                branches: [main]

          jobs:

   build:
      uses: myorg/shared-workflows/.github/workflows/reusable-docker-

build.yml@main
      with:
         ecr-repository: my-specific-app
         environment: production
      secrets:
         aws-role-arn: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}

   deploy:
      needs: build
      runs-on: ubuntu-latest
      steps:

   a - name: Deploy with image
    m run: |
     er echo "Deploying image: ${{ needs.build.outputs.image-uri }}"
     V # kubectl set image deployment/app app=${{
d needs.build.outputs.image-uri }}
rvin Pro Tip: Reusable workflows are the key to maintaining consistency at scale. When you have 50
by A microservices, you can update the build process in one place and all services benefit.

        Prepared

           CHAPTER 6: KUBERNETES

Introduction to Kubernetes

Kubernetes (K8s) is the de facto standard for container orchestration in production. It automates
deployment, scaling, and management of containerized applications across clusters of machines.
Docker runs a single container; Kubernetes runs thousands of them, distributed across many
servers, with automatic failover, scaling, and networking.

a Q23. [Beginner] Explain the Kubernetes architecture — what are the main
rm components?
Ve Answer:
ind Kubernetes follows a control plane + worker node architecture. Think of the control plane as
rv the brain (it makes decisions) and worker nodes as the muscles (they run the actual workloads).
by A Control Plane Components:
d ┌─────────────────────────────────────────────────────────────────┐
re │
pa │                      CONTROL PLANE                       │

e │ ┌────────────┐ ┌────────────┐ ┌───────────────────────────┐ ││
Pr │ │ API Server │ │ Scheduler │ │ Controller Manager
                                                        ││

│ │(kube-     │ │(kube-      │ │(ReplicaSet, Deployment, │ │

│ │ apiserver) │ │ scheduler) │ │ Job controllers)      ││

│ └────────────┘ └────────────┘ └───────────────────────────┘ │

│ ┌────────────────────────────────────────────────────────────┐ │

││                        etcd (cluster state)          ││

│ └────────────────────────────────────────────────────────────┘ │

└─────────────────────────────────────────────────────────────────┘

                          │

           ┌────────────────┼────────────────┐

           │              │                     │

┌─────────▼──────┐ ┌───────▼──────┐ ┌──────▼───────┐

│ WORKER NODE 1 │ │ WORKER NODE 2│ │ WORKER NODE 3│

│                         ││       ││    │

│ ┌──────────┐ │ │ ┌──────────┐ │ │ ┌──────────┐ │

│ │ kubelet │ │ │ │ kubelet │ │ │ │ kubelet │ │

│ │ kube- │ │ │ │ kube- │ │ │ │ kube- │ │

│ │ proxy │ │ │ │ proxy │ │ │ │ proxy │ │

││                        │ │││    ││││  ││

│ │ [Pods] │ │ │ │ [Pods] │ │ │ │ [Pods] │ │

│ └──────────┘ │ │ └──────────┘ │ │ └──────────┘ │

└────────────────┘ └──────────────┘ └──────────────┘

                                  a

Control Plane Components explained:

 Verm • kube-apiserver: The front door of Kubernetes. Every command (kubectl apply, kubectl
          get pods) goes through the API server. It validates requests and updates state in etcd

 d • etcd: A distributed key-value store that holds the entire state of the cluster — every
   in resource, configuration, and status. This is the single source of truth

 rv • kube-scheduler: Watches for new Pods that have no Node assigned, and selects the best
   A Node based on resource requirements, affinity rules, and policies

 by • kube-controller-manager: Runs controllers in a loop — ReplicaSet controller ensures
   d the right number of pods, Node controller handles node failures, etc.

are Worker Node Components:
 Prep • kubelet: An agent running on every worker node. It receives Pod specs from the API

          server and ensures containers are running as expected

• kube-proxy: Maintains network rules on each node, enabling Service communication

• Container Runtime: Docker, containerd, or CRI-O — runs the actual containers
```

<sub>Source: devops interview</sub>

## 70. What is Conventional Commits?

```text
A specification for commit message format: type(scope): description.

Types: feat, fix, docs, chore, refactor, test, ci. Enables automatic changelog generation and

semantic versioning.                                                  a

m Q125. What is git clean?
Ver Removes untracked files from the working directory.
ind git clean -fd
rv git clean -n
                      # Remove untracked files and directories
                      # Dry run — show what would be removed
by A Q126. What is a monorepo?
d A single Git repository containing multiple projects/services. Tools like Nx, Turborepo, or Bazel
re help manage build dependencies. Tradeoff: easier code sharing vs. slower CI and larger clone
pa times.
Pre Q127. What is GitHub's Dependabot?

Automated tool that scans dependencies for known vulnerabilities and outdated packages, then
opens PRs to update them. Configurable via .github/dependabot.yml.
```

<sub>Source: devops interview</sub>

## 71. What is git rerere?

```text
"Reuse Recorded Resolution" — records how you resolved a merge conflict and automatically

applies the same resolution when the same conflict occurs again.  a

m Q145. How do you set up branch protection in GitHub?
Ver Settings → Branches → Add rule. Configure: require PR reviews, require status checks, require
d signed commits, restrict pushes, require linear history.
vin Q146. What is GitLab's merge train?
Ar A queue-based merge strategy where each MR is validated in sequence to ensure no merge
by conflicts occur before merging to the main branch. Prevents the "last green wins" race condition.
ed Q147. What is git log -S "search_string"?
par The "pickaxe" flag — searches through Git history for commits where the search string was added
Pre or removed. Used to track when a specific function or variable was introduced.
```

<sub>Source: devops interview</sub>

## 72. What is git blame?

```text
Shows who last modified each line of a file and in which commit. Useful for understanding why
code was written a certain way.

git blame -L 50,60 src/app.py # Lines 50-60 only

a Q112. What is a Git hook?
rm Scripts that run automatically at specific Git events: pre-commit (before committing), pre-
Ve push (before pushing), post-merge (after merging). Used to enforce code standards locally.
ind Q113. How do you undo the last commit without losing changes?
Arv git reset --soft HEAD~1 # Undo commit, keep changes staged
by git reset HEAD~1
# Undo commit, keep changes unstaged

d Q114. What is git worktree?
are Allows multiple working directories to be checked out from the same repository simultaneously.
Prep Useful for working on multiple branches at once without switching.
```

<sub>Source: devops interview</sub>

## 73. What is GitLab's Auto DevOps?

```text
a A set of predefined CI/CD templates that automatically build, test, deploy, and monitor

applications using GitLab best practices — with zero configuration for common frameworks.

Verm Q138. What is a Git mirror?
d An exact copy of a repository including all branches, tags, and refs. Created with git clone --
in mirror. Used for backups and repository migrations.
Arv Q139. What is the CODEOWNERS file?
by A file (.github/CODEOWNERS or .gitlab/CODEOWNERS) that defines who owns specific files.
d Automatically adds those owners as required reviewers when their files are changed in a PR.
are Q140. What is git archive?
Prep Creates a zip or tar archive of a specific tree or commit without the .git directory.

git archive --format=zip HEAD > release.zip
```

<sub>Source: devops interview</sub>

## 74. What is git shortlog?

```text
a Summarizes git log output grouped by author — useful for release notes.
Verm git shortlog -sn HEAD~20..HEAD # Last 20 commits grouped by author
d Q132. What is a GitHub release?
rvin A deployable software iteration built from a tag. Includes release notes, linked issues/PRs, and
A attached binary assets (zip files, executables).
by Q133. What does git log --oneline --graph show?
red A compact, visual branch graph showing commit history. Each commit is one line with its
a abbreviated hash and message.
Prep Q134. What is a .gitattributes file?

Defines attributes for paths in the repository: line ending normalization (text=auto), diff
algorithms for binary files, language statistics for GitHub's language bar.
```

<sub>Source: devops interview</sub>

## 75. What is github.event_name?

```text
a A context variable containing the event that triggered the workflow
m (push, pull_request, schedule, workflow_dispatch). Used in conditional expressions.
Ver Q438. What is env context vs secrets context?
ind env contains environment variables set in the workflow. secrets contains encrypted secrets from
v GitHub Settings. Secrets are masked in logs; env vars are not.
by Ar Q439. What is the permissions key in GitHub Actions?

Controls the permissions granted to GITHUB_TOKEN for a workflow or job.

ared permissions:
 p contents: read
 Pre packages: write

   id-token: write # Required for OIDC
```

<sub>Source: devops interview</sub>

## 76. What is git cherry-pick?

```text
Verm Applies a specific commit from one branch to another without merging the entire branch.
d git cherry-pick abc123f # Apply commit abc123f to current branch
rvin Q103. What is a git stash?
by A Temporarily saves uncommitted changes to a stack, giving you a clean working directory.
ed git stash push -m "work in progress"
ar git stash pop
                          # Restore latest stash
Prep git stash list
                          # View all stashes
```

<sub>Source: 100devopsinterview; devops interview</sub>

## 77. What is a protected branch?

```text
red A branch with rules preventing direct pushes, requiring PR reviews, and mandating passing CI
pa checks before merging. Critical for main and release branches.
Pre Q109. What is git submodule?

Allows embedding one Git repository inside another. Used when you need to include an external
dependency at a specific version.

git submodule add https://github.com/org/lib.git libs/mylib
git submodule update --init --recursive
```

<sub>Source: devops interview</sub>

## 78. What is git sparse-checkout?

```text
Allows checking out only a subset of files from a large repository, reducing disk space and clone

d time. Useful in monorepos.
rvin Q120. What is the include keyword in .gitlab-ci.yml?
by A Includes pipeline configuration from other YAML files — from the same repo, other repos, or
GitLab templates.

ared include:
 p - project: 'company/shared-pipelines'
  re file: '/templates/docker-build.yml'
  P ref: main
```

<sub>Source: devops interview</sub>

## 79. A developer accidentally pushed a secret to GitHub. What do you do?

```text
1. Immediately revoke the secret at the source (rotate the API key, change the password).
     2) Remove from current code via new commit. 3) Purge from Git history (git filter-
     repo or BFG Repo Cleaner). 4) Force-push (only on non-protected branches). 5) Audit
     access logs for unauthorized use during exposure window. 6) Enable secret scanning to
     prevent recurrence.
```

<sub>Source: devops interview</sub>

## 80. What is git bisect?

```text
A binary search tool to find the commit that introduced a bug.

git bisect start

git bisect bad HEAD        # Current commit is broken

git bisect good v1.0       # v1.0 was working

# Git checks out middle commits; you mark each good/bad

git bisect reset           # Exit bisect mode
```

<sub>Source: devops interview</sub>

## 81. What is GitLab's only/rules in CI/CD?

```text
only/except (older): basic branch/tag filtering. rules (newer): more expressive conditions
using if, changes, exists.

rules:
   - if: '$CI_COMMIT_BRANCH == "main"'
   - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      changes: ["src/**/*"]
```

<sub>Source: devops interview</sub>

## 82. What is GitHub's CodeQL?

```text
A semantic code analysis engine that treats code as data. Used for finding security vulnerabilities
by writing queries in QL. Powers GitHub's code scanning feature.

SECTION 16: NETWORKING & CLOUD

       FUNDAMENTALS (20 Questions)
```

<sub>Source: devops interview</sub>

## 83. What is Logstash Grok filter?

```text
A pattern-matching filter that parses unstructured log lines into structured fields using
predefined or custom patterns.

grok {
   match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level}

%{GREEDYDATA:msg}" }
}
```

<sub>Source: devops interview</sub>

## 84. What is GitHub Actions concurrency?

```text
Prevents multiple workflow runs from executing simultaneously for the same trigger.

concurrency:
   group: production-deploy-${{ github.ref }}
   cancel-in-progress: false # Don't cancel in-progress; queue instead
```

<sub>Source: devops interview</sub>

## 85. How do you sign Git commits with GPG?

```text
gpg --gen-key                                                  Page 27Poafg2e7247 of 274
git config --global user.signingkey YOUR_GPG_KEY_ID
git config --global commit.gpgsign true
git commit -S -m "signed commit"
```

<sub>Source: devops interview</sub>

## 86. What is a GitLab environment?

```text
A named deployment target (staging, production) with URL tracking, deployment history, and
                                                          a
optional approval requirements before deployment.     Verm
```

<sub>Source: devops interview</sub>

## 87. What is git reflog?

```text
Shows the history of HEAD movements — every checkout, merge, rebase, and reset. Your last line
of defense for recovering "lost" commits.

git reflog
git checkout HEAD@{3} # Go back to state 3 operations ago
```

<sub>Source: devops interview</sub>

## 88. What is actions/github-script?

```text
Runs JavaScript code with access to the GitHub API and workflow context. Used for commenting

          on PRs, creating issues, and complex conditional logic.         Page 84Poafg2e7844 of 274
```

<sub>Source: devops interview</sub>

## 89. What is a detached HEAD state in Git?

```text
When HEAD points directly to a commit instead of a branch. Changes made in this state won't
belong to any branch and can be "lost" if you switch branches without creating a new branch.
```

<sub>Source: devops interview</sub>

## 90. What is the difference between git reset --soft, --mixed, and --hard?

```text
All move HEAD to a specified commit. --soft keeps changes staged. --mixed (default) keeps

changes unstaged. --hard discards all changes — dangerous, irreversible.         a
```

<sub>Source: devops interview</sub>

## 91. What is GitHub Packages?

```text
A package registry for Docker images, npm, Maven, NuGet, and RubyGems packages integrated
with GitHub. Packages are linked to repositories and use the same authentication.
```

<sub>Source: devops interview</sub>

## 92. What is secret scanning in GitHub/GitLab?

```text
Automatically detects and alerts on accidentally committed secrets (API keys, passwords, tokens)
by scanning commits and repository content against known secret patterns.
```

<sub>Source: devops interview</sub>

## 93. What is the difference between git fetch and git pull?

```text
git fetch downloads changes from remote but doesn't integrate them into your working
branch. git pull = git fetch + git merge. Prefer fetch then inspect before merging.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; devops interview; devops over all/1785088617045; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 94. What is the stash and unstash directive in Jenkins?

```text
stash saves files from one stage; unstash retrieves them in another stage or on another agent.
Used to pass build artifacts between stages running on different agents.
```

<sub>Source: devops interview</sub>

## 95. What is a GitHub Action's GITHUB_TOKEN?

```text
An automatically created token with limited permissions scoped to the repository. Available to
every workflow run as secrets.GITHUB_TOKEN without any configuration.
```

<sub>Source: devops interview</sub>

## 96. What is the difference between checkout scm and git step?

```text
checkout scm uses the SCM configuration from the job settings (automatically available in
multibranch pipelines). git url: '...' explicitly specifies a repository.
```

<sub>Source: devops interview</sub>

## 97. What is GitHub's code scanning?

```text
Automated security analysis using CodeQL or third-party tools. Runs as part of CI and reports
vulnerabilities directly on PRs. Powered by GitHub Advanced Security.
```

<sub>Source: devops interview</sub>

## 98. What is github.sha vs github.ref?

```text
github.sha is the full commit SHA (40 characters) — used for image tagging. github.ref is the
branch/tag reference (refs/heads/main) — used in conditional logic.
```

<sub>Source: devops interview</sub>

## 99. What is pull_request_target event?

```text
Runs in the context of the target branch (base branch), not the PR branch. Has access to secrets
— use carefully to avoid secret exposure from forked PRs.
```

<sub>Source: devops interview</sub>

## 100. What is git notes?

```text
Adds metadata to commits without changing the commit SHA. Useful for adding CI results, code
review comments, or deployment records retroactively.
```

<sub>Source: devops interview</sub>

## 101. How do you squash multiple commits into one?

```text
git rebase -i HEAD~5 # Interactively rebase last 5 commits
# Change 'pick' to 'squash' (s) for commits to squash
# Write combined commit message
```

<sub>Source: devops interview</sub>

## 102. How do you trigger a Jenkins build automatically on a Git push?

```text
Configure a webhook in GitHub/GitLab pointing to http://jenkins/github-webhook/. Jenkins
receives the POST request and triggers the job.
```

<sub>Source: devops interview</sub>

## 103. What is git diff --staged?

```text
Shows the diff between the staging area (index) and the last commit. Same as git diff --
cached. Shows what will be in your next commit.
```

<sub>Source: devops interview</sub>

## 104. What is the difference between origin and upstream in Git?

```text
origin is your fork's remote repository. upstream is the original repository you forked from.
Convention in open-source workflows.
```

<sub>Source: devops interview</sub>

## 105. How do you delete a remote branch?

```text
git push origin --delete feature/my-branch         Page 26Poafg2e7246 of 274
          # Or:

git push origin :feature/my-branch
```

<sub>Source: devops interview</sub>

## 106. What is GitHub Environments protection rule required reviewers?

```text
Named individuals or teams who must approve a deployment before the job runs. The workflow
pauses and sends a review request.
```

<sub>Source: devops interview</sub>

## 107. How do you recover a deleted branch?

```text
git reflog | grep "checkout: moving from deleted-branch"
# Find the commit SHA
git checkout -b recovered-branch abc123f
```

<sub>Source: devops interview</sub>

## 108. How do you resolve merge conflicts in Git?

```text
1) Run 'git pull' or 'git merge' — Git marks conflicting files with '<<<<<<', '=======', '>>>>>>>'
markers. 2) Open each conflicting file and manually choose which changes to keep (or combine both). 3)
Remove the conflict markers. 4) Stage the resolved files: 'git add '. 5) Complete the merge: 'git commit'. Tools
like 'git mergetool' or VS Code's merge editor provide a visual interface.
```

<sub>Source: devops interview1; devops over all/1785088617045</sub>

## 109. What branching strategies have you used in projects?

```text
Common strategies: (1) Git Flow — main, develop, feature, release, hotfix branches; good for
versioned releases. (2) GitHub Flow — main branch always deployable; feature branches merged via PR; ideal
for continuous deployment. (3) Trunk-Based Development — all developers commit to main frequently with
feature flags; best for CI/CD. Choose based on release cadence and team size.
```

<sub>Source: devops interview1</sub>

## 110. What is a Pull Request, and why is it important?

```text
A Pull Request (PR) is a request to merge code from one branch into another (typically feature →
main). It enables code review — team members can comment, suggest changes, and approve before merging.
PRs enforce quality gates (CI checks, test coverage, approval requirements), provide an audit trail of changes,
and encourage knowledge sharing across the team.
```

<sub>Source: devops interview1</sub>

## 111. Difference between Git and GitHub/GitLab?

```text
Git is a VCS, whereas GitHub/GitLab are web-based platforms providing repositories with
collaboration features.
```

<sub>Source: devops over all/1785088617045</sub>

## 112. What is Git?

```text
Git is a distributed version control system for tracking source code changes.
```

<sub>Source: devops over all/1785088617045</sub>

## 113. How do you integrate Jenkins with GitHub?

```text
Install GitHub plugin in Jenkins.
Generate Personal Access Token in GitHub.
Add webhook in GitHub pointing to http://jenkins-server/github-webhook/.
Configure pipeline with SCM as GitHub repo.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 114. who – Show logged-in users

```text
21. adduser username – Create a new user
22. passwd username – Change user password
23. usermod -aG group user – Add user to a group
24. grep "text" file.txt – Search for a string in a

   file
25. find /path -name "*.log" – Find files matching

   pattern

26. chmod 755 file.sh – Change file permissions
27. chown user:group file – Change file owner
28. tar -czf archive.tar.gz directory/ – Compress

   files
29. tar -xzf archive.tar.gz – Extract compressed file
30. cat file.txt – View file contents
31. tail -f /var/log/syslog – View real-time log

   updates
32. echo "text" >> file.txt – Append text to file
33. history – Show command history
34. clear – Clear terminal screen
35. alias ll='ls -lah' – Create an alias
36. df -Th – Show file system disk space
37. wc -l file.txt – Count number of lines in a file
38. cut -d':' -f1 /etc/passwd – Extract first column

   from file
39. awk '{print $1}' file.txt – Print first column of

Text
40. sed -i 's/old/new/g' file.txt – Replace text in a

   file
41. crontab -e – Edit cron jobs
42. cron -l – List scheduled cron jobs
43. rsync -av source/ target/ – Sync files
44. scp user@host:/path/to/file . – Secure copy file
45. ssh user@host – SSH into a server
46. exit – Logout from shell
47. uptime – Show system uptime
48. free -m – Show memory usage
49. top – Show system performance
50. vmstat – Show CPU/memory stats

Git Commands

   51. git init – Initialize a git repository
   52. git clone repo_url – Clone a repository
   53. git status – Show changes
   54. git add . – Stage all changes
   55. git commit -m "msg" – Commit changes
   56. git push origin branch – Push changes
   57. git pull origin branch – Pull latest changes
   58. git checkout branch – Switch branch
   59. git branch -a – List all branches
   60. git merge branch – Merge branch into current

       branch
   61. git log --oneline – Show commit history
   62. git diff – Show changes
   63. git stash – Stash changes
   64. git stash pop – Apply stashed changes

65. git reset --hard HEAD~1 – Reset last commit
66. git revert commit_id – Revert commit
67. git tag -a v1.0 -m "Version 1.0" – Create tag
68. git push --tags – Push tags
69. git rm file – Remove a file from git
70. git clean -fd – Remove untracked files
71. git config --global user.name "Your Name" –

   Set global username

   – Set global email
73. git show commit_id – Show commit details
74. git blame file.txt – Show changes by line
75. git remote -v – Show remote repositories
76. git remote add origin URL – Add remote repo
77. git rebase branch – Rebase branch
78. git cherry-pick commit_id – Pick specific commit

79. git fetch – Fetch remote changes
80. git log --graph – Show graphical commit log
81. git branch -d branch_name – Delete branch
82. git pull --rebase – Rebase while pulling
83. git push --force – Force push changes
84. git reflog – Show reflog
85. git diff HEAD~1 – Show last commit changes
86. git apply patch.diff – Apply patch
87. git reset --soft HEAD~1 – Soft reset
88. git archive --format=tar.gz HEAD > archive.tar.gz

   – Archive repo
89. git grep "search_term" – Search for text
90. git bisect start – Start binary search
91. git ls-files – List tracked files
92. git update-index --assume-unchanged file – Ignore

   file temporarily

   93. git push origin --delete branch_name – Delete
       remote branch

   94. git pull --all – Fetch all branches

   95. git submodule add URL path – Add a submodule

   96. git submodule update --init --recursive – Update
       submodules

   97. git commit --amend -m "Updated commit message" –
       Amend commit

   98. git fetch --prune – Remove deleted
       remote branches

   99. git push --mirror destination_url –
       Mirror repository

   100.git worktree add ../branch_name branch_name –
       Work with multiple branches

Docker Commands

   101.docker --version – Check Docker version

   102.docker ps – List running containers

   103.docker ps -a – List all containers

   104.docker images – List all images

105.docker run -d -p 8080:80 image_name – Run a
   container

106.docker exec -it container_id bash – Access a
   running container

107.    stop container_id – Stop a container
docker  rm container_id – Remove a container

108.
docker

109.docker rmi image_id – Remove an image

110.docker-compose up -d – Start containers using
   Docker Compose

111.docker-compose down – Stop and remove
   all containers

112.docker build -t my_image . – Build an image from
   a Dockerfile

113.docker pull image_name – Download an image
   from Docker Hub

114.docker push myrepo/image_name – Push image to
   registry

115.docker logs container_id – View container logs

116.docker inspect container_id – Get container
   details

117.docker network ls – List Docker networks

118.docker network inspect network_name – Inspect
   network details

119.docker volume ls – List Docker volumes

120.docker volume inspect volume_name – Inspect
   volume details

121.docker system prune -a – Clean up unused
   containers, images, and networks

122.docker login – Authenticate with Docker Hub

123.docker logout – Logout from Docker Hub

124.docker stats – Show live container resource usage

125.docker top container_id – Show running processes
     inside a container

126.docker tag image_id new_repo:new_tag – Tag an
   image

127.docker restart container_id – Restart a container

128.docker update --restart=always container_id – Set
   restart policy

129.docker rename old_name new_name – Rename a
   container

130.docker wait container_id – Wait for a
   container to exit

131.docker events – Show real-time events

132.docker history image_name – Show image history

133.docker cp container_id:/path/to/file . – Copy
   file from container

134.docker diff container_id – Show container file
   changes

135.docker pause container_id – Pause a running
   container

136.docker unpause container_id – Resume a paused
   container

137.docker info – Show Docker system information

138.docker search image_name – Search for an image on
   Docker Hub

139.docker run --rm image_name – Run a container and
   remove after exit

140.docker network create my_network – Create a
   custom Docker network

141.docker network connect my_network container_id –
   Connect container to a network

142.docker network disconnect my_network container_id
   – Disconnect container from a network

143.docker-compose build – Build services defined in
   docker-compose.yml

144.docker-compose ps – List services in a Docker
   Compose setup

145.docker-compose restart – Restart all services in
   Compose

146.docker-compose logs -f – Tail logs for
   all services

147.docker-compose exec service_name bash – Run
   command inside a service container

148.docker-compose scale service=3 – Scale a service
   to 3 instances

   149.docker-compose stop – Stop all services
       without removing containers

   150.docker-compose config – Validate Docker
       Compose config

Kubernetes (kubectl)

   151.kubectl get nodes – List nodes in the cluster

   152.kubectl get pods – List pods

   153.kubectl describe pod pod_name – Show pod details

   154.kubectl logs pod_name – Show pod logs

   155.kubectl exec -it pod_name -- bash – Access a
       running pod

   156.kubectl apply -f file.yaml – Apply a YAML file

   157.kubectl delete pod pod_name – Delete a pod

   158.kubectl get svc – List services

   159.kubectl get deployments – List deployments

   160.kubectl scale deployment my-deploy --replicas=5 –
       Scale deployment

161.kubectl rollout status deployment my-deploy –
   Check rollout status

162.kubectl get configmaps – List ConfigMaps

163.kubectl get secrets – List Secrets

164.kubectl create configmap my-config
--from-file=config.txt – Create ConfigMap

165.kubectl create secret generic my-secret
--from-literal=key=value – Create Secret

166.kubectl port-forward pod/my-pod 8080:80 – Forward
   port

167.kubectl delete svc my-service – Delete a service

168.kubectl expose deployment my-deploy
--type=NodePort --port=80 – Expose deployment

169.kubectl get ingress – List Ingress resources

170.kubectl describe ingress my-ingress –
   Show Ingress details

171.kubectl get namespaces – List namespaces

172.kubectl create namespace my-namespace – Create a
   namespace

173.kubectl delete namespace my-namespace – Delete a
   namespace

174.kubectl config view – View kubeconfig settings

175.kubectl get events – Show cluster events

176.kubectl drain node_name – Drain a node
   for maintenance

177.kubectl uncordon node_name – Mark node
   as schedulable

178.kubectl taint nodes node_name
   key=value:NoSchedule – Taint a node

179.kubectl edit deployment my-deploy – Edit
   deployment config

180.kubectl rollout undo deployment my-deploy –
   Rollback deployment

181.kubectl set image deployment/my-deploy
   container-name=myimage:v2 – Update container
   image

182.kubectl autoscale deployment my-deploy --min=2
--max=5 --cpu-percent=80 – Autoscale deployment

183.kubectl get hpa – Show Horizontal Pod Autoscaler

184.kubectl cordon node_name – Mark node as
   unschedulable

185.kubectl delete -f resource.yaml – Delete a
   resource using YAML

186.     top nodes – Show node resource usage
kubectl  top pods – Show pod resource usage
         get pv – List PersistentVolumes
187.     get pvc – List PersistentVolumeClaims
kubectl

188.
kubectl

189.
kubectl

   190.kubectl logs -f pod_name – Stream logs from a pod
   191.kubectl exec -it pod_name -- sh – Access a pod

       using sh shell
   192.kubectl delete pod --grace-period=0 --force

       pod_name – Force delete pod

193. kubectl getall – List all resources

194. kubectl getroles – List roles

195. kubectl getrolebindings – List role bindings

196. kubectl getclusterroles – List cluster roles

   197.kubectl get clusterrolebindings – List cluster
       role bindings

   198.kubectl get networkpolicy – List network policies

   199.kubectl delete node node_name – Delete a node

   200.kubectl run nginx --image=nginx --restart=Never –
       Run a single pod

Terraform Commands

   201.terraform --version – Check Terraform version

   202.terraform init – Initialize Terraform working
       directory

   203.terraform plan – Show execution plan

   204.terraform apply -auto-approve –
       Apply configuration

   205.terraform destroy -auto-approve –
       Destroy infrastructure

   206.terraform show – Show Terraform state

   207.terraform validate – Validate Terraform
       configuration

208.terraform fmt – Format Terraform code

209.terraform providers – List providers used

210.terraform state list – Show managed resources

211.terraform state show resource_name –
   Show specific resource details

212.terraform state rm resource_name –
   Remove resource from state

213.terraform taint resource_name – Mark resource for
   recreation

214.terraform untaint resource_name – Remove taint
   from resource

215.terraform import resource_type.name id –
   Import existing infrastructure

216.terraform refresh – Refresh state file

217.terraform graph – Generate dependency graph

218.terraform workspace list – List
   available workspaces

219.terraform workspace select workspace_name –

Switch workspace

220.terraform workspace new workspace_name –
   Create new workspace

221.terraform state mv old_resource new_resource –
   Rename resource

222.terraform output – Show Terraform outputs

223.terraform output output_name – Get specific
   output value

224.terraform apply -target=resource_name – Apply
   specific resource

225.terraform console – Open interactive Terraform
   shell

226.terraform debug – Enable debugging logs

227.terraform version – Show installed Terraform
   version

228.terraform plan -var="instance_type=t2.micro" –
   Pass variable via CLI

229.terraform apply -var-file="vars.tfvars" –
   Apply using variable file

230.terraform apply -auto-approve – Skip manual
   approval

231.terraform workspace delete worksp
...
```

<sub>Source: devops over all/DevOps 500+ Commands </sub>

## 115. Compare with Live ○ Compare the live state of an application with the Git repository.

```text
argocd app diff <app-name>
2. Manual Sync ○ Manually sync the application state.
argocd app sync <app-name> --force
Managing Projects Create a Project argocd proj create <project-name> \ --description "<description>" \ --dest-namespace <namespace> \ --dest-server <server-url>
List Projects argocd proj list
Add a Git Repo to a Project argocd proj add-repo <project-name> --repo <git-repository-url>
GitOps and Source Repositories Add a Git Repository argocd repo add <git-repo-url> --username <username> --password <password> --type git

List Repositories argocd repo list Remove a Git Repository argocd repo rm <git-repo-url>
Notifications and Alerts 1. Enable Notifications ○ Install Argo CD Notifications to integrate with Slack, email, etc.
kubectl apply -k github.com/argoproj-labs/argocd-notifications/manifests/install
2. Set Up Notification Settings ○ Configure notification settings in the Argo CD UI.
Application Health and Troubleshooting Check Application Health argocd app health <app-name>
1. Check Logs ○ View logs for troubleshooting.
kubectl logs <pod-name> -n argocd
2. App Rollback ○ Rollback to a previous revision of an application.
argocd app rollback <app-name> <revision>

Argo CD in CI/CD Pipelines ● Integrate with CI/CD ○ Add Argo CD commands in Jenkins, GitLab CI, or GitHub Actions pipelines to automatically deploy updates to Kubernetes based on changes in Git repositories.
Best Practices ● Declarative GitOps: Keep all manifests in Git, and let Argo CD automatically synchronize and deploy them. ● Namespaces and Projects: Use projects to group applications and limit resource access across environments. ● RBAC: Use Role-Based Access Control (RBAC) to secure Argo CD’s access and resource usage.
Flux CD Introduction Flux CD is a GitOps tool for Kubernetes that automates deployment, updates, and rollback of applications using Git as the source of truth. Installation Install Flux CLI curl -s https://fluxcd.io/install.sh | sudo
Verify Installation flux --version

Bootstrap Flux in a Cluster flux bootstrap github \ --owner=<GITHUB_USER_OR_ORG> \ --repository=<REPO_NAME> \ --branch=main \ --path=clusters/my-cluster \ --personal

Key Flux CD Commands General Commands

flux check

# Check Flux installation

flux install

# Install Flux components in a cluster

flux bootstrap github ... # Set up Flux in GitHub repository

flux version

# Show Flux CLI version

Managing Deployments

flux get sources git

# List Git sources

flux get kustomizations

# List kustomizations

flux reconcile kustomization <name> # Force sync a kustomization

flux suspend kustomization <name> # Pause updates for a kustomization

flux resume kustomization <name> # Resume updates for a kustomization

Git Repository Management flux create source git my-app \ --url=https://github.com/my-org/my-app \ --branch=main \ --interval=1m
flux create kustomization my-app \ --source=my-app \ --path="./deploy" \

--prune=true \ --interval=5m

Helm Chart Management flux create source helm my-chart \ --url=https://charts.bitnami.com/bitnami \ --interval=1h
flux create helmrelease my-app \ --source=my-chart \ --chart=nginx \ --values=./values. \ --interval=5m

Monitoring and Debugging

flux logs

# View Flux logs

flux get sources helm

# List Helm sources

flux get helmreleases

# List deployed Helm releases

flux trace kustomization <name> # Trace errors in a kustomization

flux suspend source git <name> # Suspend Git syncing

flux resume source git <name> # Resume Git syncing

Uninstall Flux flux uninstall --silent

3. Infrastructure as Code (IaC)
● Terraform Terraform Installation on Ubuntu/Debian:

1. Terraform Installation: ○ Official Link: Terraform Installation
Commands: wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list sudo apt update && sudo apt install terraform
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 116. Version Control

```text
● Git ● GitHub – Cloud-based Git repository hosting ● GitLab – Git repository with built-in CI/CD pipelines ● Bitbucket – Git repository with Jira integration
2. Continuous Integration (CI) & Continuous Deployment (CD)
● Jenkins (pipelines, declarative scripts) ● GitHub Actions (workflows, syntax) ● GitLab CI/CD (stages, jobs, runners) ● Tekton ● Circle CI ● ArgoCD (GitOps) ● Flux CD
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 117. Using jsonschema for JSON Validation

```text
● Validate JSON against a schema:

       python

       from jsonschema import validate
       from jsonschema.exceptions import ValidationError

       schema = {
          "type": "object",
          "properties": {

              "name": {"type": "string"},
              "age": {"type": "integer", "minimum": 0}
           },
           "required": ["name", "age"]
        }

        data = {"name": "John", "age": 30}

        try:
           validate(instance=data, schema=schema)
           print("Data is valid")

        except ValidationError as e:
           print(f"Data is invalid: {e.message}")

2. Version Control
   ● Git

1. Git Setup and Configuration

git --version         # Check Git version

git config --global user.name "Your Name" # Set global username

git config --global core.editor "vim" # Set default editor

git config --global init.defaultBranch main # Set default branch name

git config --list     # View Git configuration

git help <command>              # Get help for a Git command

2. Creating and Cloning Repositories

git init              # Initialize a new Git repository

git clone <repo_url>  # Clone an existing repository

git remote add origin <repo_url> # Link local repo to a remote repo

git remote -v         # List remote repositories

3. Staging and Committing Changes

git status            # Check the status of changes

git add <file>        # Add a file to the staging area

git add .             # Add all files to the staging area

git commit -m "Commit message" # Commit staged files

git commit -am "Commit message" # Add & commit changes in one step

git commit --amend -m "New message" # Modify the last commit message

4. Viewing History and Logs

git log               # Show commit history

git log --oneline           # Show history in one-line format

git log --graph --decorate --all # Display commit history as a graph

git show <commit_id>         # Show details of a specific commit

git diff              # Show unstaged changes

git diff --staged         # Show staged but uncommitted changes

git blame <file>             # Show who modified each line of a file

5. Branching and Merging

git branch                # List all branches

git branch <branch_name>     # Create a new branch

git checkout <branch_name>   # Switch to another branch

git checkout -b <branch_name> # Create and switch to a new branch

git merge <branch_name>      # Merge a branch into the current branch

git branch -d <branch_name>  # Delete a local branch

git branch -D <branch_name>  # Force delete a branch

6. Working with Remote Repositories

git fetch             # Fetch changes from remote repo

git pull origin <branch_name> # Pull latest changes

git push origin <branch_name> # Push changes to remote repo

git push -u origin <branch_name> # Push and set upstream tracking

git remote show origin        # Show details of the remote repo
git remote rm origin         # Remove the remote repository

7. Undoing Changes

git restore <file>           # Unstage changes

git restore --staged <file>  # Unstage a file from the staging area

git reset HEAD~1             # Undo the last commit but keep changes

git reset --hard HEAD~1      # Undo the last commit and discard changes

git revert <commit_id>       # Create a new commit to undo changes

git stash                    # Save uncommitted changes temporarily

git stash pop                # Apply stashed changes

git stash drop               # Remove stashed changes

8. Tagging and Releases

git tag                      # List all tags

git tag <tag_name>           # Create a tag

git tag -a <tag_name> -m "Tag message" # Create an annotated tag

git push origin <tag_name>   # Push a tag to remote

git tag -d <tag_name>        # Delete a local tag

git push --delete origin <tag_name> # Delete a remote tag

9. Working with Submodules

git submodule add <repo_url> <path> # Add a submodule
git submodule update --init --recursive # Initialize and update submodules
git submodule foreach git pull origin main # Update all submodules

10. Git Aliases (Shortcuts)

git config --global alias.st status # Create alias for status command
git config --global alias.co checkout # Create alias for checkout command
git config --global alias.br branch # Create alias for branch command
git config --global alias.cm commit # Create alias for commit command
git config --list | grep alias # View all configured aliases

11. Deleting Files and Folders

git rm <file>           # Remove a file and stage deletion
git rm -r <folder>        # Remove a directory
git rm --cached <file>       # Remove file from repo but keep locally

12. Force Push and Rollback (Use with Caution)

git push --force        # Force push changes

git reset --hard <commit_id> # Reset repo to a specific commit

git reflog              # Show history of HEAD changes

git reset --hard ORIG_HEAD      # Undo the last reset

1. GitHub

       Authentication & Configuration

gh auth logout – Log out of GitHub CLI
gh auth status – Check authentication status
gh auth refresh – Refresh authentication token
gh config set editor <editor> – Set the default editor (e.g., nano, vim)
gh config get editor – Get the current editor setting

       Repository Management
gh repo list – List repositories for the authenticated user
gh repo delete <name> – Delete a repository
gh repo rename <new-name> – Rename a repository
gh repo fork --clone=false <url> – Fork a repository without cloning

       Branch & Commit Management
gh branch list – List branches in a repository
gh branch delete <branch> – Delete a branch
gh browse – Open the repository in a browser
gh co <branch> – Check out a branch

       Issue & Pull Request Handling
gh issue create – Create a new issue
gh issue close <issue-number> – Close an issue
gh issue reopen <issue-number> – Reopen a closed issue
gh issue comment <issue-number> --body "Comment" – Add a comment to an
issue

gh pr list – List open pull requests
gh pr checkout <pr-number> – Check out a pull request branch
gh pr close <pr-number> – Close a pull request

       Gists & Actions
gh gist create <file> – Create a new gist
gh gist list – List all gists
gh workflow list – List GitHub Actions workflows
gh run list – List workflow runs

       Webhooks:
           ○ Go to Repo → Settings → Webhooks → Add Webhook
           ○ Events: push, pull_request, issues, etc.
           ○ Payload sent in JSON format to the specified URL

3. GitLab
Commands

       Project & Repository Management
gitlab project create <name> – Create a new project
gitlab repo list – List repositories
gitlab project delete <id> – Delete a project
gitlab repo fork <repo> – Fork a repository

gitlab repo clone <url> – Clone a GitLab repository
gitlab repo archive <repo> – Archive a repository

       Issues & Merge Requests

gitlab issue list – List all issues in a project
gitlab issue create --title "<title>" --description "<desc>" – Create an issue
gitlab issue close <issue_id> – Close an issue
gitlab issue reopen <issue_id> – Reopen an issue
gitlab merge_request list – List merge requests
gitlab merge_request create --source-branch <branch> --target-branch <branch>
--title "<title>" – Create a merge request
gitlab merge_request close <mr_id> – Close a merge request

       Pipeline & CI/CD

gitlab pipeline trigger – Trigger a pipeline
gitlab pipeline list – List all pipelines
gitlab pipeline retry <pipeline_id> – Retry a failed pipeline
gitlab pipeline cancel <pipeline_id> – Cancel a running pipeline
gitlab pipeline delete <pipeline_id> – Delete a pipeline
gitlab runner register – Register a CI/CD runner
gitlab runner list – List registered runners
gitlab runner unregister <runner_id> – Unregister a runner

       User & Group Management

gitlab user list – List users in GitLab
gitlab user create --name "<name>" --email "<email>" – Create a new user
gitlab group list – List groups in GitLab
gitlab group create --name "<group_name>" --path "<group_path>" – Create a
group
gitlab group delete <group_id> – Delete a group

       Access & Permissions

gitlab project member list <project_id> – List project members
gitlab project member add <project_id> <user_id> <access_level> – Add a user to
a project
gitlab group member list <group_id> – List group members
gitlab group member add <group_id> <user_id> <access_level> – Add a user to a
group

       Repository Protection & Settings

gitlab branch protect <branch> – Protect a branch
gitlab branch unprotect <branch> – Unprotect a branch
gitlab repository mirror – Set up repository mirroring
gitlab repository settings update – Update repository settings

       Webhooks:

           ○ Go to Settings → Webhooks
           ○ Select triggers: Push events, Tag push, Merge request, etc.
           ○ Use GitLab CI/CD with .gitlab-ci.yml

4. Bitbucket

Commands

Repository Management

   ● bitbucket repo create <name> – Create a repository
   ● bitbucket repo list – List all repositories
   ● bitbucket repo delete <name> – Delete a repository
   ● bitbucket repo clone <repo-url> – Clone a repository
   ● bitbucket repo fork <repo> – Fork a repository
   ● bitbucket repo update <repo> – Update repository settings

Branch Management

   ● bitbucket branch create <branch-name> – Create a new branch

   ● bitbucket branch list – List all branches
   ● bitbucket branch delete <branch-name> – Delete a branch

Pipeline Management

   ● bitbucket pipeline run – Run a pipeline
   ● bitbucket pipeline list – List pipelines
   ● bitbucket pipeline stop <pipeline-id> – Stop a running pipeline
   ● bitbucket pipeline rerun <pipeline-id> – Rerun a pipeline

Issue Tracking

   ● bitbucket issue list – List all issues
   ● bitbucket issue create "<title>" --kind=<bug/task/enhancement> – Create an

       issue
   ● bitbucket issue update <issue-id> --status=<open/closed/resolved> – Update

       issue status
   ● bitbucket issue delete <issue-id> – Delete an issue

Pull Request Management

   ● bitbucket pullrequest create --source <branch> --destination <branch> –
       Create a pull request

   ● bitbucket pullrequest list – List pull requests
   ● bitbucket pullrequest merge <id> – Merge a pull request
   ● bitbucket pullrequest approve <id> – Approve a pull request
   ● bitbucket pullrequest decline <id> – Decline a pull request

Webhooks:

           ○ Go to Repo → Repository Settings → Webhooks
           ○ Choose event types like repo:push, pullrequest:created, etc.

2. Continuous Integration (CI) & Continuous
Deployment (CD)

   ● Jenkins (pipelines, declarative scripts)

Jenkins Installation (Ubuntu)

# Install Java (Jenkins requires Java)
sudo apt update && sudo apt install -y openjdk-17-jdk

# Add Jenkins repository & install Jenkins
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee
/usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]
https://pkg.jenkins.io/debian-stable binary/" | sudo tee
/etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update && sudo apt install -y jenkins

# Start & Enable Jenkins
sudo systemctl enable --now jenkins

# Check Jenkins status
sudo systemctl status jenkins

# Access Jenkins UI at http://your-server-ip:8080
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

1. Basic Jenkins Commands
systemctl start jenkins # Start Jenkins service
systemctl stop jenkins # Stop Jenkins service
systemctl restart jenkins # Restart Jenkins service
systemctl status jenkins # Check Jenkins service status

journalctl -u jenkins -f # View real-time logs

2. Jenkins CLI Commands
java -jar jenkins-cli.jar -s http://localhost:8080 list-jobs # List all jobs
java -jar jenkins-cli.jar -s http://localhost:8080 build <job-name> # Trigger a job
java -jar jenkins-cli.jar -s http://localhost:8080 delete-job <job-name> # Delete a
job
java -jar jenkins-cli.jar -s http://localhost:8080 enable-job <job-name> # Enable a
job
java -jar jenkins-cli.jar -s http://localhost:808
...
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 118. Advanced Git Operations

```text
● git stash: Temporarily save changes.
    git stash # Stash current changes
● git rebase: Reapply commits on top of another base commit.
    git rebase main # Rebase current branch onto main
● git log: View commit history.
    git log --oneline --graph # Compact log with graph view
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 119. Integrating with GitHub API

```text
● Fetching repository details using GitHub API:

    python

    import requests

    url = 'https://api.github.com/repos/user/repo'
    response = requests.get(url, headers={'Authorization': 'token
    YOUR_GITHUB_TOKEN'})
    repo_info = response.json()
    print(repo_info)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 120. Git & Version Control

```text
Because production incidents often start with a bad merge

git status / add / commit / push    BASIC
git log --oneline --graph
git clone <repo>                   Standard local-to-remote workflow
                                   Compact, visual commit history
                                   Get a local copy of a remote repository

git stash / git stash pop          INTERMEDIATE
git rebase -i HEAD~3
git cherry-pick <commit>                Temporarily shelve uncommitted changes
git bisect start                        Squash or reorder recent commits before a merge
                                        Apply one specific commit onto another branch (hotfixes)
                                        Binary-search commit history to find what broke prod

git reflog                         EXPERT
git filter-repo
git worktree add ../hotfix branch  Recover commits that seem 'lost' after a bad reset
git blame -L 10,20 file.py         Purge a leaked secret or file from entire repo history
                                   Check out a second branch in parallel for urgent hotfixes
                                   Pinpoint who and when introduced a specific bug

Muhammad Tayyab · DevOps                                                                          Page 3

REAL-TIME DEVOPS COMMANDS                                      PRODUCTION REFERENCE
```

<sub>Source: devops over all/DevOps Cheat Sheet ; devops over all/DevOps Cheat Sheet-3; real time devops commands</sub>

