To contribute, contact the repository owner or the Web Development Committee Chair.

## Conventions

### Git
* Always create issues for features or anything you are working on.
* Start a given commit message with the issue number `git commit -m "Issue #..."`

Branch Flow: Integration to Preview to Production.

### Automated Testing
Branch Integration will undergo automated testing. Passed builds will be promoted to Branch Preview. Branch Preview will undergo testing in a Tomcat 8 instance. Passing builds will be promoted to Branch Production. 