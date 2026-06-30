# New-SamplerWorkspaceModuleLink

## SYNOPSIS
Creates a filesystem link (symbolic link or junction) at a given path.

## SYNTAX

```
New-SamplerWorkspaceModuleLink [-LinkPath] <String> [-TargetPath] <String> [[-IsWindowsPlatform] <Boolean>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a filesystem link at `LinkPath` pointing to `TargetPath`.
The
algorithm is:

1.
If `LinkPath` already exists, it is removed with `-Recurse -Force`.
2.
A symbolic link creation is attempted via `New-Item -ItemType SymbolicLink`.
   On success, `'SymbolicLink'` is returned.
3.
On failure: if the platform is not Windows, the error is re-thrown.
   On Windows, execution falls through to the junction fallback.
4.
A junction creation is attempted via `New-Item -ItemType Junction`.
   On success, `'Junction'` is returned.
5.
If junction creation also fails, a combined error message is thrown.

## EXAMPLES

### EXAMPLE 1
```
New-SamplerWorkspaceModuleLink -LinkPath 'C:\src\MyRepo\output\module\OtherModule' -TargetPath 'C:\src\OtherModule\output\module\OtherModule'
# SymbolicLink
```

## PARAMETERS

### -IsWindowsPlatform
Whether the current platform is Windows.
Defaults to
`($env:OS -eq 'Windows_NT')`.
Override for testing purposes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: ($env:OS -eq 'Windows_NT')
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkPath
The filesystem path where the link should be created.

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

### -TargetPath
The target path the link should point to.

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

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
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



