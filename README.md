# PipelineTemplates

Shared Azure Pipelines for fenase .NET repositories. Consumer pipelines keep
their triggers and project-specific settings, then extend a versioned template
from this repository.

## Templates

- `pipelines/dotnet-ci.yml` runs SonarCloud analysis, build, tests, NuGet
  packaging, optional NuGet publishing, and optional DocFX publishing.
- `pipelines/sonar-only.yml` runs the shared SonarCloud analysis pipeline.
- `templates/steps/docfx.yml` builds and publishes DocFX documentation.

Pin the repository resource to a release tag so template changes are adopted
deliberately. The NuGet feed service connection and SonarCloud service
connection are supplied by each consumer pipeline. The GitHub service
connection used to fetch this repository must be set as the resource's
`endpoint` in each consumer pipeline. DocFX publishing also
requires a secret pipeline variable named `GITHUB_PAT` with write access to
the target repository's `gh-pages` branch.

## CI consumer example

```yaml
resources:
  repositories:
  - repository: pipelineTemplates
    type: github
    endpoint: fenase
    name: fenase/PipelineTemplates
    ref: refs/tags/latest

extends:
  template: pipelines/dotnet-ci.yml@pipelineTemplates
  parameters:
    solution: 'Example.sln'
    mainProject: 'Example/Example.csproj'
    sdkVersions:
    - '8.x'
    - '10.x'
    sonarCloudConnection: 'SonarCloud'
    sonarOrganization: 'example'
    sonarProjectKey: 'example_project'
    sonarProjectVersion: '1.0'
    sonarExclusions: '**/Examples/**/*.*'
    sonarCoverageExclusions: '**/Examples/**/*.*'
    sonarJdkVersion: 'JAVA_HOME_21_X64'
    githubRepository: 'owner/Example'
    nugetFeedCredentials: 'NuGet'
```

Set `doNugetPush` or `doDocFxPublish` to `true` when queueing a CI run to enable
the corresponding publish stage.
