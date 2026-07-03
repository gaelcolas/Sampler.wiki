# Add-Sample

## SYNOPSIS
Adding code elements (function, enum, class, DSC Resource, tests...) to a module's source.

## SYNTAX

```
Add-Sample [[-Sample] <String>] [[-DestinationPath] <String>] 
 [<CommonParameters>]
```

## DESCRIPTION
Add-Sample is an helper function to invoke a plaster template built-in the Sampler module.
With this function you can bootstrap your module project by adding classes, functions and
associated tests, examples and configuration elements.

## EXAMPLES

### EXAMPLE 1
```
Add-Sample -Sample PublicFunction -PublicFunctionName Get-MyStuff
```

## PARAMETERS

### -DestinationPath
Destination of your module source root folder, defaults to the current directory ".".
We assume that your current location is the module folder, and within this folder we
will find the source folder, the tests folder and other supporting files.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: .
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sample
Specifies a sample component based on the Plaster templates embedded with this module.
The available types of module elements are:
    - Classes: A sample of 4 classes with inheritence and how to manage the orders to avoid parsing errors.
    - ClassResource: A Class-Based DSC Resources showing some best practices including tests, Reasons, localized strings.
    - Composite: A DSC Composite Resource (a configuration block) packaged the right way to make sure it's visible by Get-DscResource.
    - Copilot: Scaffolds GitHub Copilot instruction files under .github/ for the current module project.
      When the HasClasses prompt/parameter is enabled, also scaffolds an export-class-type-accelerator skill.
    - Enum: An example of a simple Enum.
    - MofResource: A sample of a MOF-Based DSC Resource following the DSC Community practices.
    - PrivateFunction: A sample of a Private function (not exported from the module) and its test.
    - PublicCallPrivateFunctions: A sample of 2 functions where the exported one (public) calls the private one, with the tests.
    - PublicFunction: A sample public function and its test.
    - TypeAccelerators: A suffix.ps1 exporting classes as (module-qualified) type accelerators.
      See https://synedgy.com/powershell-modules-exporting-classes/ for the background on this technique.
      Requires 'suffix: suffix.ps1' to be uncommented in build.yaml for ModuleBuilder to merge it in.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
This module requires and uses Plaster.
The culture-aware manifest path is
resolved at runtime against either Plaster v2.x (`Get-PlasterManifestPathForCulture`)
or Plaster v1.x (`GetPlasterManifestPathForCulture`), so `Add-Sample` works
with both major Plaster versions.

## RELATED LINKS



