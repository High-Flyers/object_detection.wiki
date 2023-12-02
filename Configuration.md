# Configuration file
Provide application settings in `settings.yaml` file.

## Required fields
### data_source
Source directory of data that will be used for training and validation of the model.

## Optional fields
### dataset_file_format
File format of images used for training the model. Default value is "jpg".
### file_count_threshold
Minimal amount of files for each label required for model training. Default value is 20.
### dataset_split
Specifies how much data will be reserved for validation. It must be a floating point number in [0, 1] range. Default value is 0.2.