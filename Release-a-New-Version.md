## Release a New Verion

1. Write release notes
1. Create new release/x.y.z branch from develop
1. Remove `-SNAPSHOT` from version in pom.xml files
1. Change status from `draft` to `active` and update dates, verify versions in FHIR resources
1. Update `version` and `date-released` in CITATION.cff 
1. Push branch release/x.y.z
1. Create pull request (release/x.y.z -> main)
1. Build release/x.y.z
1. Build docker images and run manual tests in 3MeDIC/TTP test setup
1. Execute [trivy](https://aquasecurity.github.io/trivy/) and check CVEs for the docker images.
1. Merge release/x.y.z into main
1. Tag and push main
1. Build main
1. Build docker images
1. Tag and upload docker images
1. Update release notes with docker links, check git tag
1. Publish release notes

1. Merge main back to develop
1. Increase version for next development cycle and merge into develop via PR