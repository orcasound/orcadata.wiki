# Welcome to the orcadata wiki!

This is a place to share and collaborate, especially regarding bioacoustic analysis of real-time and archived audio data related to the [Orcasound open source project](http://www.orcasound.net/support/#hack). Here you can learn more about Orcasound: machine learning resources related to orcas ([training sets](https://github.com/orcasound/orcadata/wiki/Orca-training-data) | [test sets](https://github.com/orcasound/orcadata/wiki/Orca-test-data)) and [access to Orcasound data](https://github.com/orcasound/orcadata/wiki/Data-access-via-AWS-CLI) -- both archived training and testing data, and real-time audio streams. You may also be interested in the synopses of projects that leverage these open data at [ai4orcas.net](https://ai4orcas.net).

## Most-recent progress (within the last year or 2)
**2022**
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
* Sep: J pod returns after 5 month hiatus; OrcaHello team plans for annual Microsoft hackathon; Alex Barnhill of [ORCA-SPOT](https://github.com/ChristianBergler/ORCA-SPOT) team joins Orcasound Slack.
* Aug: [L54s heard](https://www.orcasound.net/2021/08/25/exciting-s10-l-pod-calls-as-the-sun-sets-over-orcasound-lab/) twice on Orcasound Lab hydrophones; GSoC student projects completed, including embedding visualizations for OrcaAL, and Github action workflow for increased data flow and algorithm deployment.
* July: K pod visits (but isn't heard on Orcasound hydrophones); HALLO project develops v0.3 of KW call model, onboards Sadman Sakib
* June: [Orcasound GSoC students](https://www.orcasound.net/portfolio/google-summer-of-code-open-source-software-for-students-orcas/) work on embeddings, Github actions + OOI data, notifications, and v3 of Orcasound web app
* May: WGU hackathon explores human and machine detection databases ([API for CosmoDB](https://aifororcasdetections.azurewebsites.net/index.html) | [SQL queries with Postgres DB](https://docs.google.com/document/d/1Aom_cYUdhuSj42xdlR8uc3wIxeJklOLVvmowNMklTgc/edit))
* Apr: 1-day Microsoft hackathon generates PRs to [ai4orcas-livesystem](https://github.com/orcasound/aifororcas-livesystem) to improve [OrcaHello live inference system](https://ai4orcas.net/portfolio/orcahello-live-inference-system/); HALLO project developing approaches to ecotype and pod classification
* Mar: After 6 months of beta-testing, Microsoft real-time inference system reaches 1300 detections (200 true positives), implements moderator UI improvements; HALLO project generates new labeled Canadian data; Akoustos project spins up.
* Feb: [Earth Species project adds Orcasound data to their library](https://github.com/earthspecies/library/tree/main/orcas)
* Jan: Val/Scott presents [Jetson Nano "edge computing" talk](https://youtu.be/cKf1bC4lrFg?t=6644) at Meridian Winter Webinar; 3 project pages published at [ai4orcas.net](https://ai4orcas.net/projects/)


## Recent progress (2019-2020)

**2020**
* Dec: 2020 GSoC team presents at ASA; GSoC students present [Orca Active Learning talk](https://youtu.be/ruUES5ui5a8?t=242) at Merdian "Winter Webinar" & Acoustical Society of America virtual meeting; Microsoft lead devs present [Real-time "ML in the Wild"](https://youtu.be/ruUES5ui5a8?t=4192) at Meridian "Winter Webinar"
* Nov: 2020 GSoC team hack re OrcaAL & AK KWs; live inference running beta-test on all 3 nodes.
* Oct: Val develops and tests edge detector on Jetson nano at Orcasound Lab; Microsoft team labels round 10 of Orcasound data, retrains models.
* Sep: Microsoft's AI for Orcas team deploys real-time inference system on Orcasound Lab hydrophone for testing of performance and human moderation
* Aug: Google Summer of Code (GSoC) students Kunal and Diego develop an active learning tool ([OrcaAL app](https://github.com/orcasound/orcaal) | [OrcaAL research](https://github.com/orcasound/orcaal-research))
* Jul: Microsoft annual hackathon (7/27-29) goal: real-time inference prototype! [DemocracyLab](https://www.democracylab.org/index/?section=AboutProject&id=81) Create-a-thon (7/18, focus on design/dev of human learning UI)
* Jun: [AI4orcas project page](https://www.orcasound.net/portfolio/ai-for-orcas-open-bioacoustic-data-science/) launched, including Google Summer of Code project on active learning
* May: [DemocracyLab](https://www.democracylab.org/index/?section=AboutProject&id=81) Hack for Your Mother ([5/9](https://www.eventbrite.com/e/hack-for-your-mother-tickets-91341429675#), Orcasound 2.0 web app launch)
* Apr: Orcasound earns $15k Azure credits with University of Washington for the "Detect2Protect" proposal to the Leonardo DiCaprio Innovation Grant via Microsoft's AI for Earth program
* Mar: [DemocracyLab](https://www.democracylab.org/index/?section=AboutProject&id=81) Hacky-St.-Patrick's-Day ([3/14](https://www.eventbrite.com/e/st-hack-tricks-day-tickets-83849067819), Orcasound); Microsoft remote-only hackathon (3/28, Pod.Cast + OrcaHello)
* Feb: Microsoft Hackathon (2/29, Pod.Cast + OrcaHello); Orcasound becomes host organization for Google Summer of Code
* Jan: Hackathons at Democracy Lab (1/11, Orcasound) and Microsoft (1/25, Pod.Cast + OrcaHello)

**2019**
* Nov: Hackathons at Microsoft (11/7), UW (11/16), and DemocracyLab (11/23); Orcasound presents at Canadian deep learning and bioacoustic metadata workshops (11/19-22)
* Oct: Organize train/test data with Orcasound members, data, and Microsoft labeling tool (Pod.Cast)
* Sep: Submit UW-led ML proposal to Leonardo Dicaprio Foundation + Microsoft "Innovation Grant"
* Aug: Launch beta-testing of Orcasound UI with "I hear something" button for human listeners
* Jul: Microsoft annual hackathon (7/27-29): built "Podcast" annotation tool (Akash, Prakruti, & Nithya)

For more details, see the growing [list of documentation pages for each Orcasound machine learning effort](https://github.com/orcasound/orcadata/wiki/Orca-ML-teams-&-pages).

## Deeper history of AI for Orcas project

Starting in the early 2000s, members of the Orcasound community have been contemplating the application of artificial intelligence to the problem of detecting orcas acoustically. [Orcasound's AI for Orcas project page](https://www.orcasound.net/portfolio/ai-for-orcas-open-bioacoustic-data-science/) describes the evolution of our collective efforts. #ai4orcas