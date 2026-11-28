# README
This is a custom spotify wrapped made in python. Below is a complete description of how to use the project.
I've left all the outputs generated using my own data in there. _Be warned, I like deltarune..._

## How to request your data from spotify
1) Go to https://www.spotify.com/uk/account/privacy/ and scroll to the very bottom. 
2) Uncheck "Select Account Data," and check
"Select Extended Streaming History." This will tell spotify to send you all of your listen data without any of the playlists
or search queries. Feel free to edit this code to expand into those domains if you want to, but I don't find that
nearly as interesting as the statistics on the actual songs I've been listening to.
3) Click "Request Data". It says it can take up to thirty days, but in my experience it usually
arrives within a day or two.
4) Download the .zip file from the email they sent you.

## What you need to change to get this code working
Now you should have a .zip file containing all of your listening data. 
5) Unzip it.
6) There should be a folder entitled "Spotify Extended Streaming History." 
Move that folder into the same directory as the .ipynb files.
7) You might need to check the filename in the first cell of whichever notebook you run. Make sure the filename in that
variable is the same as the "Spotify Extended Streaming History," folder you just downloaded.

## Description of project files
### PersonalSpotifyAnalysis.ipynb
This is my working notebook, which contains all the analysis I did for my own spotify data. Most of the stuff in here is broadly applicable
but some of the cells exist entirely because I was trying to solve Toby Fox-specific problems -- ie, he has like a billion different versions of the same 
"Field of Hopes and Dreams" song, so how do you go about combining all the hopes and dreams into a single clear number of hours listened? That kind of thing.