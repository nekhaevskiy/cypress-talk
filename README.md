# Yet another way to test frontend in Phoenix?

by Team Tortuga

## Slide 1 - Yet another way to test frontend in Phoenix?

I'd like to show you a tool that can help us increase quality of frontend code.

## Slide 2 - The Problem

Let's open [this page](https://px-st3.telekom.de/kundencenter/vertrags-details-smh?c=VEIwMjcxNjU0MTU4). It's Smarthome Contract Details page and of course it has some frontend functionality inside. For simplicity let's take into account only "Meine Vertragsdaten" section of the accordion. From the first glance it looks pretty simple. But... the devil is in the details as always.

We want to be sure that:

-   When we click at section header - section body opens
-   All data that came from REST response is shown (it's a React view inside section body)
-   We show tooltips when mouse is over some of items

That's a happy case. And what about error cases:

-   We should show a notification if we can't get data (i.e., request failed)
-   We should show another notification if we got data but not all data

What about slow case, when we get the data, but not immediately:

-   We should show spinner instead of empty section body

Of course we have such cases during development. But we'd like to be sure that all that functionality works after the review - in a month, half a year, a year...

How can we achieve that?

## Slide 3 - The Solution

We've found a tool that can help us to solve this problem. Moreover, it can help us not only for testing frontend functionality, but for its development as well. It names like a tree, Cypress.

If you click on the link to the Cypress site, you'll know that..

## Slide 4 - Cypress: Some Notes

According to official documentation Cypress is JavaScript End to End Testing Framework. I think I should add some notes about this definition.

JavaScript means that tests can be written by frontend developers during sprint. To be honest they are pretty simple to write, it's not a rocket science.

End To End Testing is more interesting. There are opportunities to write end to end tests in Cypress. But it is pretty difficult task. So we suggest to test frontend only.

And here you may have a question...

## Slide 5 - Why Only FE?

There are several reasons for that.

We do not need to prepare anything new. We already have separate frontend part - FE sandbox.

We start sandbox locally in 2 minutes, we do not need to build the whole Phoenix. Then we run our tests and get results - feedback is very fast.

In the sandbox we have full control over HTML markup and REST responces. Everything is mocked and, for example, new database dump from prod will not affect us. So we do not expect a lot of maintenance for this tests.

If anyone hasn't seen sandbox yet I will show you briefly. Let's [open it](http://localhost:8090/). As you see we have a lot of pages here, some of them for customer center, some for mobile area. We just need to pick the right one.

In Phoenix to get to the Smarthome Contract Details page I need to open login page, enter login and password, then choose needed contract. And it's not the worst scenario. In sandbox everything is mocked so I can just go to the page directly.

And we have pretty much the same page here as on ST3.

## Slide 6 - Cypress in Action

So we talked a lot about what and why. Let's finaly see how it works. When we open Cypress UI we have a list of written tests. To test everything of course we should run them all. But for presentation purpose I will run only one of them regarding contract data section.

Firstly we check markup that page loads correctly, section is closed. And after that we check all cases I mentioned previously.

As you see

-   accordion works: here it is closed and here it is open
-   all data from response is shown
-   tooltips are shown
-   we have notification if all data is unavailable
-   we have another notifications if part of data is unavailable

Cypress is already in dev and release/20.2.0.0 branches. So now developers can run these tests every time they need. But will they?

## Slide 7 - GitLab Job

Probably not. That's why we added a GitLab job to run Cypress tests for every merge request to dev or release branches.

Moreover, it saves artifacts for failed and successed tests:

-   screenshots for failed tests
-   videos for all tests

I believe that's it. But if you are interested in the subject...

## Slide 8 - Documentation

There are several links.

One is the link to MyWiki page, where we briefly describe our setup of Cypress.

Second one is the link to `README.md` file located in the `cypress` folder. It contains pretty much the same information, but closer to the code.

Last one is the link to official Cypress documentation. And I should say it is very well written.

## Slide 9 - Questions

So I believe thats all from me. Do you have any questions?

## Slide 10 - Thank you for your attention!

Then thank you for your attention!
