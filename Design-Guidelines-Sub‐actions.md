Sub-actions are additional verbs that qualify the primary action. Sub-actions are optional and used only when necessary. For example, in the command `sf project deploy start`, the sub-action `start` qualifies what the command `project deploy` will do.

A sub-action can also be a followup action related to a previous asynchronous action.  For example, `sf data query` with the `--async` flag starts a bulk query.  You can then use `sf data query resume --use-most-recent` to "resume" that query later. 

### Guidelines

* Sub-actions are optional.
* Sub-actions are verbs.

### Good Examples

* <code> sf project deploy <b>start</b></code>
* <code> sf project deploy <b>preview</b></code>
* <code> sf project deploy <b>report</b></code>
* <code> sf data query <b>resume</b></code>