The name should be as concise as possible but still meaningful. Two good recommendations for this are to scope your commit when you can and be action oriented.

## Convention: PR names should follow the format: [TYPE(SCOPE)]: DESCRIPTION

* **TYPE**: Represents the type of the change (e.g., "fix", "feature", "chore")

* **SCOPE _(optional)_**: Specifies the scope or component affected by the change.

* **DESCRIPTION**: Briefly describes the purpose of the change.

## Regular Expression (regex) code: **^[a-zA-Z]+(\([a-zA-Z]+\))?:\s.+**

_Explanation of the regex pattern_:

* **^[a-zA-Z]+:** Matches one or more alphabetical characters at the beginning of the string (TYPE).

* **(\([a-zA-Z]+\))?:** Optionally matches a group enclosed in parentheses (SCOPE).

* **:\s:** Matches a colon followed by a space.

* **.+:** Matches one or more characters representing the DESCRIPTION.

## Examples
* **BAD**: `fix: this change fixes revenue consolidation in the fct_sales model`, This is too long and could be way shorter and just as meaningful!
* **BAD**: `fix: revenue consolidation`, This is too short! What is the change actually doing?
* **GOOD**: `chore: update join indentation style`, This is concise and implies that it’s just a style change but project-wide.
* **GOOD**: `fix(customers): use most recent state, not first `The change is not ambiguous because of the scope in parentheses.
* **GOOD**: `fix(customers): use most recent state, not first `The change is not ambiguous because of the scope in parentheses.

 
## Ref: https://blog.montrealanalytics.com/4-tips-for-effective-pull-request-naming-f60793998f04