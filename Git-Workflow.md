# Git Workflow

This project follows a forking workflow. This means that batches performing iterations on this project will create their own organizations which will contain forks of the official project's public repositories. For a more detailed explanation of this workflow strategy visit [here](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow). 

Trainers, or their associates, should create an organization for your iteration. Once in created, the official repositories can be forked into the iteration's organization. This will allow individual iterations to leverage their own Git workflow, separate from the official project. When a feature or a fix is complete, the maintainers of the iteration's organization can open a pull request from their fork to the official project.

---

## Configuring `meta`

Executing the command: `npm i -g meta` will globally install the `meta` NPM package and allow you to execute `meta` commands within a properly configured meta-repository directory.

For information on `meta`, visit the [NPM website](https://www.npmjs.com/package/meta)

#### Step by Step

1. Open a terminal of your choice
2. Execute the command: `npm i -g meta`
3. Set up a NEW directory for the `meta-repo`
4. Navigate into the newly created directory 
5. Execute the command: `git clone https://github.com/Revature-RMS/meta-repo`
> This will pull the `meta-repo` which contains a `.meta` file that will allow you to execute `meta` commands.
6. Navigate into the newly cloned `meta-repo` folder
7. Execute the command: `meta git update`
> This will clone all of the repositories specified within the `.meta` file into the current directory.
8. Open the projects in an IDE of your choice