# Management-node scripts

This folder contains scripts that may help configuring or cleaning up the homelab.

Scripts:

 - install_helm_timed.sh
   - Installs some application and outputs the time it took for the installation.
 - check_kub_nodes_periodically.sh
   - Checks the cpu and memory usage of the kubernetes nodes periodically.
 - testing-apps/
   - A subfolder that contains scripts to test the installation of some applications.
   - source-control/
     - Contains a script to test source control application (GitLab or Gitea). Creates ten repos, pulls them and push changes to each repo, including some big files. At the end cleans the repos from git server.
   - registry/
     - Contains a script to test an image registry (Gitea, GitLab or Harbor). `registry-tests-push.sh` pushes and `registry-tests-pull.sh` pulls a small and a big docker image on each registry, and both print the time of each step. They need docker, and a `docker login` on each registry beforehand.
   - ci/
     - `test_repo/` is a small Python web server with the CI pipelines used to compare Jenkins, GitLab CI and Gitea Actions: a simple pipeline and a pipeline that reads credentials from OpenBao, builds the image and pushes it to the git server registry and to Harbor. Copy its contents to a repository on Gitea and on GitLab. Check its README and the article [9 - CI tools: Jenkins vs git runners](../../docs/9-CI_tools_jenkins_vs_git_runners.md).
