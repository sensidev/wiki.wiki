Writing requirements is a tough job, indeed. Project managers and technical writers are facing some incredible challenges when they are translating the stakeholder's vision into real requirements that are easy to understand by developers, can be estimated, planned and finally implemented.

There are many ways requirements can be written and structured, but this page describes how we prefer them inside our tracking tool i.e. JIRA.

# Components

A component represents the highest level of separation. Generally we define them from the beginning of the project and add new components as needed, on the fly.

E.g. Admin Panel, Web, iOS, Android, Mobile, REST API, Authentication etc.

# Epic

An epic card is responsible with defining the overall workflow of the feature, UI mocks and business value. Its purpose is to describe the big picture only.

Epic cards are structured into *components*. One epic card can be part of one or more components.

An epic card holds the more groomed and grained *user stories*.

![](https://raw.githubusercontent.com/sensidev/wiki/master/images/epics_with_stories.png)

# Story

A user story describes in great detail a scenario that a specific user role will be able to achieve.
Roles are usually defined at the beginning of the project, but can be also added on the fly.

E.g. Visitor, User, Staff User, Content Manager, Campaign Director etc.

Typically a user story is written following this pattern: 

> As a **Role**, I can **do something**, so that **benefit**.

E.g:
> As a Visitor, I can see the landing page of the website, so that I find all the contact info.

> As a User, I can log into the system, so that I can edit my private articles.

> As a Staff User, I can reset any user's password.

> As a Content Manager, I can create a new post.

> As a Content Manager, I can edit an existing post, so that I can correct my typos.

## Acceptance criteria

Basically they represent the definition of done. We are using them to better understand the details of the story, to perform the behavioural tests and to decide if the user story is fully implemented or not.

We appreciate many details here, but not redundant. An acceptance criteria shouldn't state the obvious and only describe in great detail the business logic, letting the UI mocks to describe the layout structure and how elements are styled. 

In general an acceptance criteria pattern looks like this:

> Given **condition** when **event**, then **outcome**.

E.g:

1. Given the post detail page when I click the share button, then I see a context menu with two options: Copy share link and Share via Facebook.
2. Given the copy share link option when I click it, then I have the post's URL available in my clipboard.
3. Given the share via Facebook option when I click it, then I am redirected to Facebook standard sharing page, having the post's URL already filled in the form.

## Notes

* Each User Story is part of one epic card and exactly one.
* User stories should follow the [INVEST](http://en.wikipedia.org/wiki/INVEST_%28mnemonic%29) principle.
* User stories should have a **Background** section, enhancing the overall understanding and coupling.

# Estimating
We roughly estimate user stories using [planing poker](http://en.wikipedia.org/wiki/Planning_poker) sessions, but only after the Epics and their User stories are considered complete and well groomed.

# Other Resources

http://www.romanpichler.com/blog/10-tips-writing-good-user-stories/