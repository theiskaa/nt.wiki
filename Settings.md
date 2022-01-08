The settings of notya is a json file, it must to be represented as `<notya-path>/.settings.json`.
For now, it has only one available field: `editor`, which could be: `vi`, `vim`, `nvim`, `gvim`, `mvim`, `code`, `code-insiders` and etc.

You not have to worry about creating that settings configuration file, it will be created automatically.

To edit it, to configure settings. You could run `notya settings` to open the config file.

#### Default settings file: 
```json
{
    "editor": "vi"
}
```