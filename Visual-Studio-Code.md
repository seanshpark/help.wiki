# User settings

```
// Place your settings in this file to overwrite the default settings
{
    // Controls the font size in pixels.
    "editor.fontSize": 14,
    "editor.tabSize": 2,
    "editor.rulers": [80,100],
    "editor.renderWhitespace": "boundary",
    "editor.wordWrap": "off",
    "editor.fontFamily": "Monaco, Menlo, Monaco, Consolas, 'Courier New', monospace",

    "files.eol": "\n",

    "workbench.fontAliasing": "antialiased",
  
    // parameter hints
    "editor.parameterHints": false,

    // Controls if suggestions should automatically show up when typing trigger characters
    "editor.suggestOnTriggerCharacters": false,

    // Controls if quick suggestions should show up or not while typing
    "editor.quickSuggestions": false,
    
    // Enable word based suggestions.
    "editor.wordBasedSuggestions": false,
    // "workbench.colorTheme": "Visual Studio Dark",

    //
    "extensions.ignoreRecommendations": false,
    // don't show restore C# project noti
    // https://github.com/OmniSharp/omnisharp-vscode/pull/868
    //"csharp.suppressDotnetRestoreNotification": true

    "files.associations": {
        "*.cu": "cpp"
    },

    // Suppress the warning that the .NET CLI is not on the path.
    "csharp.suppressDotnetInstallWarning": true,
    // Suppress the notification window to perform a 'dotnet restore' when dependencies can't be resolved.
    "csharp.suppressDotnetRestoreNotification": true,

    // Controls whether inactive preprocessor blocks are colored differently than active code. This setting is ignored by the Tag Parser engine.
    "C_Cpp.dimInactiveRegions": false

}
```