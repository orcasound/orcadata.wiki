# Welcome to the orcadata wiki!

This is a place to share and collaborate, especially regarding bioacoustic analysis of real-time and archived audio data related to the [Orcasound open-source project](http://www.orcasound.net/support/#hack).


## Machine learning resources
* Training data
  * Sept 27, 2017 (24 hrs of continuous WAV files, with 4 containing SRKW signals)
  * July 05, 2019 (2 hrs of continuous WAV files containing SRKW signals
  * July 05, 2019 (S3 objects containing ~1 hr of HLS data each with SRKW signals)
* Test sets
  * July 05, 2019 (1/2 hour of WAV data labeled by Scott as an SRKW "call," specific call, or "?"
* Deployment guidance
  * For real-time Orcasound data
  * For archived Orcasound data


## Machine learning efforts and accomplishments:
* [Erika's talk](https://youtu.be/K0vmU_Jf3f4)(ML4All: Apr 29, 2019)
* Val's recent contributions
  * [Preparations for analyzing FLAC files from EC2 instance](https://github.com/orcasound/orcadata/tree/master/WAV_FLACprocessor_Val)
  * [SRKW call classifier](https://github.com/orcasound/orcadata/tree/master/WAVprocessor_Val/ProcessWAVsForCalls) trained on Ford-Osborne call catalog, deployed to process continuous WAV files from Orcasound Lab
* Praful and AI on the Beach progress
* Abhishek and Jesse (Bigg's and humpbacks in AK)
* Hackathon steps forward with Orcasound guidance or data
  * UW hack days
    * Jan 2019 SRKW RSN OR shelf search day
  * Democracy lab hackathon ML groups
    * Fall, 2018 hackathons
    * Winter-Spring, 2019 hackathons
    * July, 2019: UW+ Summer Solve-a-thon
  * Microsoft 2019 hackathon contributions
    * Akash group
    * Chris group
      * [Ilya's contribution](https://github.com/Ilya-Muromets/OrcaML)
* ONC SRKW ML activities
* DFO/Google SRKW ML activities


## Short descriptions of your contributions to the Orcadata repository:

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





