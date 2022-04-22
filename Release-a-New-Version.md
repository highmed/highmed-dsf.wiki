## Release a new final version

1. Write release notes
1. Create new release/x.y.z branch from develop
1. Remove `-SNAPSHOT` from version in pom.xml files
1. Change status from `draft` to `active` and update dates, verify versions in FHIR resources
1. Update `version` and `date-released` in CITATION.cff 
1. Push branch release/x.y.z
1. Create pull request (release/x.y.z -> main)
1. Build maven
1. Build docker images and run manual tests in 3MeDIC/TTP test setup
1. Execute [trivy](https://aquasecurity.github.io/trivy/) and check CVEs for the docker images
1. Merge release/x.y.z into main
1. Git tag main branch
1. Push main branch (including Git tag)
1. Build maven
1. Run multi-arch docker build (including push)
1. Update release notes with docker links, check Git tag
1. Publish release notes
1. Create 'start next development cycle' issue and branch
1. Merge main into issue branch
1. Increase version
1. Merge next development cycle issue branch into develop via PR

## Release a new candidate version

1. Write release notes
1. Create new release/x.y.z-RC# branch from develop
1. Replace `-SNAPSHOT` in versions with `-RC#` in pom.xml files
1. Change status from `draft` to `active` and update dates, verify versions in FHIR resources
1. Update `version` and `date-released` in CITATION.cff 
1. Git tag release/x.y.z-RC# branch
1. Build maven
1. Build docker images and run manual tests in 3MeDIC/TTP test setup
1. Execute [trivy](https://aquasecurity.github.io/trivy/) and check CVEs for the docker images
1. Push release/x.y.z-RC# branch (including Git tag)
1. Run multi-arch docker build (including push)
1. Update release notes with docker links, check Git tag
1. Publish release notes