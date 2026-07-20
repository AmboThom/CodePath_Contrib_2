# Contribution [1483]: [[Maintenance] TypeScript migration]

**Contribution Number:** [2]  
**Student:** [Ambonique Thomas]  
**Issue:** [https://github.com/actualbudget/actual/issues/1483]  
**Status:** [Phase II] [In Progress]

---

## Why I Chose This Issue

[1-2 paragraphs explaining why this issue interests you, how it matches your skills/learning goals, what you hope to learn
This issue interests me because I've used this project before. Actual Budget is about helpping others with budgeting their finances. As a user I wanted a local tool that could help me organize my transactions instead of using spreadsheets.In order to host locally there are different ways such as using a local server or a docker image. I've set up this project before but on a windows machine and now that I'm on a Linux machine the setup may be different.

I'm interested in the issue #1483 because:
1. I've worked with both Javascript and TypeScript but I haven't converted a Javascript to a TypeScript in a large working project.
2. Some of the files seem to be a great start because they're not too complex.
3. I've read through the comments of the issue and someone left a command that will let developers know which files will be most important to convert.

After reading the issue and some of the files, I feel confident that I can convert a file from Javascript to TypeScript and I would need to test the file before contibuting.]

---

## Understanding the Issue

### Problem Description

[There are some Javascript files that need converting to Typescript. The functionality of the converted Typescript file should not change and more than 1 Javascriptr file should int be converted in 1 pull request. The Typescript file should follow the Code Style in the Contribution page.]

### Expected Behavior

[The Typescript files should have the same output as the Javascript files.]

### Current Behavior

[The file that I picked queries the data for the project. The queries should work the same after the conversion.]

### Affected Components

[packages/api/app/query.js, will be converted to packages/api/app/query.ts]

---

## Reproduction Process

### Environment Setup

[On a linux machine I couldn't get the appimage to work. I thought I had to learn how to use Docker based on the installation guide. I was able to follow the steps on the Contribution Page where I could use the web application.]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]

1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**

- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
