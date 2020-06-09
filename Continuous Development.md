## Differences between Continuous Development tools like GitHub actions, CodeShip, Render, etc.

GitHub Actions is integrated with GitHub and as such, can respond to GitHub activity such as issues, new contributors and pull requests. GitHub Actions support any language or platform and can run code in containers or VMs. The deployment process can be defined in YAML and developers can view the status of builds in real-time via live logs.  GitHub actions support parallel test/build processes for faster production. Convenient line linking can be used in issue tracking to direct developers to the lines of code to be changed. 

CodeShip also uses YAML and GitHub but can integrate with BitBucket and GitLab as well. CodeShip supports parallelism and provides the advantage of being able to debug code on the local machine. Code can be run in Docker containers.

Travis CI integrates with GitHub and all open-source projects run on the platform are free. Configuration is done in YAML. 

Jenkins is distributable across multiple machines and is extensible with plugins. Multiple Jenkins servers can be used to achieve parallelism. Jenkins can be run with Docker containers or standalone.

Render is a cloud service which can host websites, services and databases. Render automatically updates hosted applications based on changes to GitHub or GitLab repositories. Render can also be configured in YAML and supports Docker containers.

Sources:

https://www.youtube.com/watch?v=E1OunoCyuhY

https://www.youtube.com/watch?v=RvxRiN5cJc8

https://www.youtube.com/watch?v=LFDrDnKPOTg

https://github.com/features/actions

https://render.com/docs

https://travis-ci.org/

https://www.jenkins.io/


## How CI/CD differs for mobile versus the web

The CI/CD processes for web and mobile differ from the deployment stage. Whereas a web app is made publicly available by deploying to a hosting service, a mobile app has to be deployed to one or more app stores, where it must conform to the store's guidelines and may require a review process. The app may need to be signed before upload. Consideration must also be given to building for multiple devices, platform versions and keeping track of the versions users have installed, since upgrade may not be automatic.

Another difference occurs in beta testing. For the web, code can be deployed to a staging area accessible to beta testers. For mobile apps, the build must be distributed either directly or via a third party. Some app stores support hosting alpha and beta builds.

Sources:

https://stories.nevercode.io/continuous-integration-for-mobile-vs-web-applications-6a4323d6bcfa

https://www.applause.com/blog/continuous-deployment-mobile-app-development

## Test automation with Appium
Appium is an automation tool for Android, iOS and Windows desktop which uses WebDriver. Appium can be used with any test runner or framework such as Jest, and any programming language. This is because Appium works as a server which accepts test requests via a REST API and then issues commands to the application.

Appium installs as a `node` package.

Source:

http://appium.io/docs/en/about-appium/intro/?lang=en
