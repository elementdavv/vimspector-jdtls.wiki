{java project}/vimspector.json
```
{
  "configurations": {
    "Java Launch": {
      "default": true,
      "adapter": "vscode-java",
      "configuration": {
        "request": "launch",
        "mainClass": "Solution",
        "sourcePaths": [ "${workspaceRoot}" ],
        "classPaths": [ "${workspaceRoot}" ],
        "args": "",
        "stopOnEntry": true,
        "console": "integratedTerminal",
        "stepFilters": {
          "skipClasses": [ "$$JDK" ]
        }
      },
      "breakpoints": {
        "exception": {
          "caught": "N",
          "uncaught": "Y"
        }
      }
    }
  }
}
```