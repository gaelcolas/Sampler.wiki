# New-SampleModule

## SYNOPSIS
Create a module scaffolding and add samples & build pipeline.

## SYNTAX

```
New-SampleModule [-DestinationPath] <String> [[-ModuleType] <String>] [[-ModuleAuthor] <String>]
 [-ModuleName] <String> [[-ModuleDescription] <String>] [[-CustomRepo] <String>] [[-ModuleVersion] <String>]
 [[-MainGitBranch] <String>] [[-LicenseType] <String>] [[-SourceDirectory] <String>] [[-GitHubOwner] <String>]
 [[-Features] <String[]>] [<CommonParameters>]
```

## DESCRIPTION
New-SampleModule helps you bootstrap your PowerShell module project by
creating a the folder structure of your module, and optionally add the
pipeline files to help with compiling the module, publishing to PSGallery
and GitHub and testing quality and style such as per the DSC Community
guildelines.

## EXAMPLES

### EXAMPLE 1
```
New-SampleModule -DestinationPath . -ModuleType CompleteSample -ModuleAuthor "Gael Colas" -ModuleName MyModule -ModuleVersion 0.0.1 -ModuleDescription "a sample module" -LicenseType MIT -SourceDirectory Source
```

### EXAMPLE 2
```
# Non-interactive, feature-driven scaffolding for a CustomModule. Because every
# required parameter is supplied, no prompts are shown and only the requested
# features are included (no Azure Pipelines, no GitHub-specific files, etc.).
C:\src> New-SampleModule -DestinationPath .\output\test\ -ModuleName testMod `
            -ModuleDescription 'test module by features' -CustomRepo 'PSGallery' `
            -Features Enum,Classes,git,UnitTests
```

## PARAMETERS

### -CustomRepo
The Custom PS repository if you want to use an internal (private) feed to pull for dependencies.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: PSGallery
Accept pipeline input: False
Accept wildcard characters: False
```

### -DestinationPath
Destination of your module source root folder, defaults to the current directory ".".
We assume that your current location is the module folder, and within this folder we
will find the source folder, the tests folder and other supporting files.

```yaml
Type: String
Parameter Sets: (All)
Aliases: Path

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Features
If you'd rather select specific features from this template to build your module, use this parameter instead.
Valid values mirror the Plaster template feature choices:
    All, Enum, Classes, TypeAccelerators, DSCResources, ClassDSCResource, SampleScripts,
    git, gitversion, github, vscode, codecov, azurepipelines, copilot,
    Gherkin, UnitTests, ModuleQuality, Build, AppVeyor, TestKitchen.
TypeAccelerators requires Classes (and SampleScripts, unless All/CompleteSample is used) to also be selected,
since it scaffolds a suffix.ps1 exporting the sample Classes as type accelerators.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -GitHubOwner
The GitHub owner (personal account or organization) that will host and publish the module.
For non-dsccommunity module types this maps to the `GitHubOwner` Plaster parameter.
For `dsccommunity` module types it maps to the `GitHubOwnerDscCommunity` Plaster parameter.
Supplying this parameter suppresses the interactive GitHub-owner prompt regardless of module type.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LicenseType
Type of license you would like to add to your repository.
We recommend MIT for Open Source projects.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: MIT
Accept pipeline input: False
Accept wildcard characters: False
```

### -MainGitBranch
The name of the default Git branch to configure in templates that use Git (defaults to 'main').

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: Main
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleAuthor
The author of module that will be populated in the Module Manifest and will show in the Gallery.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: $env:USERNAME
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleDescription
The Description of your Module, to be used in your Module manifest.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleName
The Name of your Module.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleType
Specifies the type of module to create.
The default value is 'SimpleModule'.
Preset of module you would like to create:
    - CompleteSample
    - SimpleModule
    - SimpleModule_NoBuild
    - dsccommunity
    - CustomModule

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: SimpleModule
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleVersion
Version you want to set in your Module Manifest.
If you follow our approach, this will be updated during compilation anyway.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0.0.1
Accept pipeline input: False
Accept wildcard characters: False
```

### -SourceDirectory
How you would like to call your Source repository to differentiate from the output and the tests folder.
We recommend to call it 'source',
and the default value is 'source'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: Source
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES
See Add-Sample to add elements such as functions (private or public), tests, DSC Resources to your project.

## RELATED LINKS



