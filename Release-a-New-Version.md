## Release a New Verion

1. Write release notes
1. Create new release/x.y.z branch
1. Merge develop into new release/x.y.z branch
1. Remove `-SNAPSHOT` from version in pom.xml files
1. Change status from `draft` to `active` and update dates, verify versions in FHIR resources
1. Create pull request (release/x.y.z -> master)
1. Build release/x.y.z
1. Build docker images and run manual tests in 3MeDIC/TTP test setup
1. Merge release/x.y.z into master
1. Tag and push master
1. Build master
1. Build docker images
1. Tag and upload docker images
1. Update release notes with docker links, check git tag
1. Publish release notes
