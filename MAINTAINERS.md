Guide for maintainers
====

This guide is intended for maintainers of this project,
i.e. anybody with direct push access to the git repository.

## Continuous integration

Continuous integration happens on a self-hosted Jenkins instance at https://ci.hibernate.org/job/hibernate-develocity-maven-extension/.

## Release

Open [Publish release or snapshot](https://github.com/hibernate/hibernate-develocity-maven-extension/actions/workflows/publish.yml),
select the branch, choose **Release**, and enter the version. Select **Dry run** to rehearse the release.
Follow the link in the run summary for publishing progress. See the [shared publishing guide](https://github.com/hibernate/.github/blob/main/PUBLISHING.md) for scheduling and recovery.
