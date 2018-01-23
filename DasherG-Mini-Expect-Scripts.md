DasherG supports a limited subset of the [Expect](https://en.wikipedia.org/wiki/Expect) scripting language for automating certain types of task on the system to which the terminal emulator is connected.

Only the following commands are implemented...
 * `#` the line is treated as a comment, must be 1st character on line
 * `expect "literal-string"` swallow all responses from the host until "literal-string" is recieved
 * `send "literal-string"` send the "literal-string" to the host, `\n` is sent as a DG newline
 * `exit` signals the end of the script, interaction is returned to the operator (end of script has the same effect)

N.B. The `spawn` command is not implemented; it is assumed that you are connected to a host before you launch the mini-Expect script.

Literal strings must be enclosed in double-quotes (`"`) which are not sent to or expected from the host.

Variables, timeouts, conditions, escape characters (other than `\n`), and all other Expect features not listed above are not supported.

BEWARE - this version of Expect is infinitely patient; if you make a mistake in your script, or the host does not respond as expected DasherG will hang and need to be terminated.  When writing scripts the `-tracescript` option to DasherG is your best friend!


