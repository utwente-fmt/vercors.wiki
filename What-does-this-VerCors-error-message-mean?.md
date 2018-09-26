This page is to explain what the different error messages in VerCors mean.
If you have a question about error messages, please add a question to this wiki page.
If you know the answer to a question asked here, please replace the question with the answer.

### No viable alternative at ...
This is a parsing error, you may have made a typo, or inadvertently used a reserved keyword as a variable. Check your code at the position indicated. If this is the start of a line, make sure there is a semicolon ``;`` at the previous line.

### NotWellFormed:InsufficientPermission
This error is shown at a specification. We require rules to be 'self framing', this means that you need read-permission in order to access variables, even inside specifications. Furthermore, checks like array accesses being within bounds need to hold. The order of the specifications makes a difference here: the lines of your specifications are checked from top to bottom, and from left to right. In order to establish permissions and bounds, add a line of specification before the line that gives you trouble, asserting that you have read permission, or that the access is within bounds.

