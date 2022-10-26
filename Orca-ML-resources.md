Here you'll find a list of efforts to develop machine learning models related to orca signals. And then there are some catch-all sections with other resources at the bottom...

## Machine learning efforts and accomplishments:
A roughly-chronological list of open efforts to develop orca-related machine learning algorithms

* [Erika's talk](https://www.youtube.com/watch?v=K0vmU_Jf3f4) (fall 2018 start; ML4All: Apr 29, 2019)
  * "ML models overfit to the training set and are unable to generalize to other sources of data..."
  * We need users to help us label data by adding markers of orca sounds to the stream or archived files.
* Val's recent contributions
  * [Preparations for analyzing FLAC files from EC2 instance](https://github.com/orcasound/orcadata/tree/master/WAV_FLACprocessor_Val)
  * [SRKW call classifier](https://github.com/orcasound/orcadata/tree/master/WAVprocessor_Val/ProcessWAVsForCalls) trained on Ford-Osborne call catalog, deployed to process continuous WAV files from Orcasound Lab
  * [Classifier output for July 5, 2019, SRKW data set](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/machineLearningFile)
* Abhishek and Jesse (Google 2019 Summer of Code project on Bigg's & Alaskan resident killer whales... & humpbacks)
  * [OrcaCNN data](https://github.com/axiom-data-science/OrcaCNN-data) - data samples & student recruitment
  * [OrcaCNN project](https://github.com/axiom-data-science/OrcaCNN) - working repository
  * [AK orca descriptions](http://www.whalesalaska.org/killer-whales-southern-alaska.htm)
  * 300 field recordings with pod ID from the Gulf of Alaska collected by [Dan Olsen of North Gulf Oceanic Society ](http://www.whalesalaska.org/team.htm) in Homer
  * Pod-specific call catalog available for pod inference
  * Dan's main goal: improve autodetection of killer whales vs humpbacks vs boat noise, improving on PAMGUARD whistle & moan results
  * 2ndary goals: distinguish ecotype; find all occurrences of 1 specific call type from 1 pod.
* Hackathon steps forward with Orcasound guidance or data
  * UW ocean data hack days (Valentina, Shima, Erica, +WhaleDr group)
    * Nov 20, 2019 Ocean acoustic data hack day
    * Jan 2019 SRKW RSN Oregon shelf search day
  * Democracy lab hackathon ML groups
    * Fall, 2018 hackathons
      * [SRKW call classifier](https://github.com/orcasound/orcadata/tree/master/classification) - trained on [Ford-Osborne call catalog](https://github.com/orcasound/orcadata/tree/master/Sounds/catalog) samples; implemented with [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis.git)
    * Winter-Spring, 2019 hackathons
    * July, 2019: [UW+ group's Github workspace] (https://github.com/orcasound/orcadata/tree/master/hackathonJuly27) for the Summer Solve-a-thon
    * Dec & Jan hackathons: Subarno-led ML (all orca signals)
  * Microsoft 2019-2020 hackathon contributions
    * Pod.Cast group
      * [Pod.Cast wiki page](https://github.com/orcasound/orcadata/wiki/Pod.Cast-data-archive))
      * [orcalabel-podcast Github repo](https://github.com/orcasound/orcalabel-podcast)
    * OrcaHello group (with David Bain of Orca Conservancy)
      * [Ilya's contribution](https://github.com/Ilya-Muromets/OrcaML)
  * UW grad students
    * [Orcadata working directory](https://github.com/orcasound/orcadata/tree/master/hackathonJuly27)
    * Oct 26, 2019 (Jennifer, John, Wai Sing, Yuhao, Scott)
    * Nov 16, 2019 (Jennifer, John, Wai Sing, Akash, Prakruti, Scott)
    * Winter 2020 hack day?
* Canadian SRKW ML efforts 
  * Ocean Network Canada (ONC)
    * 2020: Kristen Kanes plans to publish KW training data set via Science Data
    * SRKW call category standardization work group may begin to meet quarterly in 2021?
  * Department of Fisheries and Oceans (DFO)
    * 2019 DFO/Google/Rainforest Connection SRKW ML activities (internal, closed-source with Rainforest Connection as of 3/2020)
    * 2020 DFO/Meridian ML activities (planned, open-source)
      * Initial remote only meetings in fall, 2020
      * 2 year post-doc starts Jan, 2021
* Other
  * 2021: [Earth Species Project adds orca data to their library](https://github.com/earthspecies/library/tree/main/orcas) with labeled data stored via archive.org
  * Praful and AI on the Beach (CA)
    * [MeetUp](https://www.meetup.com/AI-on-the-Beach)
    * [Github](https://github.com/aionthebeach)
  * [EcoAcoustics](http://www.ecosoundbioacoustics.com/) (Tina Yack in CA) web site mentions "Development of an Acoustic Killer Whale Ecotype Classifier"


## Short descriptions of your contributions to the Orcadata repository:

You may also create page for more details regarding your classifier, data labeling efforts, etc...

## Links to other bioacoustic and/or ML resources or algorithms that Orcasound might leverage
* [Mobysound](https://www.mobysound.org/) (Un/annotated data with signals from pinnipeds, mysticetes, and odontocetes [but not killer whales!])
* [Watkins marine mammal sound database](https://cis.whoi.edu/science/B/whalesounds/index.cfm)
* Labeling tools
  * [Audacity](https://www.audacityteam.org/download/) (exports a label track as .txt file, with t1,t2,label\f1,f2)
  * Jot Engine tools
    * [Number of speakers](https://jotengine.com/puzzle-task?puzzle_type=sad) 
    * [Audio split](https://jotengine.com/puzzle-task?puzzle_type=split)
  * [whaledr.](https://whale-dr.firebaseapp.com/#/)

## Good precedents in building synergy between human and machine learning, especially with real-time audio data
* [Birdnet](https://birdnet.cornell.edu/live/)  - live bird call sound and classifier (browser-based, works best in Firefox, not Chrome)
* [Listen to the Deep](http://www.listentothedeep.com/acoustics/index.html) (LIDO) - real-time underwater sound & spectrogram with ML classifiers (Flash-based)

## Algorithm deployment guidance 
* For real-time Orcasound data (link to TBD guidance in various Orcasound repositories?)
* For archived Orcasound data (link to GSoC repo?)