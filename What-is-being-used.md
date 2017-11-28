### Version Control System (VCS)
[Git](https://git-scm.com/) - Why not use the same vcs that GitHub uses which is where the code is being stored (duh)
### Code editor:
[Atom](https://atom.io/) - Atom was made by the makers of GitHub which is where the code is being stored (duh)

_Update_: I switched from Atom to [Spring Tool Suite (STS)](https://spring.io/tools).  It originally seemed like a no brainer to use Atom but then I realized while coding that I missed a lot of what the Eclipse project had to offer from a coding standpoint.  Not to mention that git is incorporated into the IDE, it takes away from the argument that Atom works well with git.  Since STS is built on top of the Eclipse and there are some other Spring advantages to using STS I have decided to go ahead and switch editors
### Build Tool:
[Gradle](https://gradle.org/) - This stock project will hopefully expand onto Android devices and Gradle is the official build tool for Android applications.

_Note_: To use Gradle in STS you have to go to the Eclipse Marketplace and install Buildship.  In short STS built it's own Gradle plugin to integrate using Gradle in the IDE.  Gradle Inc. has since built a plugin called Buildship which comes with the Eclipse IDE and can be installed from the marketplace in STS.  See [this page](https://github.com/eclipse/buildship/wiki/Migration-guide-from-STS-Gradle-to-Buildship) for more details.
### Spring Projects
* [Spring Mobile](http://projects.spring.io/spring-mobile/) - This spring project looks like it is a framework that is meant to aide in building responsive websites.  Something like [Bootstrap](http://getbootstrap.com/) or [Foundation](http://foundation.zurb.com/).  While it would make more sense to use Bootstrap or Foundation, the point of using Spring Mobile is stay within the Spring ecosystem as much as possible and familiarize myself with spring.
* [Spring Social](http://projects.spring.io/spring-social/) - It only makes sense to allow for a user to be able to tell their social media friends of the stock they just found or traded or can't stand so this project looks like it will aide in helping bridge the gap between the program and a Twitter, Facebook, LinkedIn, etc.
* [Spring Android](http://projects.spring.io/spring-android/) - This project will probably not come into play for a while but hopefully there will be an android development of this stock project.
### Unit Test Framework
* [JMockit](http://jmockit.org/index.html) - I was told about this framework by a co-worker of mine and when I went to the homepage one of the first things I saw was "out-of-container integration testing for Java EE and Spring-based apps".  When I saw "Spring-based apps" I said to myself "Yup, I'm using this"