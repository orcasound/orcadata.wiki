# Welcome to the orcadata wiki!

This is a place to share and collaborate, especially regarding bioacoustic analysis of real-time and archived audio data related to the [Orcasound open source project](http://www.orcasound.net/support/#hack). Here you can learn more about Orcasound: machine learning resources related to orcas ([training sets](https://github.com/orcasound/orcadata/wiki/Orca-training-data) | [test sets](https://github.com/orcasound/orcadata/wiki/Orca-test-data)) and [access to Orcasound data](https://github.com/orcasound/orcadata/wiki/Data-access-via-AWS-CLI) -- both archived training and testing data, and real-time audio streams. You may also be interested in the synopses of projects that leverage these open data at [ai4orcas.net](https://ai4orcas.net).

## Data Resources
* Shared [Google sheet of Orcasound bioacoustic bouts with prioritized annotation candidates](https://docs.google.com/spreadsheets/d/1Js1CgbmK0Vbe3m0DfiFim1BE4lXMzC75S7GN-7QEE7Y/edit#gid=0)
* Most labeled data are located within the Orcasound Acoustic Sandbox bucket on AWS S3. To see how to access those resources via AWS CLI, check [this page](https://github.com/orcasound/orcadata/wiki/Data-access-via-AWS-CLI).
* To learn about _**training data**_ for killer whales, check out the [Orca training data](https://github.com/orcasound/orcadata/wiki/Orca-training-data).
* To access about _**testing data**_ for killer whales, check out the [Orca testing data](https://github.com/orcasound/orcadata/wiki/Orca-test-data).

## Most-recent progress (within the last year)
**2023**
* Feb: John Ford contributes historic recordings of SRKWs from a 1997 event in Dyes Inlet to the Orcasound open data repository. The recording was acquired by the [Center for Whale Research](https://www.whaleresearch.com/), a member of [Orcasound](https://orcasound.net/join), and is being shared with permission from their Research Director, Dr. Michael Weiss. Ben Hendricks and Jono Mendez request feedback on a prototyped bioacoustic dashboard developed in collaboration with the BC Hydrophone Network, coordinated by Janie Wray. Orcasound completes move of open data (raw and labeled) to Amazon open data sponsorship buckets. Rachael Cheng and Val Veirs collaborate on orca call autoencoders.
* Jan: Scott initiates general [orca-ai team]() in Orcasound organization on Github; UW MS data science student team finalizes project plan with Valentina to advance noise analysis with Orcasound open data archive; Valentina builds initial catalog of Orcasound archive; Orcasound labels more SRKW and humpback bouts, including S04 calls and whistles in first labeled bout from Point Robinson in southern Puget Sound. HALLO continues beta-testing new online catalogue with SRKW calls.

**2022**
* Dec: Orcasound volunteer data scientist Zoe pioneers first semi-automated integration of SRKW movement data from Acartia and Chinook salmon counts from the Fraser and Columbia rivers.
* Nov: Val delivers [autoencoder talk for ONC/Meridian workshop](https://orcasound.net/talks/2022-ONC-Meridian-AI/oncMeridian22-decks.html); Ze spins up project to automate vessel image classification, a collaboration of Orcasound and [Protected Seas](https://m2marinemonitor.com/) using the M2 system deployed at Val's Orcasound Lab node; WDFW grants $25k for maintaining/expanding Orcasound nodes as real time oil spill response equipment.
* Oct: Rachael Cheng in Berlin joins Orcasound standups to share NRKW AI progress and open source code, along with Alex Barnhill and Christian Bergler; Val starts work on [rough SRKW click classifier](https://github.com/orcasound/signal-annotation) (buzz, slow, fast); Valentina proposes project to UW Data Science Capstone on historical noise analysis; Ben Hendricks joins Orcasound standup with updates on open source bioacoustic dashboard project, a collaboration of Orcasound & the [BC hydrophone network](https://www.bcwhales.org/bchydrophonenetwork).
* Sep: Orcasound's GSoC 2022 contributors make [final reports](https://github.com/orcasound/orcagsoc/wiki/2022:-Ambra,-Benjamin,-Devdoot,-&-Karan); DemocracyLab hackathon (9/10) [connects Acartia.io to orcamap](https://drive.google.com/drive/folders/1CGUJc6kdLkN35GOOkWPy7NtzQyzqQIqi?usp=sharing); Microsoft hackathon (9/20-22, [Github Project](https://github.com/orgs/orcasound/projects/5)) refines OrcaHello UI, model training/deployment/monitoring, notifications, begins annotations to SRKW pod and call type, and establishes [first Kaggle for orca calls](https://www.kaggle.com/competitions/orca-call-recognition/overview)
* Aug: HALLO workshop on open data for SRKW movement forecast modeling (Aug 31 - Sep 01); Orcasound applies for AWS Open Data sponsorship (2 years); planning for Microsoft and DemocracyLab hackathons in Sept.
* Jul: [First blog posts from Orcasound GSoC 2022 contributors](https://www.orcasound.net/portfolio/google-summer-of-code-open-source-software-for-students-orcas/) regarding: open source approaches to de-noising and source separation; ingestion of OOI hydrophone data from Oregon; refinement of the Orca Active Learning tool code & deployment.
* Jun: Orcasound Google Summer of Code (GSoC) 2022 students begin coding
* May: At DCLDE 2022 workshop, Beam Reach extern Emily Vierling shares her [Haro Humpback open data & dictionary project](https://github.com/orcasound/orcadata/wiki/Other-training-data:-humpback-whales), including a [humpback non-song vocalization dictionary](https://www.orcasound.net/portfolio/humpback-catalogue/) based on recordings from Haro Strait, WA, and an annotated training data set for 12 humpback signal types. 
* Apr: Earth Day hackathon organizes [Orcasound open data visualization opportunities](https://github.com/orcasound/orcadata/wiki/Data-visualization-opportunities); OrcaHello Azure subscription extended until Oct, 2022.
* Mar: [OrcaHello Dashboard](https://aifororcas.azurewebsites.net/dashboard) reaches 3,500 annotated 1-min candidates; Orcasound and HALLO project present at the DCLDE workshop in Hawaii
* Feb: Orcasound accepted as 2022 GSoC host organization (3rd year)
* Jan: OrcaHello tag cloud curated using standardized dictionary of labels.

**2021**
* Dec: Orcasound presents at the Acoustical Society of America meeting in Seattle
* Nov: SRKWs in Puget Sound, humpbacks in Haro! OrcaHello migrates to new Azure subscription; coordination with HALLO on ASA/DCLDE/SSEC talks; Orcasound extern Emily Vierling catalyzes humpback non-song vocalization label standardization.
* Oct: Beluga in Puget Sound! OrcaHello team improves real-time inference system during annual hackathon (Oct 12-14), including re-training model, continuous integration, moderator UI enhancements, and documentation. MBARI publishes acoustic archive via AWS open data repository.

For more details, see the growing [list of documentation pages for each Orcasound machine learning effort](https://github.com/orcasound/orcadata/wiki/Orca-ML-teams-&-pages).

## Deeper history of AI for Orcas project

Starting in the early 2000s, members of the Orcasound community have been contemplating the application of artificial intelligence to the problem of detecting orcas acoustically. [Orcasound's AI for Orcas project page](https://www.orcasound.net/portfolio/ai-for-orcas-open-bioacoustic-data-science/) describes the evolution of our collective efforts. #ai4orcas