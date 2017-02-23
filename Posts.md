#Creating Posts

NOTE: this page represents an uncompleted process, and will be updated as code and function is added.

### Creating Posts:
You can create posts only when logged into a valid user account. once logged in under your User Options menu you will see the option to create a new post.
after clicking on this option the create post form displays on the screen. You will need to fill in all fields and stay with in the constraints of the sizeof the content. for posts they are:
* Title: max is 25 chars
* Slug: max 12 chars, MUST BE UNIQUE
* Body: max 5000 chars
When completed with the entry of the post, click the Create Post button. Depending on how the CMS is set up, your post will either be sent to a post moderation que, or will be posted, and you will be directed back to the user profile dashboard.

Inserting code, quotes or other, use the html tag < pre >< /pre > and you will be able to add < code >< /code > to insert code, < quote >< /quote > or < blockquote >< /blockquote > tags (minus the white space between the tag less-than and greater-than symbols) to format correctly, html code will format and display, but please don't use that as it really looks tacky.

### Viewing Posts:
Simply click on the View Posts button in the User Options menu, and it will display all posts that are available and approved.

##Administration:
###Setting the Que: (not yet fully supported)
Note that this step must be done before you install the project, The default is not to send to the que, and will have to edited directly in the tables.db file. For instructions please review the readme file.