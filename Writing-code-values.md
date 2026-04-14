When it comes to coding and improving existing code, a project adheres to a core set of values. It is crucial that these values are well-known, openly discussed, and embraced by the entire team to maintain consistency.

Here are some of the principles we follow, and if you feel that this list does not fully represent our project's values or if you have suggestions for a philosophical shift, please communicate them to us.

### Code should be self-documenting 
In alignment with the 'Clean Code' principles, we aim to minimize comments within our code. Instead, we prioritize spending time carefully choosing meaningful names for variables and functions, allowing the code to speak for itself. Following the Python mantra 'Explicit is better than Implicit,' we may even introduce seemingly "unnecessary" additional functions to enhance clarity.

### Readability is crucial
Recognizing that each line of code is likely to be revisited multiple times by both the original coder and others in the future, we encourage writing code in a way that facilitates easy comprehension and debugging for subsequent developers.

### Clearly understand issue requirements 
Our coding efforts are directed towards resolving project issues. If the provided specifications are insufficient, we urge team members to seek clarification from the Project lead on Slack before submitting a Merge Request to avoid wasting time on off-topic contributions.

### Leave code cleaner than you found it 
While working on an issue, we encourage developers to refactor legacy code along the way.

### Substantiate code with tests 
When submitting a Pull Request, code reviewers evaluate the soundness and readability of the code. To address the third aspect—meeting the issue's requirements—you must provide tests that demonstrate the existence of new functionalities. Adopting Test Driven Development is encouraged, wherein you start by writing tests, ensuring they fail, and then proceed to write code to make the tests pass. This practice not only validates your code but also serves as a safeguard against unintentional changes by future developers.