# Data Archives

These are currently available labeled data archives, prepared via the [Pod.Cast](https://aifororcas-podcast.azurewebsites.net/round9) system. For each 'Round', candidates for annotation were extracted from unlabeled data by running an existing classifier with a threshold tuned for high-recall. 

NOTE: A positive label contains a whale call, a negative label does not contain a whale call.

For details on dataset and download instructions see links below. For details on the data format and usage instructions see [Data format](#DataFormat). The data is in raw WAV format (20kHz for now) and not split into windows/spectrograms etc.  


# Download Instructions
To download the train and test datasets to <LOCATION> run 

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

