# Data Archives

A sub-set of Orcasound's open labeled data includes labeled data archives that were prepared via the [Pod.Cast](https://ai4orcas.net/portfolio/pod-cast-annotation-system/) system. For each 'Round' of data, [Orcasound candidates for annotation](https://docs.google.com/spreadsheets/d/1Js1CgbmK0Vbe3m0DfiFim1BE4lXMzC75S7GN-7QEE7Y/edit?usp=sharing) were prioritized, extracted from an archive of unlabeled (raw audio) data, pre-labeled by running an existing classifier with a threshold tuned for high-recall, and validated by crowd-sourcing the predictions. For rounds 2-10, the validators were primarily Akash, Prakruti, Nithya, and Scott.

NOTE: A positive label contains a whale call, a negative label does not contain a whale call.

As of June 2022, the labeled training data in the S3 `acoustic-sandbox` bucket looks like this:

<img width="1258" alt="Screen Shot 2022-06-29 at 11 20 46 AM" src="https://user-images.githubusercontent.com/14044595/176539881-256dbbd8-2571-4003-9fd6-d09dfea50577.png">

The file `TrainDataLatest_PodCastAllRounds_123567910.tar.gz` contains all 10 rounds of data available to date (5.1 GB gzip, 6/29/2022). As of 2022, this file and other open Orcasound data in the "Acoustic Sandbox" S3 bucket are available via the [Quilt open data browser](https://open.quiltdata.com/b/acoustic-sandbox/tree/labeled-data/detection/train/).

For details on downloading and organizing training and test datasets, see links below. For details on the Pod.Cast labeled data format and usage instructions see [Data format](#DataFormat). The audio data are in raw WAV format (20kHz for now) and not split into windows/spectrograms, etc.  

## Metadata for each Pod.Cast round

Here is a synopsis of each round of annotated data generated using the Pod.Cast tool. All Orcasound date-times are in local (Pacific) time zone.

1. Watkins library orca call samples from global killer whale populations. (NOT Orcasound data, so carries different license and does not include SRKWs!)
2. July 05, 2019; 07:54-09:24  ([1.5 hrs of continuous 0.5-hr WAV files containing SRKW signals](https://open.quiltdata.com/b/acoustic-sandbox/tree/labeled-data/classification/killer-whales/southern-residents/20190705/orcasound-lab/))

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

2 |   |   |   |   | 7/5/2019 | 7/5/2019 |   |   |   |   | orcasound_lab | SRKW |   |   |   | Pocast .yml file note: "This was one of the early 'sightings' from 2019, and has a few particularly call rich sections."
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
3 |   |   |   |   | 9/27/2017 | 9/27/2017 | 8:29:00 | 9/27/2017 | 9:50 | 1.3 | orcasound_lab | SRKW | J+L |   | J19, J16, J36, J42, J50, L87, L72 & L105 | Pocast .yml file note: "This was one of the first few high-quality SRKWs sightings on Raspberry Pi-based Orcasound hydrophone nodes!"
4 | 1 |   |   |   | 11/14/2019 12:50:00 | 11/14/2019 | 12:50:00 | 11/14/2019 | 14:10:00 | 1.3 | port_townsend | SRKW | J |   |   | Listed in wiki as prospect for low S:N test set: "2.5 hours of data from the Port Townsend node labeled in Audacity by Scott"; live admin: SV faint calls 12:53 so set start to 12:50; clear calls around 13:45; last calls ~2:06p, so set end to 14:10podcast .yml file note: "This contains calls in challenging signal-to-noise-ratio conditions with 'splashing' water noise (different from Orcasound lab acoustic conditions)."
5 | 1 |   |   |   | 7/25/2020 19:15:00 | 7/25/2020 | 19:15:00 | 7/25/2020 | 20:15:00 | 1.0 | orcasound_lab | SRKW | L+K |   |   | FB Alisa: 20:01 - little L vocals.19:59 - Echolocation; Fred: 19:38-19:45 echolocation; OS admin: first signals (over ship noise) ~19:30 by SV, but faintly audible for some minutes before... so set start to 19:15. Last validated candidates at 20:05.. so set end to 20:15podcast yml file note (presumably for same time period, but defintiely on this dates: "This predominantly contains a variety of boat/ship noises whose tonal nature can cause a high false positive rate. "
6 | 1 |   |   |   | 9/1/2020 14:45:00 | 9/1/2020 | 14:45:00 | 9/1/2020 | 16:45:00 | 2.0 | orcasound_lab | SRKW | J |   |   | J pod went north to Open Bay, then turned back south with tug and other ships/boats providing variety of noise levels
7 |   |   |   |   | 9/5/2020 | 9/5/2020 |   | 9/5/2020 |   |   |   |   |   |   |   |  




# Download Instructions

First, run `python -m pip install awscli` to get [aws cli](https://pypi.org/project/awscli/).

Then, to download the train and test datasets to \<LOCATION\> run 

```
git clone https://github.com/orcasound/orcaml .
python ./orcaml/data_ml/tools/download_datasets.py <LOCATION> (--only_train/--only_test)
```

You will see two folders in <LOCATION> one for train and one for test.
If you only want either train or test, pass in the --only_train or --only_test flag. By default, it will download both.
The total size of the dataset is ~ 10 GB. 

# DataFormat
* The train dataset consists of train/train.tsv file and train/wav directory.
* The test dataset consists of test/test.tsv and test/wav directory.
* A train/test TSV file contains entries in the following format.

```
dataset	wav_filename	start_time_s	duration_s	location	date	pst_or_master_tape_identifier
podcast_test_round1	OS_7_05_2019_08_24_00_.wav	52.172	1.1180000000000019	orcasound_lab	1562340736	OS_7_05_2019_08_24_00_.wav
podcast_test_round1	OS_7_05_2019_08_24_00_.wav	54.876999999999995	1.1039999999999992	orcasound_lab	1562340736	OS_7_05_2019_08_24_00_.wav
podcast_test_round1	OS_7_05_2019_08_24_00_.wav	69.70100000000001	2.6910000000000025	orcasound_lab	1562340736	OS_7_05_2019_08_24_00_.wav

```
Each line corresponds to an individual whale call starting at `start_time_s` and ending at `start_time_s + duration_s` in the wav_filename.

`location` corresponds to the Orcasound hydrophone or data source from which this data was sourced.
`dataset` describes which round on Pod.Cast created the data.
* The train/wav or test/wav folder contains the wav files pointed to by `wav_filename`
* IMPORTANT: The TSV file only contains entries for positive time segments in a given `wav_filename` - remaining time can be considered negative. 
* IMPORTANT: There is a single zero-duration (0.0s) entry to indicate that a `wav_filename` contains only negative examples.

# Existing Dataloader Implementations

## AudioSet
* The `AudioFileDataset` class implements a Pytorch Dataset/Dataloader that automatically splits data into appropriate windows, dealing with tiny segments appropriately. 

```
https://github.com/orcasound/orcaml/blob/master/data_ml/src/dataloader.py
```

## FastAI
* To use the data with the FastAI dataloader, it first needs to be processed into the correct format. These instructions are coming soon.

# Contact
* For more information, please contact akash7190@gmail.com or prakruti.gogia@gmail.com.

