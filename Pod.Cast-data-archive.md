# Data Archives

These are currently available labeled data archives, prepared via the [Pod.Cast](https://aifororcas-podcast.azurewebsites.net/round9) system. For each 'Round', candidates for annotation were extracted from unlabeled data by running an existing classifier with a threshold tuned for high-recall. 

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

* The train dataset consists of train/train.tsv file and train/wav directory.
* The test dataset consists of test/test.tsv and test/wav directory.
* A train/test TSV file contains entries in the following format.
* A directory containing all the wav files pointed to by `wav_filename`
* The TSV file only contains entries for positive time segments in a given `wav_filename` - remaining time can be considered negative. 
* There is a single zero-duration (0.0s) entry to indicate that a `wav_filename` contains only negative examples. 
* The `AudioFileDataset` class implements a Pytorch Dataset/Dataloader that automatically splits data into appropriate windows, dealing with tiny segments appropriately. 
* To use the data with the FastAI dataloader, it first needs to be processed into the correct format, 
* For more information, please contact akash7190@gmail.com or prakruti.gogia@gmail.com.

