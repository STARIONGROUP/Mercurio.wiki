We welcome contributions to the Mercurio Codebase, Please read the [Contribution](https://github.com/STARIONGROUP/Mercurio/blob/development/.github/CONTRIBUTING.md) Guidelines. These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used as source repository, for ticketing to report [issues](https://github.com/STARIONGROUP/Mercurio/issues), to plan work in sprints and to perform Code Reviews using GitHub PR's.

## IDE

The core development team of the Mercurio makes use of **Visual Studio 2022**, the community edition can be downloaded [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=17) or Jetbrains Rider. We make use of [Jetbrains Resharper Ultimate](https://www.jetbrains.com/dotnet/) to make our developer lives easier.
The solution contains a .DotSettings file that contains the core developer team's preferred Resharper code styles and formats.

In order to get started with Mercurio development, [download VS2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=17) and open the .sln file to load all the projects.

## Continuous Integration

[GitHub actions](https://github.com/STARIONGROUP/Mercurio/actions) are used to perform Continuous Integration:
  - CodeQL: semantic code analysis to find security vulnerabilities.
  - Build & Test & SonarQube: build, unit test/coverage, [SonarQube Quality analysis](https://sonarcloud.io/project/overview?id=STARIONGROUP_Mercurio)
  - nuget package references check: checks for vulnerabilities in dependencies
  - Nuget Release: automates creation and publication of nuget packages to [nuget.org](https://www.nuget.org/packages/Mercurio) 

## SonarQube Status:

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=coverage)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Mercurio&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Mercurio)