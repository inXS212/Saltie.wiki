
# Setup Instructions

_Since theses scripts include RLBot._
**will not work on Mac or Linux (RLBot only run on Windows)**

### Everybody

For this project you will need python3 
##### [page](https://www.python.org/download/releases/3.0/) ; [Windows](https://www.python.org/downloads/windows/)

Next commands will be executed in cmd (you might need to execute as administrator)

##### `Windows` + `R` => execute `cmd`

**to use pip in cmd, you could add the python dir to your PATH.**

install Tensorflow (CPU minimum, GPU recommended) 
##### [page]() ; CPU => `pip install tensorflow` GPU => `pip install tensorflow-gpu`

for GPU make sure you have an NVIDIA Card and CUDA Driver up to date before

* If you have Tensorflow = 1.5, use : CuDNN 7 ; CUDA 9
* If you have Tensorflow < 1.5, use : [CUDNN 6](https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v6/prod/8.0_20170307/cudnn-8.0-windows10-x64-v6.0-zip) ; [CUDA 8](https://developer.nvidia.com/cuda-80-ga2-download-archive)

While Running the scripts, you will save game data that could be used for offline learning
##### Install requests: `pip install requests`

### Streamers
###### Optionnal

As you want your Chat to enjoy your stream, you might want to have cool graphs displaying statistics about the bot performances. for this you would need to :

##### Install pyqtgraph : `pip install pyqtgraph`
##### Install PyQt5 : `pip3 install PyQt5`

Run the fancy graph in a separate window by running `python live_graph.py` from the livedata directory. This can be run before or after runner.py.

### Trainers
###### Optionnal

If you would like to train your own bot you will need to install tqdm for timing info

##### Install tqdm `pip install tqdm`

You will also need tensorflow version 1.5

### Pull the master repo
Should be self-explanatory, if not, just [click here](https://github.com/RLBots/Saltie), press the green button over there, download the zip and extract it.

### Developers common issue

Most of us are using an IDE and starting the project at root level. The trainers are not at root level so an IDE is suggested to make it easier to run the trainers. If you run them and get an import error saying 'bot_code' does not exist an alternative option is to add the entire saltie directory to the python path.

To get this bot better we need your help! You can collect data yourself by following the steps down below, and with doing so you will help us out a lot! IF you encouter any errors or such, please have a look at the error solving page, or join the discord if it didnt help you out!

# Running Instructions

## Change your username

As you run the RLBot runner.py, you will be recording data. We have a leaderboard exposing who exported the most replays, to have your name displayed on it, change in `rlbot.cfg`, `[User Info] username = unknown` to your username.

check out your position on the [Saltie Stats](http://saltie.tk:5000/).

This is optional but it will your username instead of unknown on the leaderboard.

_From here, you can refer to [RLBot](https://github.com/RLBot/RLBot/wiki/Setup-Instructions-(current)#running-bots) for Debuging and Running it_

* Start Rocket League.
* Execute in the repo, `RLBot_Injector.exe` as admin, and wait for activation confirmation.
* Then you can either start an exibition match with defined parameters or not (the next command will start one with default parameters).
* Execute from the repo `python runner.py`.
* Enjoy.
