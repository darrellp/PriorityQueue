# .NET 10.0 Upgrade Plan

## Execution Steps

Execute steps below sequentially one by one in the order they are listed.

1. Validate that a .NET 10.0 SDK required for this upgrade is installed on the machine and if not, help to get it installed.
2. Ensure that the SDK version specified in global.json files is compatible with the .NET 10.0 upgrade.
3. Upgrade Priority Queue.csproj
4. Upgrade Priority Queue Tests.csproj

## Settings

This section contains settings and data used by execution steps.

### Excluded projects

| Project name                                   | Description                 |
|:-----------------------------------------------|:---------------------------:|
| (none)                                         | No projects excluded        |

### Project upgrade details

This section contains details about each project upgrade and modifications that need to be done in the project.

#### Priority Queue\Priority Queue.csproj modifications

Project properties changes:
  - Project file needs to be converted to SDK-style
  - Target framework should be changed from `net48` to `net10.0`

#### Priority Queue Tests\Priority Queue Tests.csproj modifications

Project properties changes:
  - Project file needs to be converted to SDK-style
  - Target framework should be changed from `net48` to `net10.0`
