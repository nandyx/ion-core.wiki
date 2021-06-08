# Github action Workflow: Pre Pull Request


1. Create workflow with pipeline necesary to check your code quality. In this case,  `npm run check` was used with the command `ng lint && ng test --watch=false --browsers ChromeHeadless`:

 https://gist.github.com/nandyx/48dbde20487676a29d3a183d51ace553

2. Protect your branch with a status checks to pass before merging rule:

![](https://i.imgur.com/oarJ4E8.png)

3. Now, your workflow runs when create a pull request. The pull request can only be approved if the workflow is successful:

![](https://i.imgur.com/HvYkuYq.png)



