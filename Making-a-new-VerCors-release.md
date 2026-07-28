Follow these steps:

1. **Add an auto-generated release to the github repo**

   This is managed by the [`release`](https://github.com/utwente-fmt/vercors/blob/dev/.github/workflows/release.yml) workflow. It is executed for any commit tagged with a version. So pick the commit you want to make a release for, tag it, and let the workflow run.

2. **Add a changelog to the release**

   Open the release, click the "edit" button of the release, and click the "Generate release notes" button at the top. Take case that the proper "Previous tag" is set, to make sure only commits are included in the release notes that are actually in the release. Do a brief readthrough and expand or delete text where necessary.

3. **Upload a docker image (optional)**

   Build a docker image locally of the commit that you just tagged with the new version. This is done using the `docker` target the build system. Push that to one of the following docker registries. Also update the `latest` tag in the respective registry.

   1. The container registry in a VerCors repo located on the University of Twente gitlab. (At the time of writing, this repo does not yet exist. E.g. <https://gitlab.utwente.nl/fmt/vercors/vercors-back-up/container_registry>)
   2. <https://hub.docker.com/r/utwentefmt/vercors/tags>

   We don't have a policy for which registry to use. Historically speaking, we've been using dockerhub because it's standard and there's a utwente-fmt organization. Probably in the long term we should move to the UT gitlab.

   We should also consider using the UT harbor (<http://harbor.utsp.utwente.nl>) for compliance/vulnerability checking.

4. **Add an announcement**

   If it is a major version release or a big point release you can consider adding an announcement on the VerCors website or FMT website.

Done!
