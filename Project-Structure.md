## High-Level overview
VerCors verifies programs by going through three stages:

* **The frontend, or parsing**: in this step a collection of files is read and parsed into COL, the common object  language. This is the internal intermediate representation of programs in VerCors.
* **The rewrite stage**: The COL AST (usually referred to as just the AST) is transformed into a different AST, or it is checked for some property, together called a "pass". Depending on user-supplied options many passes are applied to the AST. They can be divided in several categories:
    * 