# Get-SamplerProjectName

## SYNOPSIS
Gets the Project Name based on the ModuleManifest if Available.

## SYNTAX

```
Get-SamplerProjectName [-BuildRoot] <String> [<CommonParameters>]
```

## DESCRIPTION
Finds the Module Manifest through `Get-SamplerProjectModuleManifest`
and deduce ProjectName based on the BaseName of that manifest.

## EXAMPLES

### EXAMPLE 1
```
Get-SamplerProjectName -BuildRoot 'C:\src\MyModule'
```

## PARAMETERS

### -BuildRoot
BuildRoot of the Sampler project to search the Module manifest from.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
## NOTES

## RELATED LINKS



