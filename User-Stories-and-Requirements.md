User Stories
============
**Bold implies part one.**

- [x] **As an author I want to make posts.**
- [x] **As an author, posts I create can link to images.**
- [x] **As a server admin, images can be hosted on my server.**
- [x] **As an author, posts I create be private to me**
- [x] **As an author, posts I create be private to another author**
- [x] **As an author, posts I create be private to my friends**
- [x] **As an author, posts I create be private to friends of friends**
- [x] **As an author, posts I create be private to only friends on my host**
- [x] **As an author, posts I create can be public**
- [x] **As an author, posts I make can be in simple plain text**
- [x] **As an author, posts I make can be in markdown (commonMark is good)**
- [x] **As an author, I want a consistent identity per server**
- [x] **As a server admin, I want to host multiple authors on my server**
- [x] As a server admin, I want to share or not share posts with users on other servers.
- [ ] As a server admin, I want to share or not share images with users on other servers.
- [x] **As an author, I want to pull in my github activity to my “stream”**
- [x] **As an author, I want to post posts to my “stream”**
- [x] As an author, I want to delete my own posts.
- [x] **As an author, I want to befriend local authors**
- [x-1 serv] As an author, I want to befriend remote authors
- [x] As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.
- [X] As an author, I want un-befriend local and remote authors
- [x] **As an author, I want to be able to use my web-browser to manage my profile**
- [x] As an author, I want to be able to use my web-browser to manage/author my posts
- [x] **As a server admin, I want to be able add, modify, and remove authors.**
- [x] **As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server**
- [x] As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
- [x] As a server admin, I want a restful interface for most operations
- [x] **As an author, other authors cannot modify my data**
- [x] As an author, I want to comment on posts that I can access
- [x] **As an author, my server will know about my friends**
- [X] As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
- [x] **As an author, I want to know if I have friend requests.**
- [x] As an author I should be able to browse the public posts of everyone
- [ ] As an author I should be able to browse the posts of others depending on my status
- [x] As a server admin, I want to be able to add nodes to share with
- [x] As a server admin, I want to be able to remove nodes and stop sharing with them.
- [x] As a server admin, I can limit nodes connecting to me via authentication.
- [x] As a server admin, node to node connections can be authenticated with HTTP Basic Auth
- [x] As a server admin, I can disable the node to node interfaces for connections that are not authenticated!

Requirements
============

- [x] Implement the webservice as described in the user stories
- [x] Provide a webservice interface that is restful
- [x] Provide a web UI interface that is usable
- [X] Prove your project by connecting with at least 2 other groups.
- [ ] Make a video demo of your blog (desktop-recorder is ok)
- [ ] Make a presentation about your blog
- [x] Follow the guidelines in the example-article.json for the URLs and services
- [ ] friend querying via POSTs to http://service/friends/userid
- [ ] friend2friend querying via GETs to http://service/friends/userid1/userid2
- [x] implement author profiles via http://service/author/userid
- [x] Enforce some authentication
Consider HTTP Basic Auth
- [x] implement a restful API for http://service/post/postid
    - [X] a PUT should insert/update a post
    - [X] a POST should insert the post
    - [x] a GET with a postfixed “postid” should return the post
    - [x] a GET without a postfixed “postid” should return a list of all “PUBLIC” visibility posts on your node
    - [ ] implement an alias http://service/post/postid for Winter 2015 term projects.
- [ ] FOAF verification involves the 3 hosts of the 3 friends A->B->C assuming A B C reside on different hosts.
- [x] Allow users to accept or reject friend requests
- [x-1 serv] friend requests can be made by POSTing a friend request to http://service/friendrequest
- [x] http://service/author/posts (posts that are visible to the currently authenticated user)
- [x] http://service/author/{AUTHOR_ID}/posts (all posts made by {AUTHOR_ID} visible to the currently authenticated user)