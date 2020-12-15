# Data Archives

These are currently available labelled data archives, prepared via the Pod.Cast system. For each 'Round', candidates for annotation were extracted from unlabeled data by running an existing classifier with a threshold tuned for high-recall. 

For details on dataset and download instructions see links below. For details on the data format and usage instructions see [Data format](#DataFormat). The data is in raw WAV format (20kHz for now) and not split into windows/spectrograms etc.  


# Download Instructions
To download the train and test datasets to <LOCATION> run 

```
git clone https://github.com/orcasound/orcaml .
python ./orcaml/data_ml/tools/download_datasets.py <LOCATION> (--only_train/--only_test)
```

You will see two folders in <LOCATION> one for train and one for test.
If you only want either train or test, pass in the --only_train or --only_test flag. By default, it will download both.

# DataFormat

A dataset consists of:
* A train/dev TSV file containing at minimum columns: `(wav_filename, start_time_s, duration_s)`
* A directory containing all the wav files pointed to by `wav_filename` 
* [optional] Precomputed mean, invstd *.txt files for 64dim mel filterbank features used by Pod.Cast baseline (see `src.params` for details)
* The TSV file only contains entries for positive time segments in a given `wav_filename` - remaining time can be considered negative. 
* There is a single tiny-duration (0/0.01s) entry to indicate that a `wav_filename` contains only negative examples. 
* The `AudioFileDataset` class implements a Pytorch Dataset/Dataloader that automatically splits data into appropriate windows, dealing with tiny segments appropriately. 

## Ideal Test Dataset:

An ideal test dataset would consist of not only just the calls and no-calls but also the other aquatic sounds, that are present inside the ocean. It would consist of the Boats and ship noises. It would not consist of an equal number of calls and no calls, but the dataset would be unbalanced since we are going to deploy the model in real-time, and in that scenario, the dataset would be quite unbalanced. The test dataset should be large enough to make sure that the model we are using is reliable and we can use it for real-time predictions. 
 

Datasets have been kept separate in case you would like to be more selective/play with resampling. To merge all data sources, simply concatenate all TSV files (minus the header) and copy all *.wav files to the same directory. 

> Note if you are contributing data:
> * If you think there's not enough recall in the labels for a wav file, better to chop up and keep only the positive segments as separate wav files. 
> * If you want to add a wavfile containing only negative examples, add one entry in the TSV containing a tiny segment of length 0.01s. `AudioFileDataset` will automatically ignore this as it's too small and process the rest of the file as negative.