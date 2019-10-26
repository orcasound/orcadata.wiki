# Welcome to the orcadata wiki!

This is a place to share and collaborate, especially regarding bioacoustic analysis of real-time and archived audio data related to the [Orcasound open-source project](http://www.orcasound.net/support/#hack). 

## AWS CLI cheat sheet for ML resources ##

Most resources are located within the Orcasound Acoustic Sandbox. Since you can't use a web browser to explore the Orcasound S3 resources (without an AIM role), here are some AWS CLI short-cuts for initial interactions and contributions -- like hacking for a day:

`aws --no-sign-request s3 ls s3://acoustic-sandbox`

Access the current ML test-set:

Labels (annotated by Scott Veirs) --

`aws --no-sign-request s3 cp s3://acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/OS_7_05_2019_08_24_00_labels.txt .`

Raw audio data (in WAV format) -- 

`aws --no-sign-request s3 cp s3://acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/OS_7_05_2019_08_24_00_.wav .`

For accessing all data and resources stored in Orccasound S3 buckets, see the [Orcasound access.md file](https://github.com/orcasound/orcadata/blob/master/access.md).

## Machine learning resources

* Orcasound [Acoustic Sandbox](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/) (Public S3 bucket, publicly accessible via the [AWS Command Line Interface](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html))
  * Training data 
    * Sept 27, 2017 ([24 hrs of continuous 5-min WAV files](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/2017-09-27-OS-continuous-wavs), with [4 hours containing SRKW signals](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/2017-09-27_OS_SRKW-wav))
    * July 05, 2019 ([2 hrs of continuous 0.5-hr WAV files containing SRKW signals](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab))
    * July 05, 2019 (S3 objects containing ~1 hr of HLS data each with SRKW signals)
      * To do: list them here...
    * Southern Resident Killer Whale (SRKW) call catalog (John Ford, 1989; supplemented by Rich Osborne)
      * [Orcasound archive w/o human narration](http://www.orcasound.net/data/product/biophony/SRKW/call-catalog/no-narration_flac+mp3+ogg+spectrograms/)
      * [Github repository archive](https://github.com/orcasound/orcadata/tree/master/Sounds/catalog) FLAC, ogg, mp3 formats
  * Test sets
    * SRKW singals: July 05, 2019 -- 1/2 hour of WAV data from the Orcasound Lab node labeled in Audacity by Scott
      * [Labels](https://acoustic-sandbox.s3-us-west-2.amazonaws.com/acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/OS_7_05_2019_08_24_00_labels.txt
) -- with start/end times + label in row N ("call," specific stereotyped call ID, or "?" to indicate probable but not 100% certain call); row N+1 starts with \ and then contains lower and upper frequency bounds
      * [Audio data](https://acoustic-sandbox.s3-us-west-2.amazonaws.com/acoustic-sandbox/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/OS_7_05_2019_08_24_00_.wav) -- in WAV format
* Algorithm deployment guidance
  * For real-time Orcasound data
  * For archived Orcasound data


## Machine learning efforts and accomplishments:
* [Erika's talk] (https://youtu.be/K0vmU_Jf3f4)(ML4All: Apr 29, 2019)
* Val's recent contributions
  * [Preparations for analyzing FLAC files from EC2 instance](https://github.com/orcasound/orcadata/tree/master/WAV_FLACprocessor_Val)
  * [SRKW call classifier](https://github.com/orcasound/orcadata/tree/master/WAVprocessor_Val/ProcessWAVsForCalls) trained on Ford-Osborne call catalog, deployed to process continuous WAV files from Orcasound Lab
  * [Classifier output for July 5, 2019, SRKW data set](https://s3.console.aws.amazon.com/s3/buckets/acoustic-sandbox/machineLearningFile)
* Praful and AI on the Beach progress
* Abhishek and Jesse (Bigg's and humpbacks in AK)
* Hackathon steps forward with Orcasound guidance or data
  * UW hack days
    * Jan 2019 SRKW RSN OR shelf search day
  * Democracy lab hackathon ML groups
    * Fall, 2018 hackathons
      * [SRKW call classifier](https://github.com/orcasound/orcadata/tree/master/classification) - trained on [Ford-Osborne call catalog](https://github.com/orcasound/orcadata/tree/master/Sounds/catalog) samples; implemented with [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis.git)
    * Winter-Spring, 2019 hackathons
    * July, 2019: [UW+ group's Github workspace]((https://github.com/orcasound/orcadata/tree/master/hackathonJuly27) for the Summer Solve-a-thon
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





