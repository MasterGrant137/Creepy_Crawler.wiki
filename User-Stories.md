As a logged out user, I want to be able to access the search bar so I can make search queries.

History CRUD (sort by time stamp)
+ Create —> When query is submitted or link is hit
+ Read —> Displayed for user for infinite scroll along with timestamp 
+ Update —> when you press that entry, it places that particular entry at the top of the history stack by editing that entry’s timestamp, queries re-search based on value of query and the site links take you to the site, both go to the top of the stack when pressed
+ Delete —> One or all entries

Theme CRUD (implement color wheel)
+ Create —> set a dynamic theme, inline styling for React—the entry is manufactured on the frontend and the entry values are stored for each element in the backend which is sent back to the frontend
+ Read —> the persists for user 
+ Update —> change theme
+ Delete —> set back one theme or all themes to default, class null, allow null in db

Make a component that is the README, the About page renders the README component

Core Style
———
—> circular profile pic default if not set
—> drop down for user menu
—> if not signed in then the drop down just says sign in
—> Spider favicon

Auth
—————
+ Search bar can be accessed but history is not recorded when you’re not signed in
+ Validations on the search like no empty searches
+ If the user doesn't change any theme, assure that the form is not able to be submitted just so PATCH requests aren't spammed
+ Protect the user from themselves by assuring the pathway to changing the theme is always visible, regardless of what theme they pick.

Search Functionality
———————————
Traversal —> crawl seed urls
Display —> links have relevant data
Display —> pagination for search results

Bonus 
———
—> option to auto purge history from after a specified time (perhaps a couple clicked auto parameters: 30 secs, a week, a month), perhaps there’s a hard minimum like a month or so
—> Search your search history, specify video and such
Style/Functionality —> profile pic CRUD, can be any file type AWS but cap on videos, the text for the change media button changes dependent on what media is there, change photo, change gif, change video, etc., this will have to be added to the settings route, default is change photo, implement local to do this when settings rose is reached and proper is hit 
Display —> individual web pages (when link is clicked, as opposed to redirecting through Google)
Display —> Set default themes, perhaps one of them could be a Halloween theme with an image of some kind
Style —> implement modal when hovering loaded pages
Style —> organize history by days and individual entries by hours
Bookmarks —> links can be added to default folder, bookmarks need to be in the drop down menu, under history and above theme
Folder —> bookmarks can be placed in folders
Style—> incognito mode, triggers theme change;
Style —> pressing logo triggers animation, perhaps a spin
Style/Functionality —> “I’m feeling lucky” spin animation/random link in genre functionality Display —> fetch from an API to display the holiday it is today, no matter how minuscule => these could be linked 
—> scrape sites you want at the click of a button and be able to specify what type of data you want back