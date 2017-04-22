[Spring Term](https://github.com/CS461-MVP/mvp_platform/wiki/Spring-Term)

# Steven

### PROGRESS
This week we made a lot of progress in terms of raw development. Evan was able to put some fresh eyes onto the parameter passing issue, so we were able to get the my books pages into a much better position. Currently I have a semi-working edit chapter page. I also made a lot of progress with the my chapters page, so now you can preview a given chapter from a book. I am working on bringing the same progress to the my scraps page, so we can preview a scrap.

### PROBLEMS
This week our client scheduled over our meeting time so we were unable to meet with him. We planned to show our poster draft and seek changes and / or approval. Editchapter is having some issues at the moment, because of how we are passing around the parameters.

### PLAN
We plan to attempt to meet with our client next week, we are worried about this because there is only a few days before the deadline, as the deadline has been moved forward a few days.

# Evan

### PROGRESS

This week I successfully integrated authentication into the application using a Mongo backend. This required the entire Mongo setup along with it, which was a relatively major undertaking. It is now set up on our staging server, though, which is good news. This will allow me to much more quickly write favoriting and unassociated document tracking, both of which are going to use the Mongo database.

I also have search now working. Every object update sends an updated copy of itself to an instance of Elasticsearch, which then can be queried to find books and chapters based on their names, and scraps based on their text.

### PROBLEMS

Currently, everything seems smooth sailing. The main issue at this point is the amount of time that we have left to complete the project, but so far, if I keep my pace, I know the backend will get done on time and that if Steven and Josh keep their pace, we'll have a frontend that can be shown off with it. 

### PLAN

Currently I have the documents stored in Elasticsearch but need to expose a search API that the frontend can use. That's on the plate for this weekend, along with finishing favoriting and perhaps unassociated objects. 

This will leave me with:

1) version pinning
2) forking

# Josh

### PROGRESS
This past week has had substantial work done for everyone in the group, me and Steven have been working a lot with routes and tabs, as well as the layout of the page more. A major roadblock that we had was not getting one of our sub-routes to work properly with passing an argument to it. Evan was then able to help us with it and managed to fix the problem. Now we're able to finish the rest of the editors and work towards finishing the project.

### PROBLEMS
As mentioned earlier, Steven and I got caught up on managing the sub-routes with a parameter. This took us both a lot of time which meant we couldn't really focus our time on anything else. Another problem that we ran into was our client rescheduling on us and we couldn't get feedback and other things done because of that. 

### PLAN
This next week we all plan to meet A LOT in order to accomplish all our goals. Being as the code freeze is in little over a week, we have a lot to get done first before then. We will finishing all of our editors, integrate a drag and drop feature, and a few other things.