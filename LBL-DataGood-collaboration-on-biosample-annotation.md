* [DataGood homepage](https://datagood.berkeley.edu/)
  * esp. see spring 2022 external projects at https://datagood.berkeley.edu/projects
* [NMDC home page](https://microbiomedata.org/)
* [BBOP home page (Chris Mungal, PI)](http://www.berkeleybop.org/)

* Chris' [FAIRifying millions of genomics sample records](https://docs.google.com/document/d/1UHyKgQNDzBuZixbBDXxsjW9Rauc9_Ls0iUE85-6O9p0/edit?pli=1) draft whitepaper
* [DataGood's proposal](https://docs.google.com/document/d/1A2vlkD6fCwdKxh_XLidfzfIyVkoCoFoCIVoifJ2lwLY/edit)


## Mark's 2022-02-08 Memo 

The biosmaple annotation team from LBL, NMDC, and BBOP are really looking forward to working
with DataGood. 

The goal of this memo is to

-   establish communication and meeting platforms platform beyond email
-   clarify tasks and available resources
-   hand an input database off for DataGood to work with
-   get DataGood team members on one or more of the existing Biosample Annotation software repositories


### Communication and meetings

It may be difficult to find 60 minutes windows in which all interested parties can meet.

There is a standing Biosample Annotation meeting from 11 am to noon PT on thursdays at http://bit.ly/mpjzoom. We have set aside the last 30 minutes on 2022-02-09 as a time for the DataGood representatives to ask questions and respond to communications Mark (and others?) have sent this week. I am not assuming that anyone from DataGood will come to the full length of this meeting every week. Lets take an as-needed approach.

When DataGood representatives are invited, they are empowered to steer the conversation in a way that maximizes their understanding and comfort with the assigned/suggested tasks. Some helpful questions include

-   How high of a priority is that? If we work on that, which of the other things should we de-prioritize?

-   What has to be in place before we get to that step? Can you recommend tools or strategies for those prerequisites?

-   How will we know if we've been successful on that task?

Mark will be the primary contact person for the DataGood team and can be reached at MAM@lbl.gov. There are numerous other LBL/NMDC/BBOP people with good leadership, software engineering and biosciences capabilities, and we can look for ways to formalize those roles in future meetings.

Interested parties will be invited to the datagood channel on the [NMDC CommunitySlack](https://nmdccommunity.slack.com/join/invite/enQtMzA0MzU5Mjc1NzkwOS1iYmZjNDYyNWVlODk3NjAxZWVjZDUyNjUxYTAxODc2YmZjN2FjYjJmNzA1MmJiNmU2MjY3NzZhOTEwNDJhMjc2#/credentials).

DataGood representatives: please share the email addresses of anybody else from your team who should be added to that Slack channel.

Much of our communication will center around the GitHub issues.

We can also this Wiki to take collaborative notes and call outimportant web links including Google Docs. 

**I guess we should think about whether we want to have an official Shared Google Drive for this.**

### Goals, Tasks and Resources

**Goals:**

This _could_ evolve a little over time. DataGood team members should provide your perspectives on where you think you can succeed the most and where you might struggle. I think everybody at LBL wants something useful to come out of this, but we also want this to be fun and rewarding. We are available to help you succeed.

We already have code that converts the [INSDC](https://www.insdc.org/) [BioSample database](https://ftp.ncbi.nlm.nih.gov/biosample/), as managed by [NCBI](https://www.ncbi.nlm.nih.gov/biosample), from a nested XML format into tabular/relational [SQLite](https://www.sqlite.org/index.html) format, which is more suitable as an input into machine learning and which is easier for a broad range of users to query.

DataGood's can build upon that by identifying inconsistent, invalid, missing or dubious values in the SQLite database. These problematic values should be normalized, to drive more reliable or thorough search results and to increase the statistical power of comparisons. In general, DataGood should first develop tools for handling these problematic values one at a time, but also anticipate how the tools could be applied to an entire database column or table at a time.

**Gray zone alert**: One long term goal of this work is to improve predictive biology. If we now some attributes of a biosample, can we predict what microorganisms are in there? Or can we predict what useful biochemical pathways they might have? That work will draw upon natural language processing and machine learning, most of which will be implemented by LBL staff. But DataGod team members are welcome to experimetn some if the other tasks are going well.

Our [microbiomedata/sample-annotator](https://github.com/microbiomedata/sample-annotator) project is **already implemented around a software API**. If you would like to work on a **web API** with something like [FastAPI](https://fastapi.tiangolo.com/) after some
functionality has been added to [microbiomedata/sample-annotator](https://github.com/microbiomedata/sample-annotator), that's fine. I don't see how something like a Django site would be useful here, but I may be overlooking something. We should not have any dependency for hosting a site somewhere. Everything should easily run locally for anybody who has checked the repository out. Having said that, we can work together to make sure your accomplishments are credited and web-visible.

Providing tools that generate **summary statistics** about your findings is an important part of this collaboration. That could be implemented with command line tools that create TSV files or with a web API. There was some discussion of Jupyter notebooks last time we met. I have certainly used computational notebooks in the past, but I have come to find them potentially a distraction from developing tools. If you do choose to use Jupyter for some stages of your work, please be judicious and remember the deliverable of executable code in the [microbiomedata/sample-annotator](https://github.com/microbiomedata/sample-annotator). Specifically, it should be possible to invoke any work you do from the Makefile. I can help with that.

Useful summary statistics would include counts of categorical columns, including extracted units and ranges of continuous variables (maybe with histograms?) Are there any values that should be interpreted as N/A or "missing data"? Are there interactions between any of the columns, like if the air temperature is reported in degrees Celsius, is the geographical location more likely to be in Europe than in the US?

*Specific kinds of tasks:*

-   Repairing columns that except quantitative values by breaking them into two new columns: values and units. Our precedent is doing that kind of thing with [quantulum](https://pypi.org/project/quantulum3/). Representative columns: air_temp, salinity

-   Repairing columns that expect values from a controlled vocabulary

-   Extracting knowledge from text (which may be semi structured or totally free form). This will involve **very lightweight** natural language methods.

-   Checking columns against one another. Are the reported latitude and longitude congruent with the geographical place name?

General challenge: where should these repairs go? We haven't figured that out yet. Please brainstorm and keep standardized structures and standardized naming in mind. We would strongly prefer for repairs to **not** go back into the original tables like harmonized_wide.

How will you know what kind of value is expected in each column? You may have to consult a few different sources. In general, these columns are specified by the [Genomic Standards Consortium\'s Minimum Information about any (x) Sequence](https://gensc.org/mixs/) standard (MIxS). Possibly the best resources: the [MIxS6 Core-Final_clean](https://docs.google.com/spreadsheets/d/1QDeeUcDqXes69Y2RjU2aWgOpCVWo5OVsBX9MKmMqi_o/edit#gid=178015749) and [MIxS6 packages-Final_clean](https://docs.google.com/spreadsheets/d/1QDeeUcDqXes69Y2RjU2aWgOpCVWo5OVsBX9MKmMqi_o/edit#gid=750683809) tabs from MIxS 6 term updates Google Sheet. 

For example, the

-   [air_temp should take a value and a unit](https://docs.google.com/spreadsheets/d/1QDeeUcDqXes69Y2RjU2aWgOpCVWo5OVsBX9MKmMqi_o/edit#gid=750683809&range=38:38)

-   [rel_to_oxygen should take a categorical or enumerated value](https://docs.google.com/spreadsheets/d/1QDeeUcDqXes69Y2RjU2aWgOpCVWo5OVsBX9MKmMqi_o/edit#gid=178015749&range=33:33)

-   [env_broad_scale should include a term label and a term ID in square brackets](https://docs.google.com/spreadsheets/d/1QDeeUcDqXes69Y2RjU2aWgOpCVWo5OVsBX9MKmMqi_o/edit#gid=178015749&range=15:15), like urban biome \[ENVO:01000249\]. The values in the database may be just a label or just an ID. Or the label and ID may not match. Most of the values come from the Environment Ontology, which you can access through various browsers like [EBI's Ontology Lookup Service](https://www.ebi.ac.uk/ols/ontologies/envo/terms?iri=http://purl.obolibrary.org/obo/ENVO_01000249)

NCBI also has some cheat sheets:

-   [https://www.ncbi.nlm.nih.gov/biosample/docs/attributes/](https://www.ncbi.nlm.nih.gov/biosample/docs/attributes/)

-   [https://www.ncbi.nlm.nih.gov/biosample/docs/packages/](https://www.ncbi.nlm.nih.gov/biosample/docs/packages/)

-   [https://www.ncbi.nlm.nih.gov/biosample/docs/packages/MIMS.me.soil.5.0/](https://www.ncbi.nlm.nih.gov/biosample/docs/packages/MIMS.me.soil.5.0/)


### Database handoff:

-   we publish artifacts that are too large for GitHub on [NERSC's](https://www.nersc.gov/) portal. Our location is [https://portal.nersc.gov/project/m3513/biosample](https://portal.nersc.gov/project/m3513/biosample)

-   one codebase that generates artifacts that are shared there is [https://github.com/turbomam/biosample-basex](https://github.com/turbomam/biosample-basex)

It's possible the biosample-basex repo will be renamed or moved into a different GH organization at some point. 

Our full SQLite file is `biosample_basex.db.gz`, which is 7.3 GB compressed and roughly 80 GB uncompressed. I have also [made a one-time, manual subset of that database](https://github.com/turbomam/biosample-basex/issues/37), `biosample_basex_data_good_subset.db.zip`, which is 9.8 MB compressed and roughly 50 MB uncompressed. If you can manage working with the full database, that would be better. But that will require access to computers with adequate free disk space and adequate RAM. Most of us working on biosample annotation at LBL have MacBook Pros with 32 or 64 GB or RAM and solid state storage. I'm not sure how the full database would perform on computers with "lower" specs. It's almost certain that productive use of the full database will require creating new indices (which will further increase the disk footprint).

Speaking of indexing, we expect that you will have questions about the required technologies. Please ask! Mark should be able to respond in less that 24 hours. I develop in PyCharm. Let me know if you'd like to use something else. I might be able to find you contact people for VS Code, etc. I use DBeaver for interactive browsing of the SQLite database. The free/community version of those tools are fine.

Depending on whether you are using the full database or not, the most important tables for you to become familiar with are `harmonized_wide`/`harmonized_wide_sel_envs` and `non_attribute_metadata`/`non_attribute_metadata_sel_envs`. Those can be joined on the `raw_id` column. Mark will provide some more documentation soon.


## Software repositories and practices:

In general, your workflow should be contributing executable Python code to [microbiomedata/sample-annotator](https://github.com/microbiomedata/sample-annotator). It has some very good examples of software engineering (especially from Harshad and Chris) but some sloppiness has snuck in from me and others. We expect you to use the flooding workflow, and we will help you achieve that. Just ask!

-   Write an [issue](https://github.com/microbiomedata/sample-annotator/issues) like "isolate OBO term IDs from labels"

-   Create a branch named after your issue, like \"issue-45-id-isolation\". You can do that in [microbiomedata/sample-annotator](https://github.com/microbiomedata/sample-annotator) or in a fork if you prefer.

-   Use the git clone, fetch and branch commands as necessary to get your branch onto your local machine. You can use the git command line interface or a GUI.

-   Write a test to illustrate what should happen one you are successful writing code to solve the issue

-   Write code to solve the issue. Commit to your branch and push frequently. Create a pull request. It can be a draft PR is you like.

-   Run your test(s) frequently.

-   When you think you have solved the issue, make sure the PR is taken out of draft status and request a review. If in doubt, you can make Mark the reviewer.

-   If the PR is OK, the reviewer will merge it into the main branch, and all of us can start using it!

