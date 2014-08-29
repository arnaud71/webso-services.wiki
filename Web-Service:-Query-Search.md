## Goal:

Get the result of a web search engine available as a RSS feed

Here is a list of currently supported Query Search provider:

* reedit
* faroo_news
* google_news
* delicious
* yahoo_news  
* bing_news
* google_blog

## Service

http://localhost/cgi-bin/webso-services/harvester/QUERYSEARCH/get_querysearch.pl?query=ipad&typeQuery=google_news&callback=bla

## Input:

* query*: query to search
* typeQuery*: type of the query see above for the full list
* callback: string to identy the callback for jsonp support

## Output:

```json
{
   "count" : 10,
   "res" : [
      {
         "link" : "http://www.cnn.com/2014/08/28/tech/mobile/apple-bigger-iphone-ipad/",
         "title" : "Is bigger really better for Apple? - CNN",
         "pubDate" : "Thu, 28 Aug 2014 15:15:42 GMT",
         "description" : "CNNIs bigger really better for Apple?CNNThe next iPad will be Apple&#39;s biggest ever, with a whopping 12.9-inch display screen, according to a report Tuesday from Bloomberg. That would be a huge leap from the current 9.7-inch iPad Air screen. And the report comes as Apple prepares to release ...Size Matters: 13-inch iPad &#39;Pro&#39; release date rumor reduxComputerworldWhat Will We Do With a 12.9-Inch iPad?MashableApple iPad Air 2, iPad Mini 3 release date in October as older models receive ...ChristianTodayInvestorplace.comall 551 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.npr.org/blogs/ed/2014/08/27/343549939/the-l-a-school-ipad-scandal-what-you-need-to-know",
         "title" : "The LA School iPad Scandal: What You Need To Know - NPR (blog)",
         "pubDate" : "Wed, 27 Aug 2014 07:35:07 GMT",
         "description" : "NPR (blog)The LA School iPad Scandal: What You Need To KnowNPR (blog)A massive expansion of classroom technology has come to a grinding halt in Los Angeles. The LA Unified School District had planned to buy some 700,000 iPads for its students and teachers. The Apple tablets would include learning software built by&nbsp;...Calls grow for wider inquiry into bidding on LA Unified iPad projectLos Angeles TimesLAUSD&#39;s iFailureLA WeeklyLos Angeles schools halt plan to give an iPad to every studentThe VergeCBS Local&nbsp;-Apple Insider&nbsp;-Mac Rumorsall 135 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.syracuse.com/news/index.ssf/2014/08/apple_announces_sept_9_event_will_the_company_unveil_new_iphone_ipad_or_iwatch.html",
         "title" : "Apple announces Sept. 9 event: Will the company unveil new iPhone, iPad or ... - The Post-Standard - syracuse.com",
         "pubDate" : "Thu, 28 Aug 2014 18:04:25 GMT",
         "description" : "The iPad GuideApple announces Sept. 9 event: Will the company unveil new iPhone, iPad or ...The Post-Standard - syracuse.comIn addition to the iPhone, many expect the company to announce their new wearable device, being called the iWatch. The new device would compliment the company&#39;s new HomeKit and HealthKit features. Apple also reportedly has a new iPad in the works,&nbsp;...It&#39;s on: Apple announces 9 September event for the iPad, iWatch and iPhone 6 ...PC ProApple (AAPL) Reportedly Preparing Larger iPad For Next YearTheStreet.comApple Confirms September 9th Media EventThe iPad Guideall 995 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.gamespot.com/articles/bioshock-hits-iphone-ipad-for-15-2k-says-its-a-tru/1100-6421965/",
         "title" : "BioShock Hits iPhone/iPad for $15; 2K Says It's a \"True AAA Gaming Experience\" - GameSpot",
         "pubDate" : "Thu, 28 Aug 2014 17:38:50 GMT",
         "description" : "BioShock Hits iPhone/iPad for $15; 2K Says It&#39;s a &quot;True AAA Gaming Experience&quot;GameSpotBioShock for iOS devices brings the &quot;full experience&quot; of the original game to mobile devices, and includes touch controls and Bluetooth game controller support. We got to try the game out last month with both control styles, and you can read our ..."
      },
      {
         "link" : "http://www.theepochtimes.com/n3/919977-ipad-air-2-ipad-mini-3-ipad-pro-12-9-inch-release-date-rumors-apple-producing-smaller-ipads-now-larger-ipad-in-q1-2015/",
         "title" : "iPad Air 2, iPad Mini 3, iPad Pro 12.9-Inch Release Date, Rumors: Apple ... - The Epoch Times",
         "pubDate" : "Fri, 29 Aug 2014 12:19:09 GMT",
         "description" : "KDramaStarsiPad Air 2, iPad Mini 3, iPad Pro 12.9-Inch Release Date, Rumors: Apple ...The Epoch TimesApple is producing the iPad Air 2 now, the iPad Mini soon, and should be starting on a 12.9-inch iPad next year. Bloomberg reports that Apple suppliers have started manufacturing an â€œupdated 9.7-inch screen iPad,â€ which should be the iPad Air 2.Samsung Galaxy Note 8 vs iPad Mini 2 Retina: Which Is The Better 8-inch Tablet ...KDramaStarsSamsung Galaxy Note 4 vs iPad Air â€“ Pricing, Features and SpecificationsThe Fuse JoplinSamsung Galaxy Note 10.1 vs. iPad 2 : Which one is your choice ?The Football Examinerall 609 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.macworld.com/article/2599988/lausd-ipad-cancellation-is-a-failure-of-vision-not-technology.html",
         "title" : "LA cancels iPads-in-the-schools program: a failure of vision, not technology - Macworld",
         "pubDate" : "Fri, 29 Aug 2014 11:00:30 GMT",
         "description" : "The Jewish Journal of Greater L.A.LA cancels iPads-in-the-schools program: a failure of vision, not technologyMacworldWhen Apple landed a $30 million iPad contract with the Los Angeles Unified School District (LAUSD) in 2013, it was heralded as a big win for the companyâ€”after all, LAUSD is the second-largest school district in the country. But the deal apparently ...Los Angeles School District Suspends Its IPad ProgramBusinessweek (blog)Are Supt. John Deasy&#39;s days numbered? They should be after cozy iPad dealLos Angeles Times5 Lessons drawn from the LAUSD iPad fiascoThe Jewish Journal of Greater L.A.89.3 KPCC (blog)&nbsp;-Reason (blog)&nbsp;-Winnetka Talkall 42 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.macrumors.com/2014/08/29/samsung-nyc-galaxy-tab-s-ipad-air-ad/",
         "title" : "Samsung Asks NYC Street-Goers to Compare Galaxy Tab S and iPad Air in New ... - Mac Rumors",
         "pubDate" : "Fri, 29 Aug 2014 09:49:31 GMT",
         "description" : "KDramaStarsSamsung Asks NYC Street-Goers to Compare Galaxy Tab S and iPad Air in New ...Mac RumorsThe host claims that the Galaxy Tab S has &quot;one million more pixels than the iPad Air&quot;, which is presented alongside small text on the bottom noting the 4,096,000 pixels of the Galaxy Tab S compared to the iPad&#39;s 3,145,728 pixels. The video ends with a ...â€œThinner, brighter, lighterâ€ â€“ Samsung attack ads on Apple continue with anti ...9 to 5 Mac (blog)all 104 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.zdnet.com/use-the-ipad-air-as-a-second-monitor-for-mac-and-windows-laptops-7000033053/",
         "title" : "Use the iPad Air as a second monitor for Mac and Windows laptops - ZDNet",
         "pubDate" : "Thu, 28 Aug 2014 10:57:06 GMT",
         "description" : "ZDNetUse the iPad Air as a second monitor for Mac and Windows laptopsZDNetAir Display is not cheap at $19.99 for the iPad ($9.99 for Android), but it&#39;s cheaper and easier than buying and carting an external monitor around. Once installed on the iPad, it prompts you to install the host app on the Mac you want to use it with ...Jumbo iPad rumours resurfaceThe Star OnlineAmazon Kindle Fire HDX 7 vs iPad Mini 2 vs Samsung Galaxy Grand Neo: An ...StreetWise Techall 11 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://appleinsider.com/articles/14/08/28/smash-hit-bioshock-comes-to-iphone-ipad-with-ios-specific-controls",
         "title" : "Smash hit 'BioShock' comes to iPhone, iPad with iOS-specific controls - Apple Insider",
         "pubDate" : "Thu, 28 Aug 2014 04:01:16 GMT",
         "description" : "BGRSmash hit &#39;BioShock&#39; comes to iPhone, iPad with iOS-specific controlsApple InsiderSmash hit &#39;BioShock&#39; comes to iPhone, iPad with iOS-specific controls. By AppleInsider Staff. After years of rumors and speculation, developer 2K Games on Wednesday released a universal iOS port of BioShock, finally bringing the critically acclaimed&nbsp;...9 awesome paid iPhone apps that are now free downloads (a huge $65 value!)BGRBioshock now available for the iPhone and iPadtuaw.comReplay 2: Stupeflix&#39;s redo of its video app for iOS is now playing on the iPadThe Next WebBusiness Insider&nbsp;-148Apps&nbsp;-Indianapolis Starall 141 news articles&nbsp;&raquo;"
      },
      {
         "link" : "http://www.syracuse.com/news/index.ssf/2014/08/apple_launching_larger_ipad.html",
         "title" : "New iPad XL: Is Apple planning 12.9-inch tablet in wake of larger iPhone? - The Post-Standard - syracuse.com (blog)",
         "pubDate" : "Wed, 27 Aug 2014 14:07:55 GMT",
         "description" : "New iPad XL: Is Apple planning 12.9-inch tablet in wake of larger iPhone?The Post-Standard - syracuse.com (blog)Word of the newer iPad model comes amid reports that Apple&#39;s new iPhone 6 will be released with a larger 5.5-inch display model, following the smartphone industry trend toward larger phone models, or &quot;phablets.&quot; The phone will also release in a 4.7 ..."
      }
   ]
} 

```


```
{
   "error" : "no query"
}
```