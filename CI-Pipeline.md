## Jobs
### Build and test
1. Runs for commits on master and PRs
2. Unit tests
3. Maybe integration tests?
### Build AMI
1. Run after build/test for commits on master
2. Packer
### Update CFN stack (prod)
1. Run after AMI build
2. Use ASG policy to roll app server
3. Health check? Verify release somehow
### E2e tests (prod)
1. Run after CFN update
2. API tests
3. Also browser tests?

Should probably do AMI/CFN/e2e steps in the same job to control concurrency.

Failure handling isn't a high priority when you're yolo'ing an untested build into prod and causing an outage every time.