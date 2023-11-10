The name should be as concise as possible but still meaningful. Two good recommendations for this are to scope your commit when you can and be action oriented.

## Convention: PR names should follow the format: [TYPE(SCOPE)]: DESCRIPTION

* **TYPE**: Represents the type of the change (e.g., "fix", "feature", "chore")

* **SCOPE _(optional)_**: Specifies the scope or component affected by the change.

* **DESCRIPTION**: Briefly describes the purpose of the change.


## Examples
* **BAD**: `fix: this change fixes revenue consolidation in the fct_sales model`, This is too long and could be way shorter and just as meaningful!
* **BAD**: `fix: revenue consolidation`, This is too short! What is the change actually doing?
* **GOOD**: `chore: update join indentation style`, This is concise and implies that it’s just a style change but project-wide.
* **GOOD**: `fix(customers): use most recent state, not first `The change is not ambiguous because of the scope in parentheses.
* **GOOD**: `fix(customers): use most recent state, not first `The change is not ambiguous because of the scope in parentheses.

## Choose a PR type
Each type in a Pull Request (PR) name provides context about the purpose or nature of the changes being made. Here's an explanation of some common types and what they are typically used for:

* **Feature (feat):** Use this type when introducing a new feature or functionality. `Example: feat(auth): add user registration`

* **Fix**: Use this type when addressing and fixing a bug or issue. `Example: fix(users): resolve login issue`
* **Chore**: Use this type for tasks related to maintenance, code organization, or other non-feature/non-bug changes. `Example: chore: update documentation`
* **Refactor**: Use this type when making code improvements without adding new features or fixing bugs. `Example: refactor(api): optimize database queries`
* **Docs**: Use this type for changes related to documentation, such as updating README files or inline code comments. `Example: docs(readme): update installation instructions`
* **Test**: Use this type for changes related to testing, such as adding or modifying tests. `Example: test(auth): add unit tests for authentication`
* **Style**: Use this type for code style and formatting changes, like adjusting indentation or whitespace. `Example: style: format code according to style guide`
* **Performance**: Use this type when optimizing code or improving performance. Example: performance(api): enhance response time
* **Security**: Use this type for changes that address security vulnerabilities or concerns. `Example: security(auth): fix authentication vulnerability`
* **Dependency**: Use this type for updates or changes related to dependencies, libraries, or third-party components. `Example: dependency: update to the latest version of lodash`

## Regular Expression (regex) code: **^[a-zA-Z]+(\([a-zA-Z]+\))?:\s.+**
_Explanation of the regex pattern_:

* **^[a-zA-Z]+:** Matches one or more alphabetical characters at the beginning of the string (TYPE).

* **(\([a-zA-Z]+\))?:** Optionally matches a group enclosed in parentheses (SCOPE).

* **:\s:** Matches a colon followed by a space.

* **.+:** Matches one or more characters representing the DESCRIPTION.



 
###  Ref: https://blog.montrealanalytics.com/4-tips-for-effective-pull-request-naming-f60793998f04