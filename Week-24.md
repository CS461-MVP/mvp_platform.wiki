[Spring Term](https://github.com/CS461-MVP/mvp_platform/wiki/Spring-Term)

# Steven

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