I'm interested in following the re-frame pattern, but rather than having app-db be a map within a reactive atom, I want to use Posh and have a reactive datascript db. I've been able to make this work with re-frame so far, but in a very impure way, (basically, ignoring the db that is passed to subscriptions, and just using a global 'conn which is the home of the datascript db).  In dispatch functions I'm

I don't see any issues section on this repo, but wanted to start a discussion here in case others were interested as well.  Cool if I use this wiki? Can post some examples 

darwin: I have just enabled issues. But I think you don't want to comment on it here in my fork. You want to be discussing it in the main repo: https://github.com/Day8/re-frame