### First Steps

1. We will be using Discord to communicate throughout the project, make sure you join the server in [Discord](http://discord.codersforcauses.org/) and give a quick intro so we know who you are and what team you're in. Important information will still be sent to you via email. 
2. In order to keep track of work and assign tasks we will be using Github. We will be creating Github issues which represent pieces of work that need to be done. Ensure you have a Github account. Our committee will add you as contributor to the project repositories that you are working on.
3. Install the relevant software listed below

### Tools Check List

- [Git](https://git-scm.com/) - Version control system.
- [Node](https://nodejs.org/en/) - Used for building web applications
- [VSCode](https://code.visualstudio.com/) - Or any other preferred code editor/IDE.
- [Yarn](https://yarnpkg.com/) - Package manager for Node application.

Check If Tools Are Installed Correctly
From the command line, use these commands to check that the tools installed correctly
`yarn -v`
`node -v`
`git --version`
They should all return something, if not please reach out to our committee member
(Again, we will check everybody got the environment ready for coding on our first project meeting day, so don't worry if you can't get it right for the moment)

### Workflow

1. We will be breaking the project down into small chunks of work and creating a Github issue to keep track of each of them. The first step in the workflow is to choose a suitably difficult issue and assign yourself to it. This may be tough to do if you don't have a clear concept of the project so it's a great idea to ping your project manager or send a message in your teams discord channel if you need a new issue to work on.
2. Develop the feature. First create a new branch and get started. We don't expect everything to work perfectly the first time around. The key to an easy development process is small additions of work and keeping your project manager in the loop. Theres nothing worse than spending weeks struggling through an issue just to learn the implementation isn't quite right.
3. Once your feature is ready to be looked at, submit your branch as a pull request on Github and the project manager or another experienced dev will read through your code. Everyone is welcome to contribute to this process and all comments will be public on Github. During the weekly meetups it may be a good idea to have the reviewer talk to you about the changes they requested as this is a good way to learn and clarify what needs to change.
4. Once the changes and fixes have been made your branch will be merged into the main branch and you'll be good to swap to a new issue.

This process may seem daunting at first but the key is repetition and perseverance.

## Technologies used
### Frontend
- This project uses NextJS, an extensive framework built on top of **React** and provides server-side rendering which is beneficial for faster page renders and better SEO as well as other features such as inbuilt image compression.
- Tailwind CSS has been used to style components in the project, but normal css is used where necessary.
- Headless UI has been used mostly when basic animations (such as pop-up transitions) are required.

### Backend
- This webapp is serverless - We don't have a server for this web app. 
- We used Firebase to facilitate authentication and storing user progress.
- We leveraged Notion API to use a Notion workspace as a CMS for adding, removing and editing recipes or characters in the website.