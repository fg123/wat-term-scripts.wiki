Formatting guide for `man(ifest)` pages. 

## Location
The `man` JSON file should sit in the root of your extension directory, named `man.json` or `manifest.json`.

## Attributes
Required attributes include: `name`, `description`, `version`, and `usages`. 

* `name`: string
* `description`: string
* `version`: string
* `usages`: array of:
    * `command`: string
    * `description`: string

## Example
`man` page for `env`:
```javascript
{
    name: "env",
    description: "Tool for manipulating environment variables.",
    version: "1.0.0",
    usages: [
        { 
            command: "env",
            description: "Displays the list of environment variables."
        },
        { 
            command: "env [var-name] [value]"
            description: "Sets the given variable to the given value."
        }
    ]
}
```