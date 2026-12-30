# css4j website repository

This is the Git repository for the css4j website.

## Markdown files

If you clone this repository and intend to modify any Markdown file, you may want to execute:

```shell
./gradlew installGitHooks
```
which installs a pre-commit hook that handles the Markdown to HTML conversion via the

```shell
./gradlew mdToHtml
```
Gradle task.

## Maven repository

This website contains a Maven repository. Please remember to regenerate the `prefixes.txt` file
of that repository if you introduce new group IDs. See [maven/README.md](maven/README.md).
