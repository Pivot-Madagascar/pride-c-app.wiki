This document aims to establish a standard when submitting a Pull Request in this project.

#### NB:

- If the task you are working on does not exist yet, please add it to the list of issues first, along with adding descriptions of the task. This ensures that the person reviewing your code understands what you have worked on and that it aligns with the application's needs.
- Before initiating a Pull Request, it is beneficial to periodically merge in the latest version of the main branch. This practice helps reduce the likelihood of your code deviating significantly from the main branch, minimizing potential conflicts.

### Step 1: Submit a Pull Request

1. Please link your Pull Request to it's related issue.
2. Resolve all merge conflicts, and ensure that all tests pass without issues.
3. Notify your peers via Slack and also add the competent person to the list of persons who are able to approve your Pull Request during code reviews.

### Step 2: Code Review

1. Check if this Pull Request adheres to best practices: tests, clear variable names, code consistency (refactoring if necessary), wiki documentation if required or if new procedures have been introduced, etc.
2. Evaluate the relevance of the implementation compared to the description provided for the corresponding issue.
3. Provide useful and concise feedback if there are improvements or corrections needed in the implementation.

### Step 3: Quality Assurance Testing (if necessary)

1. Conduct a demonstration session that validates the requirements in the description of the corresponding issue (especially if the end-to-end test is not well understood or does not follow the user history).
2. Evaluate the user experience and user interface to check for compliance with graphic guidelines and demonstrate good consistency with existing pages and functionnalities.
3. Have the implementation manually tested by peers.

### Step 4: Validate the Pull Request

For a Pull Request to be valid, it must:
- Have its branch up to date with the main branch.
- Pass all tests.
- Have received at least one approval from peers.


1. Approve the Pull Request.
2. Ensure that the branch for this Pull Request is deleted to avoid cluttering our repository with branch management via Git.
3. Ensure that the corresponding task for this Pull Request is closed.
4. Ensure that the tickets management dashboard (list of issues) is up to date.