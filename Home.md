# Intrsutions to run the project
1. Download the data files from [here](https://www.dropbox.com/s/qqom5g73jge4l4s/E2ECAD-Data.7z?dl=0).
2. Unzip the zip file and copy it somewhere. Note that it takes around 40GB once unzipped, so make sure you have enough space.
3. The argument `--project_dir` should be set to the absolute path where the folder is.
4. Make sure you also set --save_path to an appropriate directory where you intend the model and results are saved.
5. Run `python train.py` to train the model. Please refer to the config.py file for the arguments and their descriptions.
6. To test, run `python test.py`

There is a pre-trained model in the E2ECAD-Data.7z named E2ECAD.model which can use as well. 
 



