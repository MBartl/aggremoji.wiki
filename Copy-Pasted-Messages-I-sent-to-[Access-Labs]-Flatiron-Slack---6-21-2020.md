
Hey all! I’m a grad from about a year ago.
I got a job in MPLS and during the lockdown I decided to make an emoji scraper tool for fun. I’ve worked on it last weekend and today a bit - so far it’s about MVP ready. It’s a CLI tool that just scrapes one URL right now.

I intend to take the scrape list and put it into a .csv, implement a bash script to download all emojis to your local machine and otherwise create methods to export content.

I also intend to add modular support for different URL’s - options, true randomness, set numbers of new emoji, keyword search, etc.

Check it out here:
https://github.com/MBartl/aggremoji

I made sure to make all the licensing and property stuff so you can all pull it down and do whatever you want! It’s got the basic Rails setup with most unneeded stuff removed.

There is a basic RSpec testing framework set up (although I have not written any app specific tests so far).

Anybody should be able to run it by cloning, using
1) `bundle install` 
2) `rails db:migrate`
3) `ruby bin/run.rb`

—————

So far it’ll just put you in a binding.pry with various lists (name, file name, a partial url and an aggregate list w/ all of them) scraped from slackmojis.com

More to come! I would have waited longer to post this all to you, but they’re removing alumni tomorrow (possibly within 20 minutes) 
￼
 {<--edit: just realized ya’ll are an hour ahead of me and I’m spared, possibly ’til the morning.}

Ask Sylwia V. if you know her and want more info
Or, comment, create a PR, or otherwise interact with my Github repo!

Feel free to drop me a line at mattbartl@gmail.com or look me up on LinkedIn as well.

If you would like to work on this thing at all, get ahold of me! I have a fairly flexible schedule w/ working home during quarantine and would love to pair up and talk code!

Happy coding ya’ll 
￼

—————
—————

The long term goal is to implement functionality with this neat tool for uploading new emoji’s to slack:
https://github.com/sgreben/slack-emoji-upload

I have a wild thought that the two used together could allow for rapid expansion of Slack emoji capabilities! 
￼
edit: I went big - current 1 website scraped = 8668 emoji 

—————
—————

^^^^^^^^^^^^^^^^^
lastly: I’ll put up a blog post w/ the pictures I’ve taken along the way up at some point. Ruby is awesome.

Check out @Sylwia Vargas (she/her)’s blog I based this whole this on:
https://www.scrapingbee.com/blog/web-scraping-ruby/