We use the [_Convential Commits_](https://www.conventionalcommits.org/en/v1.0.0/) convention.  

In short: `<type>(<optional scope>): <description>`  
Breaking changes are marked with an exclamation mark (`!`) after the type/scope and describe the breaking change within the commit message like:

```
feat!: add new model

BREAKING CHANGE:
- add new daily jobs
- add migration
```

These `BREAKING CHANGE` gets automatically added to the message of the merge request which saves time and nerves for you and the reviewer. 

### Types
| Type | Description |
| ------ | ------ |
|`feat`|A new feature|
|`fix`|A bug fix|
|`style`| Changes that do not affect the meaning of the code|
|`typo`| Changes that do not affect the meaning of the code|
|`refactor`|A code change that neither fixes a bug nor adds a feature|
|`perf`|A code change that improves performance|
|`test`|Adding missing tests or correcting existing tests|
|`ci`|Changes to our CI configuration files and scripts|
|`docs`|Documentation only changes|

### Scopes
| Scope | Description |
| ------ | ------ |
|`common`|Everything except things listed below|
|`core`|PHP or Laravel|
|`router`|Laravel route|

### Description
- use the imperative, present tense: "change" not "changed" nor "changes"
- don't capitalize the first letter
- no dot (.) at the end