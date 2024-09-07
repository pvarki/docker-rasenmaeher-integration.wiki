TLDR

0. Make sure you have draft PR open
1. Make sure all submodules have been merged to main and update their pointers
2. Make sure docker-compose -files have same version numbers for submodule components that they have in their own repos
3. Commit changes
4. run `bumpversion minor` (or patch if the change was very small) and commit
5. Push changes
6. wait for CI to build the docker images, verify that "build_and_publish (none) (pull_request)" was succesful
7. Clone https://github.com/pvarki/terraform-miniwerk-deployment and fire up a test instance, make sure to override `DOCKER_REPO_TAG` to be the name of the branch you're releasing and `DOCKER_TAG_EXTRA` to be "-PRNUMBER-merge" (for example "-110-merge"). Or have someone from the devops team do it for you.
8. Do your acceptance testing procedure
9. Merge, wait for CI to build the docker images (If they do not run, trigger manually from https://github.com/pvarki/docker-rasenmaeher-integration/actions/workflows/build.yml )
10. Update `DOCKER_REPO_TAG` in https://github.com/pvarki/terraform-miniwerk-deployment to be the new release tag.