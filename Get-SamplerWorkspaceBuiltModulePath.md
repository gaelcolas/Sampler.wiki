# Get-SamplerWorkspaceBuiltModulePath

## SYNOPSIS
Finds the built module root for a sibling workspace module.

## SYNTAX

```
Get-SamplerWorkspaceBuiltModulePath [-ModuleName] <String> [-WorkspaceRoot] <String>
 [<CommonParameters>]
```

## DESCRIPTION
Searches the sibling repository's output directories for a built module
manifest matching the given module name.
The function checks these glob
patterns in order:

1.
`<repoRoot>\output\module\<ModuleName>\*\<ModuleName>.psd1`
2.
`<repoRoot>\output\<ModuleName>\*\<ModuleName>.psd1`

Returns the parent of the version subfolder
(`$manifestPath.Directory.Parent.FullName`), which is the path suitable
for symlinking into the local module output.

Throws with a helpful message including the sibling build command if no
manifest is found.

## EXAMPLES

### EXAMPLE 1
```
Get-SamplerWorkspaceBuiltModulePath -ModuleName 'MyModule' -WorkspaceRoot 'C:\src'
# C:\src\MyModule\output\module\MyModule
```

## PARAMETERS

### -ModuleName
The name of the sibling module to locate the built output for.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WorkspaceRoot
The root directory of the multi-repo workspace, typically the parent
directory of the current build root.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
## NOTES

## RELATED LINKS



