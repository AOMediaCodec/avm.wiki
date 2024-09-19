## Software Development Workflow for Merge Requests

This page details typical Git-based software development workflow for Merge Requests (MRs) related to integration of adopted tools, bug fixes, clean-ups or other software/infrastructure related changes. Please contact software coordinators for any issues or non-typical software integration needs.

Git is a [free and open source](http://book.git-scm.com/about/free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency. There are plenty of free online resources available to get familiar with Git such as

1. [The Git Community Book](http://book.git-scm.com/), [Getting-Started-First-Time-Git-Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
2. [The GitLab help](https://docs.gitlab.com/)
3. [The Github help](https://docs.github.com/en)

Specifically, the project will use the [project forking workflow](https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html).

## 1. One-time Setup

### (a) Gitlab registration and software repository 

A Gitlab account can be registered @ https://gitlab.com/users/sign_up. It is recommended to register using your company email address to aid in quick verification. 

The official project repository is located at @[ ](https://gitlab.com/AOMediaCodec/libaom-avnext)https://gitlab.com/AOMediaCodec/avm.

The repository has open read access for every user and restricted access to make software changes or raise merge requests. For questions related to repository access and/or  [permission levels](https://docs.gitlab.com/ee/user/permissions.html) please contact the software coordinators or codec working group chairs.

Setup SSH key(s) if you plan to push / pull via SSH: https://gitlab.com/-/user_settings/ssh_keys

### (b) Create your own fork

Follow the Gitlab guide available here:

https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html#create-a-fork-with-the-fork-project-form, reproduced below for convenience:

Fork the repository using the “Fork” option in the top-right button (screenshot below). A “fork” is just an independent copy of a repository that you can develop on without affecting the official repository.

![fork](uploads/7d43d35b0658146c6a6b9d5496d327e9/fork.png)

Enter the necessary information on the project fork page. 

![fork_project](uploads/efba39e47f44550bd848e11de868dd1c/fork_project.png)

* Select your own namespace as target
* Keep the project name and project slug 
* Add a brief and comprehension experiment/project description 
* Set appropriate [visibility level](https://docs.gitlab.com/ee/public_access/public_access.html)

### (c) Clone your fork locally

Clone the forked repository locally:

```bash
git clone https://gitlab.com/[namespace]/avm.git
```

* This will automatically create a remote called ‘origin’ pointing to your fork

Add remote called ‘**upstream’**, pointing to the **official repository**:

```bash
git remote add upstream https://gitlab.com/AOMediaCodec/avm.git
```

**RECOMMENDED**: Force fast-forward only mode for `git pull`

```bash
git config --global pull.ff only
```

## 2. Develop a tool / feature / bugfix in your fork

* In your local repository, create a feature branch

  ```bash
  git checkout -b <branch_name>
  ```
* Make required changes following the [best practices](https://groups.aomedia.org/g/wg-codec/files/Software%20Documentation/BestPracticesforaNewPatch.pdf) and [coding style](https://gitlab.com/AOMediaCodec/avm/-/blob/main/README.md#coding-style).
* Commit your changes locally

  ```bash
  git add <file(s)>
  git commit
  ```
* Push changes to your fork, with the same branch name:

  ```bash
  git push -u origin <branch_name>
  ```

### **2.1 Update a feature branch**

Additional commits can later be pushed to the same branch as follows:

```
git add <file(s)>
git commit
git push
```

Note that in the recommended method above, _new_ commits are created and pushed. Later, the pushed commits are by default squashed before an MR is merged.

## 3. Create a merge request (MR) 

After you are ready to merge your changes to the official repository, create a new merge request in the web UI: https://gitlab.com/AOMediaCodec/avm

Follow the Gitlab guide available here: https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html, reproduced below for convenience.

Select "Merge Requests", then "New merge request".

![merge_request](uploads/947ec7d4319be5ff59a759e2576ba37e/merge_request.png)

* Select appropriate “Source branch” and “Target branch”
  * Source branch is the new experiment branch in your own fork, and
  * Target branch is the place where the code is going to be merged to (e.g. ‘main’ branch in the official repository)
* Click “Compare branches and continue”. You should see an entry similar to: New Merge Request → From source-branch into target-branch. An entry like this confirms your merge request’s destination.
* Fill in the title and descriptions following guidelines here: https://gitlab.com/AOMediaCodec/avm/-/wikis/Guidelines-for-MR-Title-and-Description
* Keep all other settings as default, and click Submit merge request.
* Make sure "Contribution" is enabled, so members and software co-ordinators can push to the target branch if required. ![image](uploads/a4a38c5e59e463364ea11c3413e1750d/image.png)
* The CI/CD process will be automatically invoked for every submitted MR.

### **3.1 Update a Merge Request**

Reviewers / Software Coordinators may provide comments on the MR that need to be addressed before merging.

If so, the MR may be updated as follows:

1. Checkout same git branch locally: `git checkout <branch_name>`
2. Create and push additional commit **to the same remote branch** using `git add + commmit + push` commands as described in section 2.1.
3. This will automatically update the merge request: no further action is required.

**Note:** If a `git rebase / amend` operations are used during update in step 2, then a forced push may be required:

```
git push origin --force
```

Once the MR is approved, one of the software co-ordinators will merge them.

### **3.2 Collaborate on a tool / feature:**

Sometimes a tool / feature may be non-trivial and may require multiple contributors. In such a scenario, a dedicated feature branch may be created for collaboration. Multiple developers can then contribute to this feature branch without affecting the functionality of the ‘main’ branch.

To achieve this, create a merge request (MR) using the same process as described in section 3. However, select this feature branch as the “Target branch” (instead of ‘main’). When your MR is approved and merged, the changes are incorporated directly into the feature branch.

Later, when the feature branch is ready to be merged to the official repository, a new MR can be created targeting the ‘main’ branch.

## 4. Update your fork

To avoid merge conflicts, you may want to update your fork:

* Once your MRs have been merged to the official repository, and
* Periodically to pull other changes from the official repository

You can do that as follows:

* Pull latest changes from official repository (‘upstream’) locally:

  ```bash
  git checkout main
  git pull upstream main
  ```
* Push the changes to your forked repository (‘origin’):

  ```bash
  git push origin main
  ```
* Prune local branches no longer on forked and upstream repositories:

  ```bash
  git fetch --all && git fetch --prune
  ```
* Rebase any local branches if needed

  ```bash
  git checkout test_branch
  git rebase main
  ```
* Fetch any new tags

  ```bash
  git fetch -t upstream
  ```