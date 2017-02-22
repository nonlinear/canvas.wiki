Nunjucks automatically merges any `.json` file on `app/data` folder into a generated one.

Page reloads automatically if any `app/data/*.json` file is edited. To create a new `.json` file, turn `gulp` off and on again so new file is recognized recognized.

It fails gracefully: Any file with incorrect syntax is discarded in the generated one, with an error notification.

## Snippets

([check installation rules](snippets))

Use `for` snippet for a basic loop, learn more on [nunjucks documentation](https://mozilla.github.io/nunjucks/templating.html#for)