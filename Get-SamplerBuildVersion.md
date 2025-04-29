# Get-SamplerBuildVersion

## SYNOPSIS
Calculates or retrieves the version of the Repository.

## SYNTAX

```
Get-SamplerBuildVersion [[-ModuleManifestPath] <String>] [[-ModuleVersion] <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Attempts to retrieve the version associated with the repository or the module within
the repository.
If the Version is not provided, the preferred way is to use GitVersion if available,
but alternatively it will locate a module manifest in the source folder and read its version.

## EXAMPLES

### EXAMPLE 1
```
Get-SamplerBuildVersion -ModuleManifestPath source\MyModule.psd1
```

## PARAMETERS

### -ModuleManifestPath
Path to the Module Manifest that should determine the version if GitVersion is not available.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleVersion
Provide the Version to be splitted and do not rely on GitVersion or the Module's manifest.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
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



