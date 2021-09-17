# Acoustic bouts

These are periods of time when interesting signals were detected within the Orcasound live audio streams. Some were detected by human listeners via the [Orcasound web app](https://www.orcasound.net/portfolio/orcasound-app/) (version 2 launched May, 2020); others were detected by automated algorithms, like [OrcaHello](https://ai4orcas.net/portfolio/orcahello-live-inference-system/) (deployed in Sep/Oct, 2020). Each acoustic bout is ultimately defined first through a combination of human and machine detections, often contextualized by observations by local sighting networks, with start and end times usually extended to include weak signals and background noise conditions (before and after the event) through manual inspection by bioacoustic experts. 

The primary focus is on SRKW bouts, but our archive includes bouts of signals from Bigg's killer whales, humpback whales, and other soniferous species of the Salish Sea.

* [Google spreadsheet of Orcasound acoustic bouts](https://docs.google.com/spreadsheets/d/1Js1CgbmK0Vbe3m0DfiFim1BE4lXMzC75S7GN-7QEE7Y/edit#gid=0)

# Human detections

Version 2 of the live-listening web app 

## 15 May 2021 data clip

* Raw exported data from Heroku dashboard by Scott
  * [Dump of full Postgres database](http://orcasound.net/data/hackathons/WGU2021/20210515-dump-human-detection-binary) (binary)
  * [Raw .csv](http://orcasound.net/data/hackathons/WGU2021/20210515-raw-clip-human-detection.csv)
  * [Raw JSON](http://orcasound.net/data/hackathons/WGU2021/20210515-raw-clip-human-detection.json)
* [Cleaned CSV](http://orcasound.net/data/hackathons/WGU2021/20210515-clean-clip-human-detection-data.csv) (removed rows with incomplete fields before 8/30/2019)
* [Cleaned CSV in Google sheets](https://docs.google.com/spreadsheets/d/1G3TxQVMUN3GIzhW7FEqLipQEK95E0GfwZE-qbnMHTy4/edit#gid=423478869)

# Machine detections

* [API for OrcaHello](https://aifororcasdetections.azurewebsites.net/index.html) -- un/moderated output from the real-time inference system (Cosmos database via Swagger)
* 16 Sep 2021 data snapshot
  * [Raw JSON]()
  * Acquired quasi-manually using Microsoft Azure Storage Explorer [Cosmo DB Accounts (deprecated)]
  * (CosmoDB = aifororcasmetadatastore; predictions --> metadata --> Documents; query "SELECT * FROM c")

