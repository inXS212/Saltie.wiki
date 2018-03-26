
# Setup Instructions

_Since theses scripts include RLBot._
**They will not work on Mac or Linux (RLBot only run on Windows)**

## Everybody

* For this project you will need python3 :
##### [page](https://www.python.org/download/releases/3.0/) ; [Windows](https://www.python.org/downloads/windows/)

**Next commands will be executed in cmd (you might need to execute as administrator)**
##### `Windows` + `R` => execute `cmd`

**To use pip in cmd, you could add the python dir to your PATH.**

* install Tensorflow (CPU minimum, GPU recommended) :
##### [Page](https://www.tensorflow.org/install/install_windows) ; CPU => `pip install tensorflow` GPU => `pip install tensorflow-gpu`.

**If using the GPU version, make sure you have a supported NVIDIA Card and that your CUDA Driver up to date.**

* If you have Tensorflow = 1.5, use : CuDNN 7 ; CUDA 9.
* If you have Tensorflow < 1.5, use : [CUDNN 6](https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v6/prod/8.0_20170307/cudnn-8.0-windows10-x64-v6.0-zip) ; [CUDA 8](https://developer.nvidia.com/cuda-80-ga2-download-archive).

While running the scripts, you will save game data that could be used for offline learning.
##### Install requests: `pip install requests`

## Streamers
###### Optionnal

As you want your chat to enjoy your stream, you might want to have cool graphs displaying statistics about the bot performances. for this you would need to :

##### Install pyqtgraph : `pip install pyqtgraph`
##### Install PyQt5 : `pip3 install PyQt5`

Run the fancy graph in a separate window by running `python live_graph.py` from the livedata directory. This can be run before or after runner.py.

## Trainers
###### Optionnal

If you would like to train your own bot you will need to install tqdm for timing info.

##### Install tqdm: `pip install tqdm`

You will also need tensorflow version 1.5.

## Pull the master repo

Should be self-explanatory, if not, just [click here](https://github.com/RLBots/Saltie), press the green button over there, download the zip and extract it.

## Developers common issue

Most of us are using an IDE and starting the project at root level. The trainers are not at root level so an IDE is suggested to make it easier to run the trainers. If you run them and get an import error saying 'bot_code' does not exist an alternative option is to add the entire saltie directory to the python path.

To get this bot better we need your help! You can collect data yourself by following the steps down below, and with doing so you will help us out a lot! IF you encouter any errors or such, please have a look at the FAQ wiki page, the error solving page, or join the Discord if it didnt help you out!

# Running Instructions

### Change your username

As you run `runner.py`, you will record and upload data. We have a leaderboard showing who has created the most replays. To have your name displayed on it, change `[User Info] username = unknown` in `rlbot.cfg` to your desired username. This is optional but it will your username instead of unknown on the leaderboard.

Check out your position on the [Saltie Stats](http://saltie.tk:5000/) LeaderBoard.

_From here, you can refer to [RLBot](https://github.com/RLBot/RLBot/wiki/Setup-Instructions-(current)#running-bots) for Debuging and Runtime issues_

* Start Rocket League.
* Execute `RLBot_Injector.exe`(in the root folder) as admin. A window should pop up confirming activation.
* Then you can start an exhibition match, optionally with defined parameters.
* Execute `python runner.py` in your root folder. This runs Saltie with the default parameters.
* Enjoy !
