# Social Media OSINT Tools Collection

A curated collection of the most useful tools for social media OSINT, grouped by platform.

Maintained by the [OSINTverse](https://osintverse.com) team. Pull requests are welcome.

> **Tip for command-line tools:** entries marked with an `ot install …` line are open-source tools you can install and run by name with [otinstaller](https://github.com/OSINTVerseHQ/OTinstaller), a free MIT-licensed tool manager that puts each tool in its own virtualenv. See [Installing the command-line tools](#installing-the-command-line-tools).

## Contents

1. [What is OSINT](#what-is-osint)
2. [What is Social Media OSINT](#what-is-social-media-osint)
3. [Installing the command-line tools](#installing-the-command-line-tools)
4. [Username and cross-platform search](#username-and-cross-platform-search)
5. [Facebook](#facebook)
6. [Instagram](#instagram)
7. [LinkedIn](#linkedin)
8. [X (Twitter)](#x-twitter)
9. [Pinterest](#pinterest)
10. [Reddit](#reddit)
11. [GitHub](#github)
12. [Snapchat](#snapchat)
13. [WhatsApp](#whatsapp)
14. [Skype](#skype)
15. [Telegram](#telegram)
16. [Discord](#discord)
17. [YouTube](#youtube)
18. [OnlyFans](#onlyfans)
19. [TikTok](#tiktok)
20. [Bluesky](#bluesky)
21. [Mastodon and the Fediverse](#mastodon-and-the-fediverse)
22. [Twitch](#twitch)
23. [VK](#vk)
24. [Steam](#steam)
25. [Other](#other)
26. [Further reading and resources](#further-reading-and-resources)
27. [FAQ](#faq)
28. [Contributions](#contributions)

## What is OSINT

Open source intelligence (OSINT) is the practice of collecting information from published or otherwise publicly available sources. OSINT operations, whether practiced by IT security pros, malicious hackers, or state-sanctioned intelligence operatives, use advanced techniques to search through the vast haystack of visible data to find the needles they're looking for to achieve their goals—and learn information that many don't realize is public.

## What is Social Media OSINT

Social media OSINT, also known as social media intelligence (SOCMINT), is intelligence gathered from social media sites like Facebook, X (Twitter), Instagram and others. It is one element of open-source intelligence.

## Installing the command-line tools

Many of the GitHub tools in this list are Python projects, and each one installs a little differently. Rather than cloning and setting up each repo by hand, you can use [otinstaller](https://github.com/OSINTVerseHQ/OTinstaller) (Linux, Python 3.10–3.12) to install, run, update and remove them by name:

```bash
pipx install otinstaller
ot init
ot install sherlock maigret instaloader
ot run --all u:johndoe
```

`u:`, `e:`, `p:` and `d:` mark a username, email, phone number or domain, and otinstaller passes them to each tool in its own syntax. Results are saved under `./results/<tool>/<target>/`. The full list of supported tools is in the [otinstaller docs](https://osintverse.gitbook.io/otinstaller).

You can of course still install any of these tools straight from their own repositories.

## Username and cross-platform search

Most social media investigations start from a username, email or phone number. These tools check many platforms at once.

1. **Sherlock**
   - Link: [Sherlock](https://github.com/sherlock-project/sherlock)
   - Description: Hunt down social media accounts by username across hundreds of social networks.
   - Install: `ot install sherlock`

2. **Maigret**
   - Link: [Maigret](https://github.com/soxoj/maigret)
   - Description: Collect a dossier on a person by username from thousands of sites, and parse profile pages for extra details.
   - Install: `ot install maigret`

3. **Blackbird**
   - Link: [Blackbird](https://github.com/p1ngul1n0/blackbird)
   - Description: Search for accounts by username and email across social networks.
   - Install: `ot install blackbird`

4. **socialscan**
   - Link: [socialscan](https://github.com/iojw/socialscan)
   - Description: Accurately check whether a username or email is in use on major online platforms.
   - Install: `ot install socialscan`

5. **Holehe**
   - Link: [Holehe](https://github.com/megadose/holehe)
   - Description: Check whether an email is registered on sites like X, Instagram and many more, using their password-reset flows.
   - Install: `ot install holehe`

6. **Linkook**
   - Link: [Linkook](https://github.com/JackJuly/linkook)
   - Description: Discover linked social accounts and associated emails across platforms from a single username.
   - Install: `ot install linkook`

7. **NExfil**
   - Link: [NExfil](https://github.com/thewhiteh4t/nexfil)
   - Description: Find profiles by username across a large list of sites.
   - Install: `ot install nexfil`

8. **user-scanner**
   - Link: [user-scanner](https://github.com/kaifcodec/user-scanner)
   - Description: Email and username OSINT suite that pulls data from a single email or username.
   - Install: `ot install user-scanner`

9. **SearchIn**
   - Link: [SearchIn](https://osintverse.com/searchin)
   - Description: Web-based search across breach, people, social and domain data providers from one email, username or phone number, with results kept in a case. Paid per lookup; useful when you need provider data that free tools don't reach.

10. **Consensus OSINT**
    - Link: [Consensus OSINT](https://github.com/OSINT-Experts-Society/Consensus-OSINT)
    - Description: Local command-line tool that finds profiles by username, email or phone number, with enriched results and evidence graphs.

11. **Social Fetch**
    - Link: [Social Fetch](https://www.socialfetch.dev)
    - Description: API and MCP server for public profiles, posts, comments and video transcripts across TikTok, Instagram, YouTube, X, Reddit, LinkedIn and other platforms. 100 free credits, then paid.

12. **MyOSINT Username Checker**
    - Link: [MyOSINT Username Checker](https://www.myosintapp.com/username-checker.html)
    - Description: Browser-based username check across 100 sites that marks inconclusive results as unknown instead of guessing. Limited free use without an account; paid plans for more.

13. **WhatsMyName Web**
    - Link: [WhatsMyName Web](https://whatsmyname.app/)
    - Description: Check a username across hundreds of sites in the browser, using the community-maintained WhatsMyName dataset.

14. **Social Analyzer**
    - Link: [Social Analyzer](https://github.com/qeeqbox/social-analyzer)
    - Description: API, CLI and web app that finds a person's profiles across about 1,000 social media sites and websites.

15. **Snoop**
    - Link: [Snoop](https://github.com/snooppr/snoop)
    - Description: Username search across a large database of sites, with strong coverage of Russian-language platforms.

16. **Aliens Eye**
    - Link: [Aliens Eye](https://github.com/arxhr007/Aliens_eye)
    - Description: Find links to social media accounts by username.
    - Install: `ot install aliens-eye`

17. **GHunt**
    - Link: [GHunt](https://github.com/mxrch/GHunt)
    - Description: Investigate a Google account from an email address: profile details, public reviews, Maps contributions and more.
    - Install: `ot install ghunt`

18. **Ignorant**
    - Link: [Ignorant](https://github.com/megadose/ignorant)
    - Description: Check whether a phone number is registered on sites such as Instagram and Snapchat.
    - Install: `ot install ignorant`

19. **PhoneInfoga**
    - Link: [PhoneInfoga](https://github.com/sundowndev/phoneinfoga)
    - Description: Gather information on international phone numbers, such as carrier and line type, and generate search queries for the number's footprint.

20. **Epieos**
    - Link: [Epieos](https://epieos.com/)
    - Description: Find accounts linked to an email address or phone number, including the Google account behind an email. Free and paid results.

21. **OSINT Industries**
    - Link: [OSINT Industries](https://www.osint.industries/)
    - Description: Real-time lookup of the accounts registered to an email, phone number or username across many services. Paid.

22. **Predicta Search**
    - Link: [Predicta Search](https://predictasearch.com)
    - Description: Reverse lookup of an email, phone number, username or name across social accounts. Paid.

23. **NAMINT**
    - Link: [NAMINT](https://seintpl.github.io/NAMINT/)
    - Description: Enter a first, middle and last name to get likely username and email patterns with ready-made search links.

## Facebook

1. **Facebook Recover Lookup**
   - Link: [Facebook Recover Lookup](https://www.facebook.com/login/identify?ctx=recover)
   - Description: Check whether a given email or phone number is associated with a Facebook account.

2. **Meta Content Library**
   - Link: [Meta Content Library](https://transparency.meta.com/researchtools/meta-content-library/)
   - Description: Meta's replacement for CrowdTangle, which it shut down in August 2024. Search public content from Facebook, Instagram and Threads. Access needs an approved application and is aimed at academic and non-profit researchers.

3. **Social Searcher**
   - Link: [Social Searcher](https://www.social-searcher.com/)
   - Description: Monitor public social mentions across social networks and the web.

4. **Lookup-id.com**
   - Link: [Lookup-id.com](https://lookup-id.com/)
   - Description: Find the Facebook ID of a profile or group.

5. **Who Posted What**
   - Link: [Who Posted What](https://whopostedwhat.com/)
   - Description: Facebook keyword search for people who work in the public interest. Lets you search keywords on specific dates.

6. **SOWsearch**
   - Link: [SOWsearch](https://www.sowsearch.info/)
   - Description: A simple interface for searching Facebook posts, people and photos with filters.

7. **Facebook Graph Searcher**
   - Link: [Facebook Graph Searcher](https://intelx.io/tools?tab=facebook)
   - Description: Search for people on Facebook.

8. **Facebook People Search**
   - Link: [Facebook People Search](https://www.facebook.com/directory/people/)
   - Description: Search Facebook's people directory by name.

9. **DumpItBlue+**
   - Link: [DumpItBlue+](https://chrome.google.com/webstore/detail/dumpitblue%2B/igmgknoioooacbcpcfgjigbaajpelbfe/)
   - Description: Dump Facebook content for analysis or reporting.

10. **Export Comments**
    - Link: [Export Comments](https://exportcomments.com/)
    - Description: Export comments from social media posts to an Excel file.

11. **Facebook Applications**
    - Link: [Facebook Applications](https://khalil-shreateh.com/khalil.shtml/social_applications/facebook-applications/)
    - Description: A collection of online tools that automate Facebook lookups.

12. **Social Analyzer**
    - Link: [SocialAnalyzer - Social Sentiment & Analysis](https://chromewebstore.google.com/detail/socialanalyzer-social-sen/efeikkcpimdfpdlmlbjdecnmkknjcfcp)
    - Description: A free social media monitoring and analysis extension.

13. **AnalyzeID**
    - Link: [AnalyzeID](https://analyzeid.com/)
    - Description: Find sites that may share an owner, including by Facebook App ID match.

14. **Facebook Matrix**
    - Link: [Facebook Matrix](https://plessas.net/facebookmatrix)
    - Description: Formulas for searching Facebook.

15. **StalkFace**
    - Link: [StalkFace](https://stalkface.com/en/)
    - Description: Toolkit for looking up public Facebook profile content.

16. **Search is Back**
    - Link: [Search is Back](https://searchisback.com/)
    - Description: Find people and events on Facebook by location, relationships and more.

17. **Meta Ad Library**
    - Link: [Meta Ad Library](https://www.facebook.com/ads/library/)
    - Description: Search the ads running on Facebook and Instagram, and archived political and issue ads, by advertiser or keyword.

18. **Have I Been Zuckered**
    - Link: [Have I Been Zuckered](https://haveibeenzuckered.com/)
    - Description: Check whether a phone number appears in the 2021 leak of 533 million Facebook accounts.

19. **FDown**
    - Link: [FDown](https://fdown.net)
    - Description: Download public Facebook videos.

## Instagram

1. **IFTTT Integrations**
   - Link: [IFTTT Instagram integrations](https://ifttt.com/instagram)
   - Description: Popular Instagram workflows and automations.

2. **Picuki**
   - Link: [Picuki](https://www.picuki.com/)
   - Description: Browse publicly available Instagram content without logging in.

3. **Imginn**
   - Link: [Imginn](https://imginn.io/)
   - Description: View and download Instagram content in one place.

4. **Instaloader**
   - Link: [Instaloader](https://github.com/instaloader/instaloader)
   - Description: Download pictures or videos along with their captions and other metadata from Instagram.
   - Install: `ot install instaloader`

5. **SoIG**
   - Link: [SoIG](https://github.com/yezz123/SoIG)
   - Description: Collects a range of information from an Instagram account that you can't see from the profile alone.

6. **Osintgram**
   - Link: [Osintgram](https://github.com/Datalux/Osintgram)
   - Description: Interactive shell to collect, analyze and run reconnaissance on Instagram accounts.

7. **Toutatis**
   - Link: [Toutatis](https://github.com/megadose/toutatis)
   - Description: Extract information such as emails, phone numbers and IDs from Instagram accounts.
   - Install: `ot install toutatis`

8. **instalooter**
   - Link: [instalooter](https://pypi.org/project/instalooter/)
   - Description: Download any picture or video from an Instagram profile without API access.

9. **instagram_monitor**
   - Link: [instagram_monitor](https://github.com/misiektoja/instagram_monitor)
   - Description: Track an Instagram account's activity and profile changes over time, with notifications.
   - Install: `ot install instagram-monitor`

10. **Instagram Location Search**
    - Link: [Instagram Location Search](https://github.com/bellingcat/instagram-location-search)
    - Description: Bellingcat tool that finds Instagram location IDs near given coordinates.
    - Install: `ot install instagram-location-search`

11. **Exportgram**
    - Link: [Exportgram](https://exportgram.net/)
    - Description: Export Instagram comments to Excel, CSV and JSON.

12. **Profile Analyzer**
    - Link: [Profile Analyzer](https://inflact.com/tools/profile-analyzer/)
    - Description: Free statistics for any public Instagram profile.

13. **Find Instagram User ID**
    - Link: [Find Instagram User ID](https://www.codeofaninja.com/tools/find-instagram-user-id/)
    - Description: Get an Instagram account's numeric ID from its username.

14. **Instahunt**
    - Link: [Instahunt](https://instahunt.huntintel.io/)
    - Description: Find Instagram posts around a location.

15. **insto**
    - Link: [insto](https://github.com/subzeroid/insto)
    - Description: Interactive Instagram OSINT CLI with a scriptable one-shot mode, snapshot and diff watching, and Maltego CSV export. Uses the HikerAPI service by default, so no Instagram login is needed, with an optional aiograpi backend for data behind the login wall.

16. **ig-harvester**
    - Link: [ig-harvester](https://github.com/anurag-panda-dev/ig-harvester)
    - Description: Open-source Playwright collector that saves posts, comment threads, followers and following through your own logged-in Chrome, with JSON, CSV and SQLite export and a local analysis dashboard.

17. **StoryLurk Post Viewer**
    - Link: [StoryLurk Post Viewer](https://storylurk.com/instagram-post-viewer/)
    - Description: Browse the photos and videos in a public account's posts and carousels without signing in.

18. **Osintgraph**
    - Link: [Osintgraph](https://github.com/XD-MHLOO/Osintgraph)
    - Description: Maps a target's Instagram data and relationships into Neo4j for social network analysis.

19. **instagrapi**
    - Link: [instagrapi](https://github.com/subzeroid/instagrapi)
    - Description: Python library for Instagram's private API that many collection scripts build on. Needs a logged-in account.

20. **StorySaver**
    - Link: [StorySaver](https://www.storysaver.net/)
    - Description: Download stories and highlights from public Instagram accounts.

## LinkedIn

1. **RecruitEm**
   - Link: [RecruitEm](https://recruitin.net/)
   - Description: Builds Google boolean strings that search public LinkedIn and other social profiles.

2. **RocketReach**
   - Link: [RocketReach](https://rocketreach.co/person)
   - Description: Look up contact information for professionals and companies.

3. **PhantomBuster**
   - Link: [PhantomBuster](https://phantombuster.com/phantombuster)
   - Description: Automation suite that includes data extraction from LinkedIn and other platforms.

4. **LinkedProspect Boolean Search**
   - Link: [LinkedIn Boolean Search](https://linkedprospect.com/linkedin-boolean-search-tool/#tool)
   - Description: Build a targeted list of LinkedIn people using boolean search.

5. **ReverseContact**
   - Link: [ReverseContact](https://www.reversecontact.com/)
   - Description: Find LinkedIn profiles associated with an email.

6. **LinkedIn Search Engine**
   - Link: [Programmable Search Engine](https://cse.google.com/cse?cx=daaf18e804f81bed0)
   - Description: Google Programmable Search Engine restricted to LinkedIn profiles.

7. **Free People Search Tool**
   - Link: [Free People Search Tool](https://freepeoplesearchtool.com/#gsc.tab=0)
   - Description: Find people on LinkedIn and other sites through search engines.

8. **IntelligenceX LinkedIn**
   - Link: [IntelligenceX LinkedIn](https://intelx.io/tools?tab=linkedin)
   - Description: Web-based tool for searching LinkedIn.

9. **IntelTechniques LinkedIn Tool**
   - Link: [IntelTechniques LinkedIn Tool](https://inteltechniques.com/tools/Linkedin.html)
   - Description: An interface that groups several LinkedIn search techniques.

10. **LinkedInt**
    - Link: [LinkedInt](https://github.com/vysecurity/LinkedInt)
    - Description: LinkedIn intelligence and employee enumeration.

11. **InSpy**
    - Link: [InSpy](https://github.com/jobroche/InSpy)
    - Description: Python-based LinkedIn enumeration tool.

12. **CrossLinked**
    - Link: [CrossLinked](https://github.com/m8sec/CrossLinked)
    - Description: Collects valid employee names from an organization through search engine scraping.
    - Install: `ot install crosslinked`

13. **LinkedInDumper**
    - Link: [LinkedInDumper](https://github.com/l4rm4nd/LinkedInDumper)
    - Description: Dump a company's employee list from the LinkedIn API using your own session cookie.

14. **linkedin2username**
    - Link: [linkedin2username](https://github.com/initstring/linkedin2username)
    - Description: Generate likely username lists from a company's employees on LinkedIn.

15. **LinkedIn Ad Library**
    - Link: [LinkedIn Ad Library](https://www.linkedin.com/ad-library/)
    - Description: Search ads run on LinkedIn by advertiser, keyword, country and date.

## X (Twitter)

1. **X Pro (formerly TweetDeck)**
   - Link: [X Pro](https://pro.x.com/)
   - Description: View multiple timelines and searches side by side. Now requires an X Premium subscription.

2. **Followerwonk**
   - Link: [Followerwonk](https://followerwonk.com/bio)
   - Description: Search X accounts by bio, and compare followers.

3. **X Advanced Search**
   - Link: [X Advanced Search](https://x.com/search-advanced)
   - Description: Search X with filters for accounts, dates, engagement and more.

4. **Wayback Tweets**
   - Link: [Wayback Tweets](https://waybacktweets.streamlit.app/)
   - Description: Display many archived tweets from the Wayback Machine without opening each link.

5. **memory.lol**
   - Link: [memory.lol](https://memory.lol/app/)
   - Description: Historical usernames for X accounts.

6. **SocialData API**
   - Link: [SocialData API](https://socialdata.tools/)
   - Description: Unofficial X API alternative for historical tweets, profiles, lists and Spaces.

7. **Tinfoleak**
   - Link: [Tinfoleak](https://tinfoleak.com/)
   - Description: Search for information leaks from X users.

8. **OSoMe Network Tool**
   - Link: [Network Tool](https://osome.iu.edu/tools/networks/)
   - Description: Explore how information spreads across X with an interactive network.

9. **Foller**
   - Link: [Foller](https://foller.me/)
   - Description: Analytics and topics for any public X profile.

10. **SimpleScraper OSINT**
    - Link: [SimpleScraper OSINT](https://airtable.com/appyDhNeSetZU0rIw/shrceHfvukijgln9q/tblxgilU0SzfXNEwS/viwde4ACDDOpeJ8aO?blocks=bipxY3tKD5Lx0wmEU)
    - Description: An Airtable that scrapes OSINT-related X accounts and saves tweets that contain coordinates.

11. **Deleted Tweet Finder**
    - Link: [Deleted Tweet Finder](https://cache.digitaldigging.org/)
    - Description: Search for deleted tweets across multiple archival services.

12. **Aware Online Twitter Search Tool**
    - Link: [Twitter search tool](https://www.aware-online.com/en/osint-tools/twitter-search-tool/)
    - Description: Build advanced search queries for X.

13. **Twitter Video Downloader**
    - Link: [Twitter Video Downloader](https://twittervideodownloader.com/)
    - Description: Download videos and GIFs from tweets.

14. **Download Twitter Data**
    - Link: [Download Twitter Data](https://www.twtdata.com/)
    - Description: Download X data as CSV by handle, keyword, hashtag, list ID or Space ID.

15. **Twitonomy**
    - Link: [Twitonomy](https://www.twitonomy.com/)
    - Description: Detailed analytics for X accounts.

16. **TweeterID**
    - Link: [TweeterID](https://tweeterid.com/)
    - Description: Convert an X handle to its numeric ID and back.

17. **BirdHunt**
    - Link: [BirdHunt](https://birdhunt.huntintel.io/)
    - Description: Find posts around a location.

18. **PeekVault**
    - Link: [PeekVault](https://peekvault.com/)
    - Description: Search an account's public posts in the Internet Archive index, including deleted ones, preview the archived snapshots and export the results. Limited free daily use.

19. **TwiFlux**
    - Link: [TwiFlux](https://twiflux.com/)
    - Description: Browser-based X utilities: video, image, tweet and thread downloaders, format converters and a search builder.

20. **Twitee**
    - Link: [Twitee](https://twitee.co/)
    - Description: Browser-based viewer for public X profiles, posts and media without an X account.

21. **Deleted Tweets Finder**
    - Link: [Deleted Tweets Finder](https://deletedtweetsfinder.com/)
    - Description: Scan a username's Wayback Machine captures across twitter.com, x.com and mobile.twitter.com, and check which posts have since been deleted. Free scan; bulk exports are paid.

22. **twscrape**
    - Link: [twscrape](https://github.com/vladkens/twscrape)
    - Description: Python library and CLI for X search, profiles, followers and timelines through its internal API, using your own accounts.

23. **Username and Bio History**
    - Link: [Username and Bio History](https://twitter.lolarchiver.com)
    - Description: Username, display name and bio history for X accounts. Partly free.

24. **Trends24**
    - Link: [Trends24](https://trends24.in)
    - Description: Trending topics on X by country and city, hour by hour.

25. **Thread Reader**
    - Link: [Thread Reader](https://threadreaderapp.com/)
    - Description: Unrolls an X thread into a single page that is easy to read and archive.

26. **ExportData**
    - Link: [ExportData](https://www.exportdata.io/)
    - Description: Export historical posts, followers and following lists. Paid.

27. **The Twitter Stream Grab**
    - Link: [The Twitter Stream Grab](https://archive.org/details/twitterstream)
    - Description: Internet Archive collection of monthly JSON grabs from the public Twitter sample stream, starting in 2011.

## Pinterest

1. **DownAlbum**
   - Link: [DownAlbum](https://chrome.google.com/webstore/detail/downalbum/cgjnhhjpfcdhbhlcmmjppicjmgfkppok)
   - Description: Chrome extension for downloading photo albums from sites including Pinterest.

2. **Experts PHP: Pinterest Photo Downloader**
   - Link: [Pinterest Photo Downloader](https://www.expertsphp.com/pinterest-photo-downloader.html)
   - Description: Download photos from Pinterest.

3. **Pingroupie**
   - Link: [Pingroupie](http://pingroupie.com)
   - Description: Meta search engine for Pinterest group boards, influencers, pins and keywords.

4. **Tailwind**
   - Link: [Tailwind](https://www.tailwindapp.com)
   - Description: Social media scheduling and management tool that supports Pinterest.

5. **Pinterest Guest**
   - Link: [Pinterest Guest](https://addons.mozilla.org/en-US/firefox/addon/pinterest-guest)
   - Description: Firefox add-on for browsing Pinterest without logging in.

6. **SourcingLab: Pinterest**
   - Link: [SourcingLab: Pinterest](https://sourcinglab.io/search/pinterest)
   - Description: Search for pins, boards and users.

## Reddit

> Many Reddit search tools relied on the Pushshift archive, which has been restricted since 2023. Some of the tools below may return partial results.

1. **F5Bot**
   - Link: [F5Bot](https://f5bot.com)
   - Description: Email notifications for new Reddit posts matching your keywords.

2. **Mostly Harmless**
   - Link: [Mostly Harmless](http://kerrick.github.io/Mostly-Harmless/#features)
   - Description: Browser extension that shows Reddit discussions about the page you're on.

3. **PhantomBuster**
   - Link: [PhantomBuster](https://phantombuster.com/phantombuster?category=reddit)
   - Description: Automation suite with Reddit data extraction.

4. **rdddeck**
   - Link: [rdddeck](https://rdddeck.com)
   - Description: Real-time dashboard for monitoring multiple subreddits.

5. **Readr for Reddit**
   - Link: [Readr for Reddit](https://chrome.google.com/webstore/detail/readr-forreddit/molhdaofohigaepljchpmfablknhabmo)
   - Description: Chrome extension for an improved Reddit reading experience.

6. **Reddit Comment Search**
   - Link: [Reddit Comment Search](https://redditcommentsearch.com)
   - Description: Search a user's Reddit comments.

7. **Redditery**
   - Link: [Redditery](http://www.redditery.com)
   - Description: Explore Reddit posts and comments by various criteria.

8. **Hacks (EdOverflow)**
   - Link: [Hacks](https://github.com/EdOverflow/hacks)
   - Description: Collection of web tricks and tools, including Reddit techniques.

9. **Reddit List**
   - Link: [Reddit List](http://redditlist.com)
   - Description: Directory of popular subreddits by category.

10. **RedditP**
    - Link: [RedditP](https://www.redditp.com)
    - Description: View a subreddit's images as a full-screen slideshow.

11. **Reddit Search**
    - Link: [Reddit Search (realsrikar)](https://realsrikar.github.io/reddit-search)
    - Link: [Reddit Search (cemulate)](http://cemulate.github.io/reddit-search)
    - Link: [Reddit Search (reddit-search)](http://reddit-search.surge.sh)
    - Link: [Reddit Search (react-reddit-search-app)](https://react-reddit-search-app.web.app)
    - Link: [Finddit](https://viralharia.github.io/finddit)
    - Description: Various tools for searching posts and comments on Reddit.

12. **Reddit Stream**
    - Link: [Reddit Stream](http://reddit-stream.com)
    - Description: Live stream of comments in a Reddit thread.

13. **Reddit Enhancement Suite**
    - Link: [Reddit Enhancement Suite (Chrome)](https://chrome.google.com/webstore/detail/redditenhancementsuite/kbmfpngjjgdllneeigpgjifpgocmfgmb)
    - Link: [Reddit Enhancement Suite (Firefox)](https://addons.mozilla.org/en-GB/firefox/addon/reddit-enhancement-suite)
    - Description: Browser extension that adds features to Reddit browsing.

14. **Reddit User Analyser**
    - Link: [Reddit User Analyser](https://atomiks.github.io/reddit-user-analyser)
    - Description: Analyze and visualize the activity of a Reddit user.

15. **redditvids**
    - Link: [redditvids](https://redditvids.com)
    - Description: Watch Reddit videos and browse video subreddits.

16. **Reditr**
    - Link: [Reditr](http://reditr.com)
    - Description: Desktop Reddit client.

17. **Reeddit**
    - Link: [Reeddit](https://reedditapp.com)
    - Description: Minimal Reddit web client.

18. **ReSavr**
    - Link: [ReSavr](https://www.resavr.com)
    - Description: Find deleted Reddit comments.

19. **SMAT**
    - Link: [SMAT](https://www.smat-app.com/timeline)
    - Description: Social media analysis toolkit for tracking terms over time, including on Reddit.

20. **socid_extractor**
    - Link: [socid_extractor](https://github.com/soxoj/socid_extractor)
    - Description: Turn a profile URL from Reddit and 150+ other sites into a structured record.
    - Install: `ot install socid-extractor`

21. **Suggest me a subreddit**
    - Link: [Suggest me a subreddit](https://nikas.praninskas.com/suggest-subreddit)
    - Description: Subreddit recommendations based on your interests.

22. **Subreddits**
    - Link: [Subreddits](http://subreddits.org)
    - Description: Directory of active subreddits by category.

23. **uforio**
    - Link: [uforio](http://uforio.com)
    - Description: Word clouds from Reddit comment threads.

24. **Universal Reddit Scraper (URS)**
    - Link: [Universal Reddit Scraper (URS)](https://github.com/JosephLai241/URS)
    - Description: Scrape Reddit posts, comments and users for analysis.

25. **Vizit**
    - Link: [Vizit](https://redditstuff.github.io/sna/vizit)
    - Description: Visualize relationships between subreddits.

26. **Wisdom of Reddit**
    - Link: [Wisdom of Reddit](https://wisdomofreddit.com)
    - Description: Search insightful Reddit comments.

27. **Arctic Shift**
    - Link: [Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift)
    - Description: Search and download archived Reddit posts and comments through a web interface, API and data dumps. A working alternative to Pushshift.

28. **PullPush**
    - Link: [PullPush](https://pullpush.io/)
    - Description: Pushshift-compatible API for searching archived Reddit posts and comments, including removed ones.

29. **Reveddit**
    - Link: [Reveddit](https://www.reveddit.com/)
    - Description: Shows removed posts and comments for a username, subreddit or link.

30. **RedditMetis**
    - Link: [RedditMetis](https://redditmetis.com/)
    - Description: Summary and statistics for a Reddit account: activity, top subreddits and frequent words.

31. **Subreddit Stats**
    - Link: [Subreddit Stats](https://subredditstats.com/)
    - Description: Statistics for any subreddit, and related subreddits ranked by user overlap.

32. **Bulk Downloader for Reddit**
    - Link: [Bulk Downloader for Reddit](https://github.com/Serene-Arc/bulk-downloader-for-reddit)
    - Description: Download posts, comments and media from subreddits, users or saved lists.

## GitHub

1. **Digital Privacy**
   - Link: [Digital Privacy](https://github.com/ffffffff0x/Digital-Privacy)
   - Description: Collection of resources on digital privacy and security.

2. **Find GitHub User ID**
   - Link: [Find GitHub User ID](http://caius.github.io/github_id)
   - Description: Find the numeric ID of a GitHub user.

3. **GH Archive**
   - Link: [GH Archive](http://www.gharchive.org)
   - Description: Public dataset of GitHub activity events.

4. **GitGot**
   - Link: [GitGot](https://github.com/BishopFox/GitGot)
   - Description: Semi-automated, feedback-driven tool for searching public GitHub data for secrets.

5. **gitGraber**
   - Link: [gitGraber](https://github.com/hisxo/gitGraber)
   - Description: Monitor GitHub for sensitive data in real time.

6. **git-hound**
   - Link: [git-hound](https://github.com/tillson/git-hound)
   - Description: Find sensitive information exposed in GitHub repositories.

7. **GitHub Dorks**
   - Link: [GitHub Dorks](https://github.com/techgaun/github-dorks)
   - Description: GitHub search queries for finding sensitive information.

8. **GitHub Stars**
   - Link: [GitHub Stars](http://githubstars.com)
   - Description: Showcases popular GitHub repositories.

9. **GitHub Trending RSS**
   - Link: [GitHub Trending RSS](https://mshibanami.github.io/GitHubTrendingRSS)
   - Description: RSS feeds for trending repositories.

10. **GitHub Username Search Engine**
    - Link: [GitHub Username Search Engine (jonnygovish)](https://jonnygovish.github.io/Github-username-search-engine)
    - Link: [GitHub Username Search Engine (githubnotes)](https://githubnotes-47071.firebaseapp.com/#/?_k=n0bgxn)
    - Description: Search for GitHub users with filters.

11. **GitHut**
    - Link: [GitHut](https://githut.info)
    - Description: Statistics and visualizations of programming languages on GitHub.

12. **GitFive**
    - Link: [GitFive](https://github.com/mxrch/GitFive)
    - Description: Track a GitHub user: username history, name variations, emails found in commits and linked accounts.

13. **OSGINT**
    - Link: [OSGINT](https://github.com/hippiiee/osgint)
    - Description: Collect information on a GitHub user, such as emails from commits and public keys, or find the account behind an email.

14. **TruffleHog**
    - Link: [TruffleHog](https://github.com/trufflesecurity/trufflehog)
    - Description: Find leaked credentials in Git repositories and check whether they are still valid.

15. **Gitleaks**
    - Link: [Gitleaks](https://github.com/gitleaks/gitleaks)
    - Description: Scan Git repositories for hardcoded secrets.

16. **GitHub Code Search**
    - Link: [GitHub Code Search](https://github.com/search?type=code)
    - Description: GitHub's own code search with regex, path and language filters. Needs a logged-in account.

17. **Star History**
    - Link: [Star History](https://star-history.com)
    - Description: Chart how a repository's star count changed over time, which helps spot bought stars.

## Snapchat

1. **addmeContacts**
   - Link: [addmeContacts](http://add-me-contacts.com)
   - Description: Directory of usernames for Snapchat and other platforms.

2. **ChatToday**
   - Link: [ChatToday](https://chattoday.com)
   - Description: Directory of usernames for chat apps.

3. **Gebruikersnamen: Snapchat**
   - Link: [Gebruikersnamen: Snapchat](https://gebruikersnamen.nl/snapchat)
   - Description: Find Snapchat usernames.

4. **GhostCodes**
   - Link: [GhostCodes](https://www.ghostcodes.com)
   - Description: Discover Snapchat users and their stories.

5. **Snap Map**
   - Link: [Snap Map](https://map.snapchat.com)
   - Description: Public Snaps from around the world on a map.

6. **snapchat-map-scraper**
   - Link: [snapchat-map-scraper](https://github.com/nemec/snapchat-map-scraper)
   - Description: Scrape public Snapchat stories from the Snap Map.

7. **Snap Political Ads Library**
   - Link: [Snap Political Ads Library](https://www.snap.com/en-GB/political-ads)
   - Description: Snapchat's library of political ads.

8. **Social Finder**
   - Link: [Social Finder](https://socialfinder.app)
   - Description: Search for social media profiles across platforms.

9. **SnapIntel**
   - Link: [SnapIntel](https://github.com/Kr0wZ/SnapIntel)
   - Description: Python tool that gathers information about Snapchat users.

10. **AddMeS**
    - Link: [AddMeS](https://addmes.io/)
    - Description: "Add me" directory of Snapchat users.

11. **ViewSnapStories**
    - Link: [ViewSnapStories](https://viewsnapstories.com/)
    - Description: View and download public Snapchat stories without logging in.

12. **SnapDataHub**
    - Link: [SnapDataHub](https://snapdatahub.com)
    - Description: Public Snapchat creator analytics: subscriber counts, Spotlight views and engagement for a public profile, without logging in. Some features are paid.

## WhatsApp

1. **checkwa**
   - Link: [checkwa](https://checkwa.online)
   - Description: Check whether phone numbers are registered on WhatsApp.

2. **WhatsApp Fake Chat**
   - Link: [WhatsApp Fake Chat](http://www.fakewhats.com/generator)
   - Description: Generate fake WhatsApp conversations. Useful for training and for recognizing fabricated screenshots.

3. **whatsfoto**
   - Link: [whatsfoto](https://github.com/zoutepopcorn/whatsfoto)
   - Description: Download WhatsApp profile pictures.

4. **whatsapp-osint**
   - Link: [whatsapp-osint](https://github.com/jasperan/whatsapp-osint)
   - Description: Log a WhatsApp account's online and offline events.
   - Install: `ot install whatsapp-osint`

5. **WhatsApp Chat Exporter**
   - Link: [WhatsApp Chat Exporter](https://github.com/KnugiHK/WhatsApp-Chat-Exporter)
   - Description: Convert WhatsApp chat databases and exports from Android or iOS into readable HTML or JSON.

6. **WhatsAnalyze**
   - Link: [WhatsAnalyze](https://whatsanalyze.com)
   - Description: Statistics from an exported WhatsApp chat: timeline, message frequency and word cloud.

## Skype

> Microsoft retired Skype in May 2025. These tools are kept for historical lookups.

1. **addmeContacts**
   - Link: [addmeContacts](http://add-me-contacts.com)
   - Description: Directory of usernames for Skype and other platforms.

2. **ChatToday**
   - Link: [ChatToday](https://chattoday.com)
   - Description: Directory of usernames for chat apps.

3. **Skypli**
   - Link: [Skypli](https://www.skypli.com)
   - Description: Search for Skype users.

## Telegram

1. **ChatBottle: Telegram**
   - Link: [ChatBottle: Telegram](https://chatbottle.co/bots/telegram)
   - Description: Directory of Telegram bots.

2. **ChatToday**
   - Link: [ChatToday](https://chattoday.com)
   - Description: Directory of usernames for chat apps.

3. **informer**
   - Link: [informer](https://github.com/paulpierre/informer)
   - Description: Telegram mass surveillance and monitoring bot framework.

4. **IntelligenceX: Telegram**
   - Link: [IntelligenceX: Telegram](https://intelx.io/tools?tab=telegram)
   - Description: Search and analyze Telegram data.

5. **Lyzem**
   - Link: [Lyzem](https://lyzem.com)
   - Description: Search Telegram groups and channels.

6. **Telegram Channels**
   - Link: [telegramchannels.me](https://telegramchannels.me)
   - Link: [tlgrm.eu](https://tlgrm.eu/channels)
   - Description: Directories of Telegram channels by topic.

7. **Telegram Channels Search**
   - Link: [Telegram Channels Search](https://xtea.io/ts_en.html)
   - Description: Search engine for Telegram channels by keyword.

8. **Telegram Directory**
   - Link: [Telegram Directory](https://tdirectory.me)
   - Description: Directory of Telegram channels, groups and bots.

9. **Telegram Group**
   - Link: [Telegram Group](https://www.telegram-group.com)
   - Description: Search and join Telegram groups.

10. **telegram-history-dump**
    - Link: [telegram-history-dump](https://github.com/tvdstaaij/telegram-history-dump)
    - Description: Dump the history of Telegram chats.

11. **telegram-osint-lib**
    - Link: [telegram-osint-lib](https://github.com/Postuf/telegram-osint-lib)
    - Description: Library for performing OSINT on Telegram.

12. **TeleGram-Scraper**
    - Link: [TeleGram-Scraper](https://github.com/th3unkn0n/TeleGram-Scraper)
    - Description: Scrape members and media from Telegram groups.

13. **Telepathy**
    - Link: [Telepathy](https://github.com/prose-intelligence-ltd/Telepathy-Community)
    - Description: Toolkit for investigating Telegram chats and accounts.
    - Install: `ot install telepathy`

14. **Telegram Phone Number Checker**
    - Link: [Telegram Phone Number Checker](https://github.com/bellingcat/telegram-phone-number-checker)
    - Description: Bellingcat tool that checks whether phone numbers are connected to Telegram accounts.
    - Install: `ot install telegram-phone-number-checker`

15. **Tgram.io**
    - Link: [Tgram.io](https://tgram.io)
    - Description: Search Telegram channels, groups and bots.

16. **TGStat**
    - Link: [TGStat](https://tgstat.com)
    - Link: [TGStat RU](https://tgstat.ru)
    - Description: Analytics and search for Telegram channels and groups.

17. **TGScope**
    - Link: [TGScope](https://tgscope.io)
    - Link: [Channel creation date checker](https://tgscope.io/tools/telegram-channel-creation-date)
    - Link: [Channel network checker](https://tgscope.io/tools/telegram-channel-network)
    - Description: Search engine and catalog of public Telegram channels by topic, language and size. Its tools estimate when a channel was created and show other channels that list the same ad contact.

18. **Telegago**
    - Link: [Telegago](https://cse.google.com/cse?cx=006368593537057042503:efxu7xprihg)
    - Description: Google Programmable Search Engine for public Telegram channels, groups and posts.

19. **Telerecon**
    - Link: [Telerecon](https://github.com/sockysec/Telerecon)
    - Description: Reconnaissance framework for investigating Telegram users, channels and messages.

20. **Telegram Tracker**
    - Link: [Telegram Tracker](https://github.com/estebanpdl/telegram-tracker)
    - Description: Collect public channels through Telegram's API and turn them into datasets and network graphs.

21. **Maltego Telegram**
    - Link: [Maltego Telegram](https://github.com/vognik/maltego-telegram)
    - Description: Entities and transforms for Telegram investigations in Maltego.

22. **TOsint**
    - Link: [TOsint](https://github.com/drego85/tosint)
    - Description: Extract information from Telegram bots and the channels they post to. Used to investigate bots found in phishing kits and malware.

## Discord

1. **DiscordOSINT**
   - Link: [DiscordOSINT](https://github.com/husseinmuhaisen/DiscordOSINT)
   - Description: Resources for conducting research on Discord, including search syntax.

2. **Discord.name**
   - Link: [Discord.name](https://discord.name/)
   - Description: Discord profile lookup by user ID.

3. **Lookup Guru**
   - Link: [Lookup Guru](https://lookup.guru/)
   - Description: Discord profile lookup by user ID.

4. **Discord History Tracker**
   - Link: [Discord History Tracker](https://dht.chylex.com/)
   - Description: Save chat history from servers, groups and DMs and view it offline.

5. **Top.gg**
   - Link: [Top.gg](https://top.gg/)
   - Description: Directory of Discord bots and servers.

6. **Discord.id**
   - Link: [Discord.id](https://discord.id/)
   - Description: Unofficial Discord profile lookup by ID.

7. **Disboard**
   - Link: [Disboard](https://disboard.org/)
   - Description: List and find public Discord servers.

8. **VaultCord Discord ID Lookup**
   - Link: [VaultCord Discord ID Lookup](https://vaultcord.com/tools/discord-id-lookup)
   - Description: Discord profile lookup by user ID, including avatar, profile decorations, badges and account age.

9. **DiscordChatExporter**
   - Link: [DiscordChatExporter](https://github.com/Tyrrrz/DiscordChatExporter)
   - Description: Export message history from a Discord channel or DM to HTML, JSON, CSV or text.

10. **DiscordLeaks**
    - Link: [DiscordLeaks](https://discordleaks.unicornriot.ninja/discord/)
    - Description: Unicorn Riot's searchable archive of leaked chats from far-right Discord servers.

## YouTube

1. **Yark**
   - Link: [Yark](https://github.com/Owez/yark)
   - Description: Archive YouTube channels, including metadata changes and deleted videos, and browse them offline.
   - Install: `ot install yark`

2. **Auto Archiver**
   - Link: [Auto Archiver](https://github.com/bellingcat/auto-archiver)
   - Description: Bellingcat tool that archives posts and media from YouTube, X, Telegram, TikTok and more.
   - Install: `ot install auto-archiver`

3. **yt-dlp**
   - Link: [yt-dlp](https://github.com/yt-dlp/yt-dlp)
   - Description: Download video, audio, subtitles and metadata from YouTube and thousands of other sites.

4. **YouTube Metadata**
   - Link: [YouTube Metadata](https://mattw.io/youtube-metadata/)
   - Description: Show what the YouTube API returns for a video, channel or playlist, including the exact upload time and tags.

5. **YouTube Geofind**
   - Link: [YouTube Geofind](https://mattw.io/youtube-geofind/)
   - Description: Find geotagged videos by location, channel or topic and see them on a map.

6. **Filmot**
   - Link: [Filmot](https://filmot.com/)
   - Description: Search inside YouTube captions and subtitles.

7. **Hadzy**
   - Link: [Hadzy](https://www.hadzy.com/)
   - Description: Search, sort and analyze the comments on a YouTube video.

8. **youtube-comment-downloader**
   - Link: [youtube-comment-downloader](https://github.com/egbertbouman/youtube-comment-downloader)
   - Description: Download the comments on a YouTube video without using the API.

9. **youtube-transcript-api**
   - Link: [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api)
   - Description: Fetch the transcript or subtitles of a YouTube video, including auto-generated ones, without an API key.

10. **YouTube Video Finder**
    - Link: [YouTube Video Finder](https://findyoutubevideo.thetechrobo.ca/)
    - Description: Look for archived copies of a deleted or private YouTube video across several archives.

11. **Forge Data YouTube Comments Scraper**
    - Link: [Forge Data YouTube Comments Scraper](https://apify.com/forge-data/youtube-comments-scraper)
    - Description: Export public YouTube comments and replies from videos, Shorts, playlists, channels or search results to CSV, Excel or JSON, filtered by keyword or date, with repeat runs returning only new comments; paid per exported comment on Apify, with an Apify account required.

## OnlyFans

1. **OnlyFans Finder**
   - Link: [OnlyFans Finder](https://onlyfansfinder.co/)
   - Description: Search with advanced filtering and sorting.

2. **OnlyFam**
   - Link: [OnlyFam](https://onlyfam.com)
   - Description: OnlyFans search and creator finder.

3. **OnlyFinder**
   - Link: [OnlyFinder](https://onlyfinder.com/)
   - Description: OnlyFans account search engine.

4. **OnlySearch**
   - Link: [OnlySearch](https://onlysearch.co/)
   - Description: Find OnlyFans profiles by keyword.

5. **SóTugas**
   - Link: [SóTugas](https://sotugas.com/)
   - Description: Find OnlyFans accounts in Portugal.

6. **Fansmetrics**
   - Link: [Fansmetrics](https://fansmetrics.com/)
   - Description: Search across millions of OnlyFans accounts.

7. **Findr.fans**
   - Link: [Findr.fans](https://findr.fans/)
   - Description: OnlyFans search tool.

8. **Hubite**
   - Link: [Hubite](https://hubite.com/en/onlyfans-search/)
   - Description: Advanced OnlyFans search engine.

9. **SimilarFans**
   - Link: [SimilarFans](https://similarfans.com/)
   - Description: Find similar OnlyFans creators.

10. **Fansearch**
    - Link: [Fansearch](https://www.fansearch.com/)
    - Description: Search across millions of OnlyFans accounts.

11. **FullDP**
    - Link: [FullDP](https://fulldp.co/onlyfans-full-size-profile-picture/)
    - Description: Download full-size OnlyFans profile pictures.

12. **SecretFans**
    - Link: [SecretFans](https://secretfans.net/)
    - Description: Search engine for OnlyFans creators and profiles.

13. **GirlFindr**
    - Link: [GirlFindr](https://girlfindr.com/)
    - Description: Finder tool for OnlyFans creators.

14. **FreeFans.nl**
    - Link: [FreeFans.nl](https://freefans.nl/)
    - Description: Directory of OnlyFans creators, focused on the Netherlands.

15. **FreeFans.de**
    - Link: [FreeFans.de](https://freefans.de/)
    - Description: Directory of OnlyFans creators, focused on Germany.

16. **OnlyBritish**
    - Link: [OnlyBritish](https://onlybritish.uk/)
    - Description: Directory of OnlyFans creators from the United Kingdom.

17. **OnlySuomi**
    - Link: [OnlySuomi](https://onlysuomi.fi/)
    - Description: Directory of OnlyFans creators from Finland.

18. **OnlySeeka**
    - Link: [OnlySeeka](https://www.onlyseeka.com)
    - Description: Search OnlyFans creators by name, niche, price and location.

19. **VerifiedHer**
    - Link: [VerifiedHer](https://verifiedher.com/)
    - Description: Registry of creator pages that record whether a creator is a real person or an AI persona, with their official accounts and known impersonation patterns.

20. **OnlyRegistry**
    - Link: [OnlyRegistry](https://onlyregistry.com/)
    - Description: Check whether an OnlyFans username exists, and search creators by display name, niche, country and price.

## TikTok

1. **Mavekite**
   - Link: [Mavekite](https://mavekite.com/)
   - Description: Look up a TikTok profile by username.

2. **TikTok Hashtag Analysis**
   - Link: [TikTok Hashtag Analysis](https://github.com/bellingcat/tiktok-hashtag-analysis)
   - Description: Download posts and videos for a set of hashtags over a period of time.

3. **SSSTik**
   - Link: [SSSTik](https://ssstik.io/en-1)
   - Description: Download TikTok videos without the watermark.

4. **Exolyt**
   - Link: [Exolyt](https://exolyt.com/)
   - Description: TikTok analytics and insights.

5. **TikTok Timestamp**
   - Link: [TikTok Timestamp](https://bellingcat.github.io/tiktok-timestamp/)
   - Description: Bellingcat tool that extracts the exact upload time of a TikTok video from its link.

6. **TikTok-Api**
   - Link: [TikTok-Api](https://github.com/davidteather/TikTok-Api)
   - Description: Unofficial Python wrapper for collecting TikTok trending, user, hashtag and video data.

7. **Pyktok**
   - Link: [Pyktok](https://github.com/dfreelon/pyktok)
   - Description: Python module for collecting TikTok videos, metadata and comments, built for researchers.

## Bluesky

1. **Bluesky Search**
   - Link: [Bluesky Search](https://bsky.app/search)
   - Link: [Search operators guide](https://bsky.social/about/blog/05-31-2024-search)
   - Description: Bluesky's own search, with operators such as from:, mentions:, domain:, lang:, since: and until:.

2. **ClearSky**
   - Link: [ClearSky](https://clearsky.app/)
   - Description: See who an account has blocked, who blocks it, and the moderation lists it appears on.

3. **internect.info**
   - Link: [internect.info](https://internect.info/)
   - Description: Find technical information about a Bluesky account from its handle or DID.

4. **PDSls**
   - Link: [PDSls](https://pdsls.dev/)
   - Description: Browse the raw records in any account's AT Protocol repository, such as posts, likes, follows and blocks.

5. **Skythread**
   - Link: [Skythread](https://skythread.mackuba.eu/)
   - Description: Read a whole Bluesky thread as a nested tree.

6. **Firesky**
   - Link: [Firesky](https://firesky.tv/)
   - Description: Watch the live stream of all public Bluesky posts, with filters.

7. **Bluesky Network Analyser**
   - Link: [Bluesky Network Analyser](https://bsky-follow-finder.theo.io/)
   - Description: Enter a handle to see the accounts most followed by the people it follows.

## Mastodon and the Fediverse

1. **Masto**
   - Link: [Masto](https://github.com/C3n7ral051nt4g3ncy/Masto)
   - Description: Find Mastodon users by username across instances and collect details about their profiles.

2. **Instances.social**
   - Link: [Instances.social](https://instances.social/)
   - Description: Searchable list of Mastodon instances with user counts, uptime and rules.

3. **Followgraph for Mastodon**
   - Link: [Followgraph for Mastodon](https://followgraph.vercel.app/)
   - Description: Enter a handle to list the accounts followed by the people it follows.

4. **Tootfinder**
   - Link: [Tootfinder](https://www.tootfinder.ch/)
   - Description: Full-text search of public posts from Mastodon users who opted in.

## Twitch

1. **TwitchTracker**
   - Link: [TwitchTracker](https://twitchtracker.com/)
   - Description: Channel statistics and history: viewers, followers, streams and games.

2. **SullyGnome**
   - Link: [SullyGnome](https://sullygnome.com/)
   - Description: Detailed Twitch channel and game statistics over selectable periods.

3. **Streams Charts**
   - Link: [Streams Charts](https://streamscharts.com/)
   - Description: Streaming analytics across Twitch, YouTube Live, Kick and other platforms. Partly paid.

4. **Chat Logs**
   - Link: [Chat Logs](https://logs.ivr.fi/)
   - Description: Search a user's chat messages in a channel, for channels the service logs.

5. **TwitchDownloader**
   - Link: [TwitchDownloader](https://github.com/lay295/TwitchDownloader)
   - Description: Download Twitch VODs, clips and chat, and render chat into a video.

## VK

1. **VK People Search**
   - Link: [VK People Search](https://vk.com/people)
   - Description: VK's own people search, with filters such as location, age and education.

2. **VK Community Search**
   - Link: [VK Community Search](https://vk.com/communities)
   - Description: VK's own search for groups and public pages.

3. **VK.watch**
   - Link: [VK.watch](https://vk.watch/)
   - Description: Archive of VK profiles that can be searched by ID, username, location and other filters.

4. **220vk**
   - Link: [220vk](https://220vk.com/)
   - Description: Extra lookups for VK profiles, such as hidden friends. Interface in Russian.

5. **Photo-Map**
   - Link: [Photo-Map](https://photo-map.ru/)
   - Description: Search geotagged VK photos on a map. Interface in Russian.

## Steam

1. **SteamID I/O**
   - Link: [SteamID I/O](https://steamid.io/)
   - Description: Convert between Steam ID formats and look up the profile behind an ID or custom URL.

2. **SteamDB Calculator**
   - Link: [SteamDB Calculator](https://steamdb.info/calculator/)
   - Description: Shows a public Steam profile's games, playtime and estimated account value.

3. **SteamID Finder**
   - Link: [SteamID Finder](https://www.steamidfinder.com/)
   - Description: Find a Steam ID from a profile URL or name.

## Other

1. **Alfred OSINT**
   - Link: [Alfred OSINT](https://github.com/Alfredredbird/alfred)
   - Description: Open-source tool for discovering social media accounts.

2. **OFToolbox**
   - Link: [OFToolbox](https://oftoolbox.net)
   - Description: List of tools for creating, sharing and monetizing content on platforms such as OnlyFans.

3. **GraphIn**
   - Link: [GraphIn](https://osintverse.com/graphin)
   - Description: Browser-based link analysis. Map how accounts, emails, phone numbers and domains connect, and share the case map read-only.

4. **Jev Social**
   - Link: [Jev Social](https://github.com/socai-io/jev-social)
   - Description: Open-source research agent that searches Instagram, TikTok and LinkedIn in your local browser session and writes reports that cite the captured posts.

5. **wyper AI Fact-Check**
   - Link: [wyper AI Fact-Check](https://wyper.io/fact-check.html)
   - Description: AI-assisted check of an X post, claim, image or video that lists the sources it used and shows where its two models disagree. Web app and browser extension with a free tier.

6. **Open Measures**
   - Link: [Open Measures](https://public.openmeasures.io/)
   - Description: Search and chart keyword activity across fringe and alternative platforms such as Telegram, 4chan, Gab, Truth Social and Bluesky. Free public tool with a paid tier.

7. **ShareTrace**
   - Link: [ShareTrace](https://share.whopostedwhat.com/)
   - Description: Paste a share link from TikTok, Pinterest and other apps to see the account that generated it.

8. **4CAT**
   - Link: [4CAT](https://github.com/digitalmethodsinitiative/4cat)
   - Description: Capture and analysis toolkit from the Digital Methods Initiative for collecting and analyzing data from social platforms.

9. **Zeeschuimer**
   - Link: [Zeeschuimer](https://github.com/digitalmethodsinitiative/zeeschuimer)
   - Description: Browser extension that captures the posts you scroll past on platforms such as TikTok, Instagram, X and LinkedIn, for analysis in 4CAT.

10. **minet**
    - Link: [minet](https://github.com/medialab/minet)
    - Description: Command-line tool and Python library for collecting data from YouTube, X, Telegram, Instagram, TikTok and more.

11. **gallery-dl**
    - Link: [gallery-dl](https://github.com/mikf/gallery-dl)
    - Description: Download image galleries and collections from a long list of sites, including most social platforms.

12. **Social Blade**
    - Link: [Social Blade](https://socialblade.com/)
    - Description: Follower and view statistics over time for YouTube, Twitch, Instagram, X and other platforms.

13. **InVID-WeVerify**
    - Link: [InVID-WeVerify](https://www.invid-project.eu/tools-and-services/invid-verification-plugin/)
    - Description: Browser plugin for verifying videos and images from social media: keyframes, reverse image search, metadata and more.

14. **Gephi**
    - Link: [Gephi](https://gephi.org)
    - Description: Open-source network analysis and visualization, widely used to map follower and interaction graphs.

15. **Apify Store**
    - Link: [Apify Store](https://apify.com/store)
    - Description: Marketplace of ready-made scrapers for most social platforms. Pay per use, with a free tier.

## Further reading and resources

- [Awesome OSINT](https://github.com/jivoi/awesome-osint) – a broader curated list covering every OSINT discipline.
- [Bellingcat Online Investigation Toolkit](https://bellingcat.gitbook.io/toolkit) – tool write-ups with usage notes and limits.
- [otinstaller](https://github.com/OSINTVerseHQ/OTinstaller) – install and run the open-source tools in this list by name ([docs](https://osintverse.gitbook.io/otinstaller), [1.5-minute demo](https://youtu.be/_AfUGMFRaKA)).
- [OSINT learning path](https://osintverse.com/resources/course) – a step-by-step course from first search to a full case.
- [The Hub](https://hub.osintverse.com) – field notes and webinars on OSINT techniques.
- [OSINT Collective](https://osintverse.com/collective) – a monthly virtual meetup for investigators.
- [OSINTCon archive](https://osintverse.com/osintcon) – recorded talks from a past virtual OSINT conference.
- [OSINTOne API](https://osintverse.com/developers) – one key and one schema for many OSINT data providers, if you want to script lookups.

## FAQ

#### Is using OSINT illegal?

No. Collecting publicly available information is legal in most places, but using it for illegal purposes or with harmful intent is not. Check the laws in your jurisdiction and each platform's terms before you start.

#### Are these the only tools for social media OSINT?

No. There are many more; this list covers the ones we have found most useful. See [Further reading and resources](#further-reading-and-resources) for broader lists.

#### How do I install the command-line tools here?

Each GitHub project has its own install instructions. If you're on Linux, the tools marked with `ot install …` can be installed in one step with [otinstaller](#installing-the-command-line-tools).

#### Where can I find more tools for social media OSINT?

We keep adding tools to this repo. You can also suggest one by opening an issue or a pull request.

## Contributions

Contributions are always welcome! To suggest a tool, open a pull request or use the [Suggest a tool](https://github.com/OSINTVerseHQ/Social-Media-OSINT-Tools-Collection/issues/new/choose) issue form. To report a dead link or a tool that has shut down, use the same page.

When you add a tool:

- Put it at the end of the section it fits, in this format:

  ```markdown
  N. **Tool name**
     - Link: [Tool name](https://example.com)
     - Description: One plain sentence on what it does for an investigator.
  ```

- Send one tool per pull request, with one entry per tool.
- The tool must be reachable, working and useful for social media OSINT.
- Say in the description if it is paid or needs an account.
- If you build or work on the tool, say so in the pull request.

You can also reach us on any of the channels below.

- Email: [hi@osintverse.com](mailto:hi@osintverse.com)
- Website: [osintverse.com](https://osintverse.com)
- GitHub: [@OSINTVerseHQ](https://github.com/OSINTVerseHQ)
- X (Twitter): [@osintversehq](https://x.com/osintversehq)
- LinkedIn: [OSINTverse](https://www.linkedin.com/company/osintverse)
- YouTube: [@osintversehq](https://www.youtube.com/@osintversehq)
- Reddit: [r/OSINTVerse](https://www.reddit.com/r/OSINTVerse/)

## Authors

- [@OSINTVerseHQ](https://github.com/OSINTVerseHQ)
- [@dheerajydv19](https://github.com/dheerajydv19)
- [@swayamsopnic](https://twitter.com/Swayamsopnic16)

Developed with ❤️ in India 🇮🇳
