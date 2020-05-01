I forked this repository with the intent of using the code within to support a specific use case related to group polls - allowing the user to see a report of poll activity.  Basically, A report that says

1. USER1 voted for X at TIME
1. USER2 voted for X at TIME
1. USER1 changed their vote to Y at TIME

The original project is not currently built (and maybe wasn't designed) to support

* monitoring facebook activity at all.  It runs, grabs content, and exports that to a CSV
* passing post permalinks

The quickest way to implementing the use case is to allow passing a post permalink to a '--watchpoll' argument and having that directly print the information.  That pretty clearly does not fit in with the design of this code well, but it's the fastest way to a working program that does what I want.  A more well-thought out approach would be to

1. Create a library from this code with an API that is similar to the command line options (keep in mind, with the below, I'm coming from Java land)
  * `Iterable<Post> getGroupPosts(String groupId, int numPosts)`
  * `Iterable<Post> getPagePosts(String pageId, int numPosts)`
2. Add the following API calls
  * `Promise<Post> getPost(int postId)`(and maybe overload that with passing in permalink)
  * `void monitorPost(int postId, int checkFrequency, ChangeCallback c)`
Where `ChangeCallback` is a callback function accepting an object describing the change made.  Maybe just 
> {
>   uniquePostId: "somethingsomething",
>   newPostContent: (DOM node or whatever)
> }
3. Write another application that accepts a --watchpoll argument and uses this library, namely the `monitorPost` call, to get updates on a post containing a poll, and parse said poll post to extract the information needed for vote change report
4. Maybe support monitoring groups with a callback function that receives a list of posts, but that sounds potentially problematic given that you have to scroll to get all of the content (I believe)