# API-Documentation-Research-Project
Final class project for INFO 4617
Micah S Crowe

This project aims to answer the question of how API documentation changes, the causes behind those changes, and what those changes mean for the APIs themselves.
I will answer this question through the use of static web scraping and API calls, including the CDX API from the Wayback Machine. 
The key stakeholder for this project will be Data Scientists, who rely on APIs and their documentation to conduct research. 
I am expecting to find big changes in documentation length after big internet events occur. I'm also expecting to see an increase in certain keywords after 2020.
I am curious about API documentation for a few major platforms, X, Reddit, and Meta's APIs will be my key focus. 

Data
-----
I am pulling the data for my first dataset from https://developers.facebook.com/documentation/development/graph-api/changelog.
This website contains all the information for the different changelogs within Meta's Graph API. I will be scraping the markdown versions of these changelogs which are hosted on the website.

Important information I will need from the changelog markdown files includes:
- Version and version timestamp
- Product to be changed (Graph API or Marketing API)
- The specific change mentioned within the changelog
- The section, subsection, and description of that change

I will be collecting changelogs from a sample of the API's avalible version history. 

A 20-row sample of the cleaned data is in [`sample_cleaned.csv`](sample_cleaned.csv).

SCHEMA FOR COLLECTED DATASET:

version: version of Graph API which the changelog is referencing  
product: which of Meta's various APIs is reciving the change  
release_data: the release date of the changelog's changes  
section: which section the change is targeting/fixing/changing  
subsection: a specification of section of what specifically is being changed  
body: a description of the change  
change_type: the type of change (removal, modification, restriction)  

Important notes about this dataset:

Due to the way I scraped the changelogs, the data within the product column turned out to be very inconsistent. Because of this I will not be able to use this column in my final visualizations.

Groups and subsections sometimes have various NULL values where my changelog parser was unable to pick one up. This is due to each changelog being written in a slightly, or very different way to another. 

The change_types column is not scraped, but created by me based off of keywords contained within the change body. Terms "removed, will not be continued" flag a change as a "removal". I created term lists for each kind of change I am defining. The results are not completely accurate. This is due to the different wording of each changelog as well as having a limited set of terms which I search for in the body. These term lists are not a "catch-all" and some change types will be miscategorized or not catagorized as a result. 

Methods
--------

My initial plan for this project was to track the histories of individual enpoints within the Graph API. After discovering that Meta doesnt provide this information themselves, I learned that I would have to build a baseline of every endpoint within the API, then manually input their live status for every single version of the API. This would be too difficult with the scope of this project and my rudimentary scraping skills, so I pivoted into just collecting changelog data itself. 

I used pandas Dataframes to collect and structure my data. I created a markdown parser which would go through each markdown file changelog, then pull out the relevent data I needed for my project, and store that data into different columns of a dataframe. I used regex and string finding methods to identiy common features across different changelogs, and stored those into the dataframe. For example, '##' within the changelog usually indicates the following text will be one of the products of the Graph API. 

After collecting data using keywords, I also wanted to include which type of change each change the parser captured. If a change was an endpoint depreication, I wanted that to be flagged as a 'removal' in the row of the change. To do this I built another function which parses through the description of a given change which is already stored in the database. While it is parsing the description, it checks for certain keywords ("no longer" indicated a removal), and flags each change with a corresponding title. These keyword lists can be found here:

```
removal_terms = [
    "no longer",
    "deprecat",       
    "discontinu",
    "remov",           
    "will fail",
    "ending its support",
    "be deleted",
] # Will flag a change as *removal*

restriction_terms = [
    "must",
    "will not be returned",
    "omitted",
    "limiting access",
    "revoked",
    "by default",
    "now only",
    "will receive an error",
    "app review",
    "advanced access",
    "standard access",
] # Will flag a change as *restriction*

addition_terms = [
    "released",
    "introduc",
    "added",
    "now supports",
    "now available",
    "new endpoint",
    "new feature",
] # Will flag a change as *addition*

modification_terms = [
    "changed",
    "changing",
    "renamed",
    "updated",
    "replaced",
    "will always use",
] # Will flag a change as *modification*
```


Findings
---------

My first visualization aims to answer my question of how the shape of Meta's changelogs changed over the different versions.

This visualization can be found at [`change_types_by_version.png`](change_types_by_version.png).

From this visualization, the most notible change over time is from version 3.0 onwards. Version 3.0 of Meta's Graph API was released during the time of the massive Meta scandal in 2018. And from version 3.0 and onwards a visible increase in the number of restrictions introduced in each API version is shown. 

The methods for collecting, cleaning, and visualizing this data call all be found at [`ChangelogDataProject.ipynb`](ChangelogDataProject.ipynb).

How to Reproduce
-----------------
