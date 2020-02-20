# Git Workflow

This project follows a forking workflow. This means that batches that perform iterations on this project will create their own organizations for which to fork this project's public repositories. Features and fixes completed in an iteration can open a pull request to the official repository. For a more detailed explanation of this workflow strategy visit [here](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow). 

Trainers, or their associates, should create an organization for your iteration. Once in created, the official repositories can be forked into the iteration's organization. This will allow individual iterations to leverage their own Git workflow, separate from the official project. When a feature or a fix is complete, the maintainers of the organization can open a pull request from their fork to the official project.

---

## Configuring Git Bash with Git Hooks and Aliases

All Java files in every microservice should comply with [Google's Java Style Guide](https://google.github.io/styleguide/javaguide.html). This ensures that the code remains clean, consistent and documented throughout future iterations. The pre-commit hook is located in the `.env-config` directory. It scans through staged Java files using CheckStyles and flags any styling issues. It is the developer's job to fix them. However, this task is made a little easier if the environment is properly configured. Running `env-config.sh` will handle this configuration. The steps to configure the environment are as follows (instructions are provided as if on Windows, but this script can also be run on OSX, a *nix OS or FreeBSD):

1. Open Git bash
2. Navigate to the cloned meta repo
3. Run `./env-config.sh`
4. Run `source ~/.bash_profile`
5. Test by running `google-style-formatter --help`. An explanation of the different flags (options) provided by the formatter should appear.

**NOTE:** `env-config.sh` targets the expected default shell used by the target OS. For OSX/MacOS users, step four will be the same as above. But for Linux and FreeBSD users, the command will be `source ~/.bashrc` and `source ~/.tcshrc`, respectively.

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