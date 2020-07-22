Note: this page currently has two main sections!
1. A working outline of open training and testing data sets relevant to orca signals (mainly pulsed calls of SRKWs)
2. A list of efforts to develop open machine learning models related to orca signals

And then there are some catch-all sections with other resources at the bottom...

## Orca-specific training & testing data sets

### Orcasound data

This section contains Orcasound data sets aimed at training and testing machine learning models that detect or classify the signals of killer whales. The primary focus is on binary classification of any Southern Resident Killer Whales SRKW calls (yes/no), but labels may also indicate call type, or whistles, or clicks, and there are also some resources related to Bigg's or transient killer whales. 

NOTE: To access these data you cannot use a browser. Instead note the URL and use the AWS Command Line Interface in a terminal window to access the public files. See the [Data access via AWS CLI page](https://github.com/orcasound/orcadata/wiki/Data-access-via-AWS-CLI) to learn more about the [AWS Command Line Interface](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html). Many of these data are aggregated within the [Orcasound "Acoustic Sandbox"](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/) (a public S3 bucket).

* SRKW training and test data (in open-access Orcasound archives)Orcasound [Acoustic Sandbox]
  * Training data 
    * Sept 27, 2017 ([24 hrs of continuous 5-min WAV files](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/2017-09-27-OS-continuous-wavs), with [4 hours containing SRKW signals](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/2017-09-27_OS_SRKW-wav))
    * July 05, 2019 ([2 hrs of continuous 0.5-hr WAV files containing SRKW signals](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab))
    * July 05, 2019 (S3 objects containing ~1 hr of HLS data each with SRKW signals)
      * To do: list them here...
    * Southern Resident Killer Whale (SRKW) call catalog (John Ford, 1989; supplemented by Rich Osborne)
      * [Orcasound archive w/o human narration](http://www.orcasound.net/data/product/biophony/SRKW/call-catalog/no-narration_flac+mp3+ogg+spectrograms/)
      * [Github repository archive](https://github.com/orcasound/orcadata/tree/master/Sounds/catalog) FLAC, ogg, mp3 formats
  * Test sets
    * SRKW calls (mostly J pod?):
      * High signal:noise ratio
        * 27 Sep 2017 -- 1/2? hour of data from the Orcasound Lab node
        * [2017 listener log](https://docs.google.com/spreadsheets/d/1ssBfsHqtCVk_K-0_N5k5mZnpzHAFzNSq-LKfQOJtkyE/edit#gid=2)
        * Labeled first in Pod.Cast by Scott, Akash, and Prakruti
        * Labels verified by Scott in Audacity
          * Labels
          * Audio data
          * Metadata
      * Intermediate signal:noise ratio
        * 05 Jul 2019 -- 1/2 hour of data from the Orcasound Lab node labeled in Audacity by Scott
          * Labels: [only calls](https://acoustic-sandbox.s3-us-west-2.amazonaws.com/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/test-only/OS_7_05_2019_08_24_00_labels-SV_200210_only_calls.txt), [other signals](https://acoustic-sandbox.s3-us-west-2.amazonaws.com/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/test-only/OS_7_05_2019_08_24_00_labels-SV_200210_other_signals.txt) -- with start/end times + label in row N ("call," specific stereotyped call ID, or "?" to indicate probable but not 100% certain call); row N+1 starts with \ and then contains lower and upper frequency bounds. `aws --no-sign-request s3 cp s3://acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/test-only/OS_7_05_2019_08_24_00_labels-SV_200210_only_calls.txt .`, `aws --no-sign-request s3 cp s3://acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/test-only/OS_7_05_2019_08_24_00_labels-SV_200210_other_signals.txt .`
          * [Audio data](https://s3.console.aws.amazon.com/s3/object/acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/test-only/OS_7_05_2019_08_24_00_.wav) -- in WAV format
`aws --no-sign-request s3 cp s3://acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/test-only/OS_7_05_2019_08_24_00_.wav .`
          * Metadata
      * Low signal:noise ratio
        * 14 Nov 2019 -- 2.5 hours of data from the Port Townsend node labeled in Audacity by Scott
          * Labels
          * Audio data
          * Metadata

* Bigg's (transient) killer whale training and test data:
  * Un-labeled
    * [2017 Aug 29: Bigg's recorded along with theodolite observations of surface behavior](https://www.orcasound.net/2017/08/29/land-based-team-observes-biggs-transient-killer-whales-during-first-week/); raw data -- [~50 minutes in 5-minute .wav format files from Orcasound Lab about 13:14-14:06](http://www.orcasound.net/data/2017-slow-down/raw/audio/20170821-Biggs-KW/)
  * Labeled
    * [2081 Dec 02: Bigg's & humpback nighttime recording with labels](http://www.orcasound.net/2018/12/02/humpback-and-biggs-killer-whales-serenading-in-the-darkness/); ~1hr lossy recording with labels that may need to be simplified/standardized for training or testing of a binary classifier...
    * [2018 Dec 07: blog post with metadata and link to labeled raw data in .wav format](http://www.orcasound.net/2018/12/08/biggs-bangs-the-sound-of-marine-mammal-death-heard-live/); raw data with labels -- [~1 hour mp3 format, labeled in Audacity by Scott Veirs](http://orcasound.net/data/raw/os/20181207_1730_Biggs-kill/), labels may need to be simplified/standardized for training or testing of a binary classifier...
  * Direct link to open training and test sets (coming soon?)

* Prospects for additional Orcasound training & testing data:
  * [Pod.Cast candidates](https://docs.google.com/spreadsheets/d/1Js1CgbmK0Vbe3m0DfiFim1BE4lXMzC75S7GN-7QEE7Y/edit#gid=0) for additional rounds of annotation
  * [Current listener log](https://docs.google.com/spreadsheets/d/1yZIeknUozOD8cyzRvhrj1RDm-itBNeFrZ26TRhGV7fg/edit#gid=5)

### Non-Orcasound labeled data sources (not necessarily open)

* SRKWs
  * Orca Behavior Institute (Monika Wieland), historic data from cabled Lime Kiln State Park and some 
  * NOAA (Marla Holt, Candice Emmons), mostly autonomous recorders on outer coast WA
  * ONC (Kristen Kanes, Science open data set in 2020?), cabled arrays on outer BC shelf (Barkley Canyon; and Georgia Strait? Early verions were not specific to ecotype?)
  * DFO (James Pilkington), mostly autonomous recorders on outer coast BC (mostly clips? may be specific to ecotype)
  * SMRU/TWM (Jason Wood), some labeled by Alex Harris (30,000 general KWs; 30,000 non-KWs)
  * JASCO (David Hannay? Ruth Joy?), 5 second clips
* NRKWs
  * OrcaLab (Paul Spong, Helena Symonds), cabled near-shore hydrophones in Johnstone Strait, B.C.
    * Orchive (data archive by Steve Ness at UVic)
    * OrcaSPOT (Bergler et al. ML effort published in 2019)
      * [OrcaSPOT repo](https://github.com/ChristianBergler/ORCA-SPOT) (Python code)
      * [OrcaSPOT publication](https://www.nature.com/articles/s41598-019-47335-w) (2019)
  * [Pacific Wild unlabeled archive](https://soundcloud.com/pacificwild0 (Soundcloud), cabled near-shore hydrophones in central B.C., near Bella Bella.
* Alaska residents
  * OrcaCNN (Dan Olsen), autonomous recorders with signals from KWs (also Bigg's?)
* Bigg's (transients)
  * No labeled data
  * Raw data sources:
    * [U.S. Navy recording of transients in Dabob Bay](http://www.beamreach.org/2009/08/27/navy-recording-of-transient-orcas) (2005, ~42 minutes of vocalization, echolocation, percussives; mp3 format from original AIFF...)
    * John Ford contribution to Orcasound open-access data project of [transient call types (T1,3,7,8)](http://orcasound.net/data/raw/transients-Ford/96-08-25/) (Recorded by F. Thomsen on August 25 1996 near Numas I., Queen Charlotte Strait with many calls from T014, T015)
    * Alaskan transients (via Dan Olsen and Hannah Myers)
      * Many recordings of AT1s (only 7 individuals left; unique sounding calls relative to other transients)
      * Gulf of Alaska transients (need to be digitized)
* General KW ecotypes
  * [Watkins Marine Mammal Library (WHOI), global killer whale ecotypes](https://whoicf2.whoi.edu/science/B/whalesounds/bestOf.cfm?code=BE7A) (1960-1993)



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
  * Dan's main goal: improve autodetection of killer whales vs humpbacks vs boat noise, improving on PAMGUARD results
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
    * SRKW call category standardization work group may begin to meet quarterly in 2020
  * Department of Fisheries and Oceans (DFO)
    * 2019 DFO/Google/Rainforest Connection SRKW ML activities (internal, closed-source with Rainforest Connection as of 3/2020)
    * 2020 DFO/Meridian ML activities (planned, open-source)
* Other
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
* For real-time Orcasound data (link to TBD guidance in Orcasite repository?)
* For archived Orcasound data (link to GSoC repo?)