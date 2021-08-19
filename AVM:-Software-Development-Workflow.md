## Software Development Workflow for Merge Requests

This page details typical Git-based software development workflow for Merge Requests (MRs) related to integration of adopted tools, bug fixes, clean-ups or other software/infrastructure related changes. Please contact software coordinators for any issues or non-typical software integration needs.

Git is a [free and open source](http://book.git-scm.com/about/free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency. There are plenty of free online resources available to get familiar with Git such as

1. [The Git Community Book](http://book.git-scm.com/), [Getting-Started-First-Time-Git-Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
2. [The GitLab help](https://docs.gitlab.com/)
3. [The Github help](https://docs.github.com/en)

Specifically, the project will use the [project forking workflow](https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html).

## 1. One-time Setup

### (a) Gitlab registration and software repository 

A Gitlab account can be registered @ [https://gitlab.com/users/sign_up](https://gitlab.com/users/sign_up). It is recommended to register using your company email address to aid in quick verification. 

The official project repository is located at @[ ](https://gitlab.com/AOMediaCodec/libaom-avnext)[https://gitlab.com/AOMediaCodec/avm](https://gitlab.com/AOMediaCodec/avm).

The repository has open read access for every user and restricted access to make software changes or raise merge requests. For questions related to repository access and/or  permission levels please contact the software coordinators or codec working group chairs.

Setup SSH key(s) if you plan to push / pull via SSH: [https://gitlab.com/-/profile/keys](https://gitlab.com/-/profile/keys) 

### (b) Create your own fork

Follow the Gitlab guide available here: 

[https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html#create-a-fork-with-the-fork-project-form](https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html#create-a-fork-with-the-fork-project-form), reproduced below for convenience:

Fork the repository using the “Fork” option in the top-right button (screenshot below). A “fork” is just an independent copy of a repository that you can develop on without affecting the official repository.

![fork](uploads/7d43d35b0658146c6a6b9d5496d327e9/fork.png)

Enter the necessary information on the project fork page. 

![fork_project](uploads/efba39e47f44550bd848e11de868dd1c/fork_project.png)

* Select your own namespace as target
* Keep the project name and project slug 
* Add a brief and comprehension experiment/project description 
* Set appropriate [visibility level](https://docs.gitlab.com/ee/public_access/public_access.html)