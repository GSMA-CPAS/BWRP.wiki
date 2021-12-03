## License
All submissions must adhere to the repository's license and respective license headers must be applied to committed files. The project should be reuse compliant. We recommend the use of the [reuse CLI](https://reuse.software/tutorial/) to test compliance before pushing changes.

## Branch
To separate different concerns while developing, please create feature branches following the following schema:

`{acronym}-{feature-name}`

For example, John Doe may use:

`jd-extended-authentication`

## Issues
Please create issues for tracking bugs and feature requests in the respective repositories.

Issues are tracked in the projects board of the GSMA-CPAS group: [Projects](https://github.com/orgs/GSMA-CPAS/projects)

* In order to track the status of an issue, they should be assigned to the project board.
* An issue should state tasks that need to be conducted in order to solve the issue.
* To pick up a task, developers should assign the issue to themselves.
* As soon as work on an issue starts, the ticket should be moved to the `in progress` column of the board.
* After finalizing work in a branch, a pull request is to be issued that is connected to the issue.
* After review by the maintainers, the pull request may be merged if no further adjustments are required.
* In case all tasks are finished and the respective branches are merged, the issue is closed.
* Finally, the issue is moved to the `done` column on the projects board.

## Versioning
To indicate compatible components, tags are used.
For reproducability, the same tag is used accross all components, showing that they are interoperable end-to-end.
Any developer can check out the components at a given tag to retrieve a working version.

Package tags are format in the following way: `packaged_YEAR_MONTH_DAY`

For example: `packaged_2021_02_16`

The reasoning is exemplified in the following issue: https://github.com/GSMA-CPAS/BWRP/issues/26


## Linting
### Go
Developers writing Go code should align their code using Golang's default linter [golint](https://github.com/golang/lint).

The chaincode repository contains a script performing formatting and linting: https://github.com/GSMA-CPAS/BWRP-chaincode/blob/master/hybrid/lint.sh

### javascript
Developers writing Javascript for nodeJS server  should align their code using eslint.

The common-adaptor repository contains an eslinrc profile:
https://github.com/GSMA-CPAS/BWRP-common-adapter/blob/ba66fb1102bb6ba7b5308db509f15e700ab46497/server/.eslintrc.json