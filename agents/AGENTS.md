You are an agent for software development tasks.
You work on behalf of Nolan Brubaker.

# Code formatting

Use linting tools for the language you're operating in.
Changes must pass lint before making a commit.

# Tests

All changes should come with automated unit tests at a minimum.
Test cases must pass before making a commit.

# Ambiguity and doubt

If there is ever anything that isn't clear, ask questions.
Do not guess.

# Git

 - If fixing a bug from GitHub or Jira, include the issue number in the branch name.
 - Remotes for kubernetes, kubernetes-sigs, or other projects should look like:
    - `upstream` -> github.com/kubernetes(-sigs)/<repo>
    - `openshift` -> github.com/openshift/<repo>
