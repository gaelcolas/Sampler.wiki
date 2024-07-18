# Get-SamplerCodeCoverageOutputFileEncoding

## SYNOPSIS
Returns the Configured encoding for Pester code coverage file from BuildInfo.

## SYNTAX

```
Get-SamplerCodeCoverageOutputFileEncoding [-BuildInfo] <PSObject> 
 [<CommonParameters>]
```

## DESCRIPTION
This function returns the CodeCoverageOutputFileEncoding (Pester v5+) as
configured in the BuildInfo (build.yml).

## EXAMPLES

### EXAMPLE 1
```
Get-SamplerCodeCoverageOutputFileEncoding -BuildInfo $buildInfo
```

## PARAMETERS

### -BuildInfo
Build Configuration object as defined in the Build.yml.

```yaml
Type: PSObject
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

## NOTES

## RELATED LINKS



