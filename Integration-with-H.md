All annotations are being handled by [Annotator](http://annotateit.org).  The madison plugin for annotator can be found in /public/js/annotator-madison.js.

Right now annotations work as follows:

* Anonymous users can view but not edit / create annotations
* Logged in users can create / edit / delete their own annotations and view everyone else's 
  * The user information is being set in /app/views/doc/reader/index.blade.php by an embed script that creates a `user` object globally.
    * Annotator checks this `user` object to determine correct permissions
    * The API checks the session to make sure the user is who they say they are
* A logged in user will be able to upvote / downvote / flag any annotation
* A logged in user will be able to comment directly on annotations
  * __Thought needs to be given as to what happens if a user edits / deletes an annotation that has likes / dislikes / flags / comments.__  A case here would be if a user posts something generally acceptable, it gets a bunch of likes, and the user changes what they wrote.  __Should we disallow editing / deleting?__  
