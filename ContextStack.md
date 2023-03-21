# Context Stack

A history of where execution has come from.

One can:

* **Suspend**. This pushes the current context, and then resumes what is on top of the DataStack.
* **Replace**. This Resumes the current Continuation with what is on top of the DataStack.
* **Resume**. This replaces the current Continuation with what is on top of the ContextStack.

Note that 'Suspend' is like a normal "subroutine call". The other two operations (Replace and Resume) cannot be performed in modern languages that are all almost entirely based on the Subroutine model.

One example is 'Generators' which can be implemented in some languages.