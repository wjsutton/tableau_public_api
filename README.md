<h1 style="font-weight:normal">
  Tableau Public API Documentation
</h1>

[![Status](https://img.shields.io/badge/status-active-success.svg)]() [![GitHub Issues](https://img.shields.io/github/issues/wjsutton/tableau_public_api.svg)](https://github.com/wjsutton/tableau_public_api/issues) [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/wjsutton/tableau_public_api.svg)](https://github.com/wjsutton/tableau_public_api/pulls) [![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

This repo for documenting Tableau Public's API and details of its various API calls. 

[Twitter][Twitter] :speech_balloon:&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;[LinkedIn][LinkedIn] :necktie:&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;[GitHub :octocat:][GitHub]&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;[Website][Website] :link:

<!--
Quick Link 
-->

[Twitter]:https://twitter.com/WJSutton12
[LinkedIn]:https://www.linkedin.com/in/will-sutton-14711627/
[GitHub]:https://github.com/wjsutton
[Website]:https://wjsutton.github.io/

## :a: About

Tableau Public is the free version of Tableau's Desktop product, it allows for the creation and distribution of Tableau dashboards. The Tableau Public platform has an API for handling data relating to user profiles and workbooks (dashboards). This API can be accessed via a web browser or a programming language (R, Python, JavaScript).

Thanks to Jeffrey Shaffer's [blog post](https://www.dataplusscience.com/TableauPublicAPI.html) & Marc Reid's [blog post](https://datavis.blog/2019/05/13/tableau-public-api/) for sharing this information that acting as the starting point for this documentation.

<!-- API_STATUS_START -->
## 📊 API Status

Last checked: **2026-11-30 20:45 UTC**

| API Endpoint | Status | API Endpoint | Status |
|--------------|--------|--------------|--------|
| [Author Profile](#bust_in_silhouette-author-profile) | ✅ Operational | [Workbook Lineage](#books-workbook-lineage) | ✅ Operational |
| [Profile (Legacy)](#bust_in_silhouette-profile-legacy) | ✅ Operational | [Hall of Fame Visionaries](#notebook-hall-of-fame-visionaries) | ✅ Operational |
| [Profile Categories](#bust_in_silhouette-profile-categories) | ✅ Operational | [Tableau Visionaries](#notebook-tableau-visionaries) | ✅ Operational |
| [Workbooks](#books-workbooks) | ✅ Operational | [Tableau Ambassadors NA](#notebook-tableau-ambassadors-north-america) | ✅ Operational |
| [Followers](#busts_in_silhouette-followers) | ✅ Operational | [VOTD Dashboards](#chart_with_upwards_trend-votd-dashboards) | ✅ Operational |
| [Following](#busts_in_silhouette-following) | ✅ Operational | [Search Workbooks](#mag-search-workbooks) | ✅ Operational |
| [Favourites](#star-favourites) | ✅ Operational | [Search Authors](#mag-search-authors) | ✅ Operational |
| [Workbook Image](#books-workbook-image) | ✅ Operational | [Search Data Sources](#mag-search-data-sources) | ✅ Operational |
| [Workbook Thumbnail](#books-workbook-thumbnail) | ✅ Operational | [Search Result Counts](#mag-search-result-counts) | ✅ Operational |
| [Workbook Details](#books-workbook-details) | ✅ Operational | [Trending Vizzes](#fire-trending-vizzes) | ✅ Operational |
| [Workbook Contents](#books-workbook-contents) | ✅ Operational | [Author Profile Card](#bust_in_silhouette-author-profile-card) | ✅ Operational |
| [Related Workbooks](#books-related-workbooks) | ✅ Operational | [Download Workbook](#arrow_down-download-workbook) | ✅ Operational |

---
<!-- API_STATUS_END -->

## :gift: Project Walkthroughs
- [2019-03-10, Jeffrey Shaffer's Using the Tableau Public API in 3 Easy Steps](https://www.dataplusscience.com/TableauPublicAPI.html)
- [2019-05-13, Mark Reid's Tableau Public API blog post](https://datavis.blog/2019/05/13/tableau-public-api/)
- [2020-08-24, Will Sutton's Assembling a Gallery of Iron Viz Submissions](https://wjsutton.github.io/data-viz/2020/08/24/Ironviz-2020-Gallery.html)
- [2020-10-31, Annabelle Rincon's Landing Page for Tableau Public](https://rativiz.wordpress.com/2020/10/31/landing-page-for-tableau-public-and-monitoring/)
- [2021-01-21, Curtis Harris Sending Tableau VOTD as a Slack Message](https://notnullisland.com/sending-data-driven-slack-messages-with-tableaus-viz-of-the-day/)
- [2021-05-16, Priyanka Dobhal's Design Your Tableau Portfolio](https://priyankadobhal.medium.com/tableau-design-your-tableau-portfolio-371932a3087a)

## :raised_hands: Community Services
- [Ken Flerage’s Tableau Public Stats Service](https://www.flerlagetwins.com/2021/03/stats-service.html)
- [Josh Tapley’s Cerebro Project, an overview of all Tableau Public Users Stats](https://public.tableau.com/profile/josh.tapley#!/vizhome/TheCerebroProject/Overview)
- [Nir Smilga’s Tableau Public Explorer, an alternative view built from Josh Tapley’s Cerebro Project](https://public.tableau.com/profile/nir.smilga#!/vizhome/TableauPublicExplorer/TableauPublicExplorer)
- [Andre de Vries’ Web data connector for Tableau Public](https://www.theinformationlab.co.uk/2019/05/31/web-data-connector-for-tableau-public/)
- [Jessica Moon's 2022 Iron Viz Qualifier Entries](https://public.tableau.com/app/profile/jessica.moon/viz/IronVizQualifierEntries2022/IronVizQualifierEntries2022)
- [Jessica Moon's 2023 Iron Viz Qualifier Entries](https://public.tableau.com/app/profile/jessica.moon/viz/IronVizQualifierEntries2023/IronVizQualifierEntries2023)

## :floppy_disk: Data sets
- Tableau Public's Viz of the Day : [Google Sheets](https://docs.google.com/spreadsheets/d/10Pm_1wnlUBwpWmLomY7U-yhL0wgLBdiQyeaaF3sV_J0/edit?usp=sharing)

## :computer: Code Examples
- [Python/example_profile_call.py](Python/example_profile_call.py) - get a user's profile, websites and workbooks
- [Python/search_example.py](Python/search_example.py) - search for workbooks
- [Python/get_votd_data.py](Python/get_votd_data.py) - get every Viz of the Day
- [Python/get_featured_authors.py](Python/get_featured_authors.py) - get Tableau Visionaries, their workbooks and VOTDs
- [Python/build_profile_gallery.py](Python/build_profile_gallery.py) - build an HTML gallery page of a user's vizzes
- [Python/tableau_public_sign_in.py](Python/tableau_public_sign_in.py) - sign in and use the [signed-in API calls](#lock-signed-in-api-calls)
- [R/functions](R/functions) - R functions for profiles, workbooks, VOTDs, favourites and viz images

## :inbox_tray: Tableau Public API Calls 

### :bust_in_silhouette: Author Profile

**API call output**
<br>Retrieve a Tableau Public author's full profile as a JSON: profile counts (visible workbooks, followers, following), bio, organisation, pronouns, social/website links, and profile settings (e.g. freelance / "hire me"). In addition this newer call returns an `achievements` array covering the author's Tableau Public recognitions. This is intended as the replacement for the legacy [Profile](#bust_in_silhouette-profile-legacy) call.

The `achievements` array contains one entry per achievement type, each with an `achievementType`, a `total`, and either a `years` array or a `workbooks` array:
<br>- `VOTD` — Viz of the Day wins, as `workbooks` of `{ votdDateEpochMillis, workbookRepoUrl }`
<br>- `VISIONARY` — `years` recognised as a Tableau Visionary
<br>- `AMBASSADOR` — `years` recognised as a Tableau Ambassador
<br>- `IRON_VIZ_WINNER` — Iron Viz championship wins, as `workbooks` of `{ year, workbookRepoUrl }`
<br>- `IRON_VIZ_FINALIST` — Iron Viz finals appearances, as `workbooks` of `{ year, workbookRepoUrl }`

**API call format**
<br>https://public.tableau.com/public/apis/bff/v1/author-profile/ + **Tableau Public Username**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v1/author-profile/wjsutton](https://public.tableau.com/public/apis/bff/v1/author-profile/wjsutton)

### :bust_in_silhouette: Profile (Legacy)

> **Legacy:** superseded by [Author Profile](#bust_in_silhouette-author-profile). Still functional but expected to be deactivated by Tableau Public in the future.

**API call output**
<br>Retrieve basic counts of workbooks, followers, following, favourites, details of websites, whether they have the "hire me" button on their profile (freelance), social media links, bio and banner details associated to a Tableau Public username. Returned as a JSON.

Note workbooks are no longer included in this call, use [Workbooks](#books-workbooks) instead.

**API call format**
<br>https://public.tableau.com/profile/api/ + **Tableau Public Username** 

**Example API call**
<br>[https://public.tableau.com/profile/api/wjsutton](https://public.tableau.com/profile/api/wjsutton)

Note a basic user profile description query is available via:
<br>[https://public.tableau.com/public/apis/authors?profileName=wjsutton](https://public.tableau.com/public/apis/authors?profileName=wjsutton)

### :bust_in_silhouette: Profile Categories
*Discovered by Jacob Rothemund*

**API call output**
<br>Retrieve details of a user's workbook categories. This includes the category names, the workbooks contained within the categories, with basic details about the workbooks with views and favourites. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v2/author/ + **Tableau Public Username** + /categories?startIndex=0&pageSize=500

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v2/author/jacob.rothemund/categories?startIndex=0&pageSize=500](https://public.tableau.com/public/apis/bff/v2/author/jacob.rothemund/categories?startIndex=0&pageSize=500)

Note that the next 500 categories can be retrieved by changing the startIndex section to `startIndex=1`. 

### :books: Workbooks

**API call output**
<br>Retrieves details of the last 50 workbooks associated to a Tableau Public username. Returned as a JSON.

Note that the next 50 workbooks can be retrieved by changing the start section to `start=50` or `start=100`, `start=150`, etc. 

In Feb 2023 a visibility parameter has been added,'&visibility=NON_HIDDEN' which will only allow the API to reach visible workbooks on a user's profile. 


**API call format**
<br>First 50 workbooks: https://public.tableau.com/public/apis/workbooks?profileName= + **Tableau Public Username** + &start=0&count=50&visibility=NON_HIDDEN
<br><br>Next 50 workbooks: https://public.tableau.com/public/apis/workbooks?profileName= + **Tableau Public Username** + &start=50&count=50&visibility=NON_HIDDEN

**Example API call**
<br>[https://public.tableau.com/public/apis/workbooks?profileName=wjsutton&start=0&count=50&visibility=NON_HIDDEN](https://public.tableau.com/public/apis/workbooks?profileName=wjsutton&start=0&count=50&visibility=NON_HIDDEN)

### :books: Author Workbook Cards

**API call output**
<br>Returns a summary of each visible workbook on a user's profile: title, description, default view, view count, favourites and reactions. `next` is -1 on the last page. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v1/authors/ + **Tableau Public Username** + /visible-workbooks?start= + **Start at Viz Number** + &count= + **Number of Results**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v1/authors/wjsutton/visible-workbooks?start=0&count=12](https://public.tableau.com/public/apis/bff/v1/authors/wjsutton/visible-workbooks?start=0&count=12)

### :busts_in_silhouette: Followers

**API call output**
<br>Retrieves a list of followers for a Tableau Public User, returns usernames, user metadata, details of their latest workbook. Note that the count of accounts appears to be now limited to 24 per call, i.e. `count=24` will return up to 24 accounts, `count=24&index=24` will return the next 24 accounts.

**API call format**
<br>Get 24 followers: https://public.tableau.com/profile/api/followers/ + **Tableau Public Username** + ?count=24&index=0
<br>Get next 24 followers: https://public.tableau.com/profile/api/followers/ + **Tableau Public Username** + ?count=24&index=24

**Example API call**
<br>[https://public.tableau.com/profile/api/followers/wjsutton?count=24&index=0](https://public.tableau.com/profile/api/followers/wjsutton?count=24&index=0)


### :busts_in_silhouette: Following

**API call output**
<br>Retrieves a list of accounts being followed by a Tableau Public User, returns usernames, user metadata, details of their latest workbook. Note that the count of accounts appears to be now limited to 24 per call, i.e. `count=24` will return up to 24 accounts, `count=24&index=24` will return the next 24 accounts.

**API call format**
<br>Get 24 following: https://public.tableau.com/profile/api/following/ + **Tableau Public Username** + ?count=24&index=0
<br>Get next 24 following: https://public.tableau.com/profile/api/following/ + **Tableau Public Username** + ?count=24&index=24

**Example API call**
<br>[https://public.tableau.com/profile/api/following/wjsutton?count=24&index=0](https://public.tableau.com/profile/api/following/wjsutton?count=24&index=0)


### :busts_in_silhouette: Follower and Following Cards

**API call output**
<br>Returns profile cards for a user's followers, or the accounts they follow: name, title, location, avatar, follower and workbook counts, and achievements. Includes the `total` number of accounts, and `next` is -1 on the last page. Returned as a JSON.

**API call format**
<br>Followers: https://public.tableau.com/public/apis/bff/authors/ + **Tableau Public Username** + /follower-preview-cards + ?startIndex= + **Start Index** + &limit= + **Number of Results**
<br>Following: https://public.tableau.com/public/apis/bff/authors/ + **Tableau Public Username** + /followee-preview-cards + ?startIndex= + **Start Index** + &limit= + **Number of Results**

**Example API call**
<br>Followers: [https://public.tableau.com/public/apis/bff/authors/wjsutton/follower-preview-cards?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/authors/wjsutton/follower-preview-cards?startIndex=0&limit=12)
<br>Following: [https://public.tableau.com/public/apis/bff/authors/wjsutton/followee-preview-cards?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/authors/wjsutton/followee-preview-cards?startIndex=0&limit=12)

### :star: Favourites

**API call output**
<br>Returns a list of workbookRepoUrls favourited by a Tableau Public User, in JSON format.

**API call format**
<br>https://public.tableau.com/profile/api/favorite/ + **Tableau Public Username** + /workbook?

**Example API call**
<br>[https://public.tableau.com/profile/api/favorite/wjsutton/workbook?](https://public.tableau.com/profile/api/favorite/wjsutton/workbook?)


### :star: Favourite Workbook Cards

**API call output**
<br>Returns details of the workbooks a user has favourited (titles, authors, view counts, favourites and reactions), without needing a [Workbook Details](#books-workbook-details) call for each of their [Favourites](#star-favourites). Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/authors/ + **Tableau Public Username** + /favorited-workbooks + ?startIndex= + **Start Index** + &limit= + **Number of Results**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/authors/wjsutton/favorited-workbooks?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/authors/wjsutton/favorited-workbooks?startIndex=0&limit=12)

### :books: Workbook Image

**API call output**
<br>Returns a screenshot image of the entire dashboard.

**UPDATE**
<br>Thanks to [Kelly Gilbert](https://twitter.com/kelly_gilbert/status/1481495266448527363?s=20) there is a more reliable API call for a fullscreen image.
<br>"https://public.tableau.com/views/WORKBOOKNAME/VIEWNAME.png?%3Adisplay_static_image=y&:showVizHome=n"

**API call format**
<br>https://public.tableau.com/views/+ **Workbook Repo Url** + / + **Default View Name (Excluding spaces & fullstops)** + .png?%3Adisplay_static_image=y&:showVizHome=n
<br>OLD Version: https://public.tableau.com/static/images/ + **First 2 Letters of Workbook Repo Url** + / + **Workbook Repo Url** + / + **Default View Name (Excluding spaces & fullstops)** + /1.png

**Example API call**
<br>[https://public.tableau.com/views/RunningforOlympicGold/RunningforOlympicGold.png?%3Adisplay_static_image=y&:showVizHome=n](https://public.tableau.com/views/RunningforOlympicGold/RunningforOlympicGold.png?%3Adisplay_static_image=y&:showVizHome=n)
<br>OLD Version:[https://public.tableau.com/static/images/Ru/RunningforOlympicGold/RunningforOlympicGold/1.png](https://public.tableau.com/static/images/Ru/RunningforOlympicGold/RunningforOlympicGold/1.png)


### :books: Workbook Thumbnail

**API call output**
<br>Returns a thumbnail-sized image, typically found on a Tableau Public author's page. Note there are two different calls to produce a thumbnail image.

**API call format**
<br>https://public.tableau.com/thumb/views/ + **Workbook Repo Url** + / + **Default View Name (Excluding spaces & fullstops)** 
<br>Alternative Call: <br>https://public.tableau.com/static/images/ + **First 2 Letters of Workbook Repo Url** + / + **Workbook Repo Url** + / + **Default View Name (Excluding spaces & fullstops)** + /4_3.png

**Example API call**
<br>[https://public.tableau.com/thumb/views/RunningforOlympicGold/RunningforOlympicGold](https://public.tableau.com/thumb/views/RunningforOlympicGold/RunningforOlympicGold)
<br>Alternative Call: [https://public.tableau.com/static/images/Ru/RunningforOlympicGold/RunningforOlympicGold/4_3.png](https://public.tableau.com/static/images/Ru/RunningforOlympicGold/RunningforOlympicGold/4_3.png)

### :books: Workbook Details

**API call output**
<br>Returns a details of a single workbook based on WorkbookRepoUrl, used in the favourites section of the Tableau Public profile to look up details of a workbook e.g. views, titles, etc.

**API call format**
<br>https://public.tableau.com/profile/api/single_workbook/ + **Workbook Repo Url** + ?

**Example API call**
<br>[https://public.tableau.com/profile/api/single_workbook/RunningforOlympicGold?](https://public.tableau.com/profile/api/single_workbook/RunningforOlympicGold?)


### :books: Workbook Contents

**API call output**
<br>Returns details of a single workbook based on WorkbookRepoUrl, returns some metadata about the workbook (author, titles) and all visible sheets/dashboards/stories packaged with the workbook as found under the "Metadata" section when viewing a viz on Tableau Public. These are found under the `viewInfos` section, they list out a sheetRepoUrlwe can be modified to produce a URL to that sheet/dashboard/story, e.g. 
<br>sheetRepoUrl: VizConnect-SmallDesignChoicesThatMakeaBigDifference/sheets/IncreasingWhiteSpace-Borders
<br>URL: [https://public.tableau.com/profile/simon.beaumont#!/vizhome/VizConnect-SmallDesignChoicesThatMakeaBigDifference/IncreasingWhiteSpace-Borders](https://public.tableau.com/profile/simon.beaumont#!/vizhome/VizConnect-SmallDesignChoicesThatMakeaBigDifference/IncreasingWhiteSpace-Borders)

**API call format**
<br>https://public.tableau.com/profile/api/workbook/ + **Workbook Repo Url** + ?

**Example API call**
<br>[https://public.tableau.com/profile/api/workbook/VizConnect-SmallDesignChoicesThatMakeaBigDifference?](https://public.tableau.com/profile/api/workbook/VizConnect-SmallDesignChoicesThatMakeaBigDifference?)

### :books: Workbook Card

**API call output**
<br>Returns a short summary of a single workbook: title, author, default view, view count, favourites and reactions. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/v1/vizcards/ + **Workbook Repo Url**

**Example API call**
<br>[https://public.tableau.com/public/apis/v1/vizcards/RunningforOlympicGold](https://public.tableau.com/public/apis/v1/vizcards/RunningforOlympicGold)

### :books: Related Workbooks
*Discovered by Chris Meardon*

**API call output**
<br>Returns a list of workbooks (max 12) related to a queried workbook.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v3/workbooks/ + **Workbook Repo Url** + /recommended-workbooks?count= + **n**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v3/workbooks/RunningforOlympicGold/recommended-workbooks?count=12](https://public.tableau.com/public/apis/bff/v3/workbooks/RunningforOlympicGold/recommended-workbooks?count=12)

### :books: Workbook Lineage

**API call output**
<br>If a workbook was downloaded and republished from someone else's viz, returns the workbook it was based on and the original author, shown as "Based on..." in the viz details. Each item has an `author`, a `workbook` and whether they still exist (`authorState`, `workbookState`). Returns an empty list for original workbooks.

**API call format**
<br>https://public.tableau.com/public/apis/workbook/ + **Workbook Repo Url** + /lineage

**Example API call**
<br>[https://public.tableau.com/public/apis/workbook/CurriculumVitae-Resume/lineage](https://public.tableau.com/public/apis/workbook/CurriculumVitae-Resume/lineage)

### :floppy_disk: Author Data Sources

**API call output**
<br>Returns the data sources published on a user's profile, with description, tags and the number of workbooks using each one. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/authors/ + **Tableau Public Username** + /datasources + ?startIndex= + **Start Index** + &limit= + **Number of Results**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/authors/tableau.for.marketing/datasources?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/authors/tableau.for.marketing/datasources?startIndex=0&limit=12)

### :floppy_disk: Data Source Workbooks

**API call output**
<br>Returns the workbooks connected to a published data source. The data source `id` is returned by [Author Data Sources](#floppy_disk-author-data-sources) and [Search Data Sources](#mag-search-data-sources). `next` is -1 on the last page. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/datasources/ + **Data Source Id** + /connected-workbooks + ?startIndex= + **Start Index** + &limit= + **Number of Results**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/datasources/13c7f8d3-9685-44e9-99dc-b39e9b7381d9/connected-workbooks?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/datasources/13c7f8d3-9685-44e9-99dc-b39e9b7381d9/connected-workbooks?startIndex=0&limit=12)

### :floppy_disk: Sample Data Sources

**API call output**
<br>Returns the sample data sources offered by Tableau Public, such as Superstore, with descriptions and tags. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/sample-datasources

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/sample-datasources](https://public.tableau.com/public/apis/bff/sample-datasources)

### :notebook: Hall of Fame Visionaries

**API call output**
<br>Returns a list of Tableau Hall of Fame Visionaries with their profile information as JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/discover/v3/authors/hall-of-fame-visionaries?startIndex= + **Start Index** + &limit= + **Number of Results** (max 12)

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/discover/v3/authors/hall-of-fame-visionaries?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/discover/v3/authors/hall-of-fame-visionaries?startIndex=0&limit=12)

### :notebook: Tableau Visionaries

**API call output**
<br>Returns a list of Tableau Visionaries with their profile information as JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/discover/v3/authors/tableau-visionaries?startIndex= + **Start Index** + &limit= + **Number of Results** (max 12)

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/discover/v3/authors/tableau-visionaries?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/discover/v3/authors/tableau-visionaries?startIndex=0&limit=12)

### :notebook: Tableau Ambassadors (North America)

**API call output**
<br>Returns a list of Tableau Ambassadors in North America with their profile information as JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/discover/v1/author_channels/tableau-ambassadors-north-america

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/discover/v1/author_channels/tableau-ambassadors-north-america](https://public.tableau.com/public/apis/bff/discover/v1/author_channels/tableau-ambassadors-north-america)


### :chart_with_upwards_trend: VOTD Dashboards


**API call output**
<br>Returns a list of the most recent VOTD winners from the page [https://public.tableau.com/app/discover/viz-of-the-day](https://public.tableau.com/app/discover/viz-of-the-day)

**API call format**
<br>https://public.tableau.com/public/apis/bff/discover/v2/vizzes/viz-of-the-day?startIndex= + **Start Index** + &limit= + **Number of VOTDs** (1 or 12)
<br>
<i>Note to get all VOTDs you will need to iterate through startIndex, increasing by 12 until the `next` value returned is -1.</i>

**Example API call**
<br>Get last 12 VOTDs: [https://public.tableau.com/public/apis/bff/discover/v2/vizzes/viz-of-the-day?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/discover/v2/vizzes/viz-of-the-day?startIndex=0&limit=12)
<br>Get next 12 VOTDs: [https://public.tableau.com/public/apis/bff/discover/v2/vizzes/viz-of-the-day?startIndex=12&limit=12](https://public.tableau.com/public/apis/bff/discover/v2/vizzes/viz-of-the-day?startIndex=12&limit=12)

### :notebook: Featured Channels

**API call output**
<br>Returns the author and viz channels featured on the Discover page, each with a `channelId`, name and description. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/discover/v2/featured_channels

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/discover/v2/featured_channels](https://public.tableau.com/public/apis/bff/discover/v2/featured_channels)

### :notebook: Channel Vizzes

**API call output**
<br>Returns the vizzes in a viz channel, in the same format as [VOTD Dashboards](#chart_with_upwards_trend-votd-dashboards). Get the **Channel Id** from the `vizChannels` list in [Featured Channels](#notebook-featured-channels). Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/discover/v2/vizzes/ + **Channel Id** + ?startIndex= + **Start Index** + &limit= + **Number of Results**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/discover/v2/vizzes/learning-tableau?startIndex=0&limit=12](https://public.tableau.com/public/apis/bff/discover/v2/vizzes/learning-tableau?startIndex=0&limit=12)

### :mag: Search Workbooks

**API call output**
<br>Returns a list of the top workbook search results for a given query.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v2/search/query-workbooks?count= + **Number of Results** + &query= + **Search Term** + &start= + **Start at Viz Number**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v2/search/query-workbooks?count=20&query=maps&start=0](https://public.tableau.com/public/apis/bff/v2/search/query-workbooks?count=20&query=maps&start=0)

### :mag: Search Authors

**API call output**
<br>Returns a list of the top author search results for a given query.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v3/search/query-authors?count= + **Number of Results** + &query= + **Search Term** + &start= + **Start at Author Number**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v3/search/query-authors?count=20&query=maps&start=0](https://public.tableau.com/public/apis/bff/v3/search/query-authors?count=20&query=maps&start=0)

### :mag: Search Data Sources

**API call output**
<br>Returns a list of the top published data source search results for a given query, including how many workbooks use each data source.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v1/search/query-datasources?count= + **Number of Results** + &query= + **Search Term** + &start= + **Start at Data Source Number** + &type=data-sources

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v1/search/query-datasources?count=20&query=superstore&start=0&type=data-sources](https://public.tableau.com/public/apis/bff/v1/search/query-datasources?count=20&query=superstore&start=0&type=data-sources)

### :mag: Search Result Counts

**API call output**
<br>Returns the number of vizzes, authors and data sources found for a given query.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v1/search/facets?query= + **Search Term**

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v1/search/facets?query=pokemon](https://public.tableau.com/public/apis/bff/v1/search/facets?query=pokemon)

### :fire: Trending Vizzes

**API call output**
<br>Returns a list of the vizzes currently trending on Tableau Public, with view counts, favourites and reactions. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/v1/trending

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/v1/trending](https://public.tableau.com/public/apis/bff/v1/trending)

### :bust_in_silhouette: Author Profile Card

**API call output**
<br>A shorter version of [Author Profile](#bust_in_silhouette-author-profile), used for profile preview cards: name, title, location, avatar, banner, follower and workbook counts, and achievements. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/public/apis/bff/author/ + **Tableau Public Username** + /previewcard

**Example API call**
<br>[https://public.tableau.com/public/apis/bff/author/wjsutton/previewcard](https://public.tableau.com/public/apis/bff/author/wjsutton/previewcard)

### :arrow_down: Download Workbook

**API call output**
<br>Downloads a given workbook (.twbx file) to your Downloads folder, or default download location.

**API call format**
<br>https://public.tableau.com/workbooks/ + **WorkbookName** + .twb

**Example API call**
<br>[https://public.tableau.com/workbooks/SuperMartSalesOverview.twb](https://public.tableau.com/workbooks/SuperMartSalesOverview.twb)

## :lock: Signed-in API Calls

These API calls need you to be signed in to Tableau Public, and only return data for your own account.

### :key: Signing In

**How to sign in**
<br>Tableau Public doesn't have API keys or tokens, so you sign in through a browser. [Python/tableau_public_sign_in.py](Python/tableau_public_sign_in.py) opens a Chrome window for you to sign in, then makes the API calls from that browser. You only need to sign in once, the session is saved in `~/.tableau-public-python` (delete this folder to sign out).

**Setup**
```
pip install playwright
python Python/tableau_public_sign_in.py
```

**Python example**
```python
from tableau_public_sign_in import tableau_public_session, call_api

with tableau_public_session() as page:
    status, author = call_api(page, '/profile/api/auth/author')
    print('Signed in as', author['profileName'])
```

### :bust_in_silhouette: Signed-in Author

**API call output**
<br>Retrieve the profile of the signed-in user, including workbook count, storage used and storage limit. Returned as a JSON.

**API call format**
<br>https://public.tableau.com/profile/api/auth/author

**Python example**
```python
with tableau_public_session() as page:
    status, author = call_api(page, '/profile/api/auth/author')
    print(author['totalWorkbookCount'], 'workbooks,', round(author['usedStorage'] / 1e9, 2), 'GB used')
```

### :see_no_evil: Hidden Workbooks

**API call output**
<br>Retrieves details of your hidden workbooks, 50 at a time. Returned as a JSON in the same format as [Workbooks](#books-workbooks).

**API call format**
<br>https://public.tableau.com/public/apis/workbooks?profileName= + **Your Tableau Public Username** + &start=0&count=50&visibility=HIDDEN

**Example API call** (when signed in)
<br>[https://public.tableau.com/public/apis/workbooks?profileName=wjsutton&start=0&count=50&visibility=HIDDEN](https://public.tableau.com/public/apis/workbooks?profileName=wjsutton&start=0&count=50&visibility=HIDDEN)

**Python example**
```python
with tableau_public_session() as page:
    status, hidden = call_api(page, '/public/apis/workbooks?profileName=wjsutton&start=0&count=50&visibility=HIDDEN')
    for workbook in hidden['contents']:
        print(workbook['title'], workbook['workbookRepoUrl'])
```

### :arrows_counterclockwise: Request Extract Refresh

**API call output**
<br>Requests a data refresh for one of your workbooks, the same as the "Request Update" button on a viz. This works for data sources Tableau Public can connect to, e.g. Google Sheets, not local files.

Check `isServerRefreshable` in the `extractInfo` of [Workbook Details](#books-workbook-details) to see if a workbook can be refreshed, and `refreshEnqueued` to see if a refresh has been requested.

**API call format**
<br>POST https://public.tableau.com/profile/api/workbook/request_extract_refresh
<br>with the **Workbook Repo Url** in quotes as the body, e.g. `"BeanzMeanzHeinz"`

**Python example**
```python
import json

with tableau_public_session() as page:
    status, data = call_api(page, '/profile/api/workbook/request_extract_refresh', 'POST', json.dumps('BeanzMeanzHeinz'))
    print(status)  # 200 = refresh requested
```

## :file_cabinet: Archive - Deprecated APIs

The following APIs no longer function but are kept for historical reference.

### :chart_with_upwards_trend: Historical VOTD Dashboards

**Historical API call output | DOES NOT WORK ANYMORE**
<br><br>Returns a list of the most recent VOTD winners from the page:
<br>[https://public.tableau.com/en-us/gallery/?tab=viz-of-the-day&type=viz-of-the-day](https://public.tableau.com/en-us/gallery/?tab=viz-of-the-day&type=viz-of-the-day)
<br><br>In addition there is a list of featured vizzes on the page
<br>[https://public.tableau.com/en-us/gallery/?tab=featured&type=featured](https://public.tableau.com/en-us/gallery/?tab=featured&type=featured)

**Historical API call format | DOES NOT WORK ANYMORE**
<br>https://public.tableau.com/api/gallery?page=0&count= + **Number of VOTDs** + &galleryType=viz-of-the-day&language=en-us
<br>
<br>For featured vizzes:
<br>https://public.tableau.com/api/gallery?page=0&count= + **Number of Vizzes** + &galleryType=featured&language=en-us

**Historical Example API call | DOES NOT WORK ANYMORE**
<br>Get last 100 VOTDs: [https://public.tableau.com/api/gallery?page=0&count=100&galleryType=viz-of-the-day&language=en-us
](https://public.tableau.com/api/gallery?page=0&count=100&galleryType=viz-of-the-day&language=en-us
)
<br>Get last 100 featured vizzes: [https://public.tableau.com/api/gallery?page=0&count=100&galleryType=featured&language=en-us
](https://public.tableau.com/api/gallery?page=0&count=100&galleryType=featured&language=en-us
)

**:floppy_disk: Dataset | NO LONGER UPDATED DUE API CHANGE**
<br>Tableau Public's Viz of the Day : [Google Sheets](https://docs.google.com/spreadsheets/d/10Pm_1wnlUBwpWmLomY7U-yhL0wgLBdiQyeaaF3sV_J0/edit?usp=sharing)

### :books: Shared Workbooks
*Discovered by a "friend of the repo"*

**API call output**
<br>Returns source workbook details for a shared workbook url.

**API call format**
<br>https://public.tableau.com/profile/api/workbook/shared/ + **Share_id**

**Example API call**
<br>[https://public.tableau.com/profile/api/workbook/shared/3QJBD7FYC](https://public.tableau.com/profile/api/workbook/shared/3QJBD7FYC)
