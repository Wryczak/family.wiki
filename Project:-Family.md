# git branching model
- [ ] look at gitbranching models: [gitflow](https://nvie.com/posts/a-successful-git-branching-model/) or [mainline development](https://gitversion.net/docs/reference/modes/mainline)
- [ ] organise code into branches (master/develop)
- [ ] use feature branches and pull requests

# application roadmap (business)
- [x] family member registration
- [x] crud family members
- [x] grid of family members with paging and searching 
- [ ] save age as date of birth #8
- [ ] add unlimited tree of relationships (child/father/grandfather/great grandfather + everybody else - wife/sister etc)
- [ ] display family diagram / family tree
- [ ] allow everybody to register to gain control of the account/person subject to approval
- [ ] website should work on a mobile phone
- [ ] upload profile photo from the mobile 
- [ ] comment functionality
- [ ] birthday reminders

# technical aspects (infrastructure)
- [ ] use git branching model
- [ ] add logging infrastructure (jlog)
- [ ] add exception handling (logging + user friendly error page with correlation id of the error)
- [ ] automated build in github actions
- [ ] deployment to azure (hosting for test (git development branch) and production (git master branch) environments)

# collaboration / workflow
- create github project
- define github milestones (releases/deliverables)
- create github issues (define scope of the code change)
- commit coda against github issues 