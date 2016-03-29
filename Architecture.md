This page describes the internal package architecture.
* What interfaces require to be implemented
* Execution logic (who calls who)
* When are things executed

To be discussed:
* **When is a variant chosen? Straight after the configuration has been injected or when you ask each individual test its variant?**

I'm more inclined for the former, since:
- One test might be depending on another test's variant
- You might want to be able to execute the storage immediately, since, if it's cookie based, headers might have been sent already, otherwise, and to do that, you need to know all variants.

