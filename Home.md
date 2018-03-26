## Welcome to the Saltie wiki!

_This will be the documentations for Saltie's code._

Our purpose is to make an open-source Rocket League bot. Feel free to download the repository and test it yourself, but never republish it without permission of the owner! This bot uses the features of the RLBot framework to get its inputs and give its outputs. It has yet to be decided what kind of machine learning we are going to use to get that outputs, since we first want to try which ones are most effective.

On this wiki you can find info about the bot, instructions for how to setup your own bot, some information about the inputs from the bot, and later on probably a lot more!

### How our bot learns

This bot mainly learns from mimic. it tries to act the same way as other bots would. this is why we records games, recording games makes the data easier to manipulate, which is easier to train on. instead of having one game running in realtime, we can train on multiple games at the same time, with an unlimited control over pace, Giving impressive results in learning capacities.

If you want to train in a reinforcement maner, there is room for improvements. We aim for supervised learning first, because it gives us a baseline, where the bot can start reinforce and improve itself.

### Brief root presentation

There are multiples bot config files stored in root([saltie.cfg](https://github.com/inXS212/Saltie/blob/master/saltie.cfg), [saltie2.cfg](https://github.com/inXS212/Saltie/blob/master/saltie2.cfg), [saltieRNN.cfg](https://github.com/inXS212/Saltie/blob/master/saltieRNN.cfg), [saltiek.cfg](https://github.com/inXS212/Saltie/blob/master/saltiek.cfg), [tutor_bot.cfg](https://github.com/inXS212/Saltie/blob/master/tutor_bot.cfg),... ) because depending on which model you want to use there are different sets of parameters you would need to input.(layer numbers, layer size, is_learning, ...). 

All the code used by Saltie are stored in the [bot_code folder](https://github.com/inXS212/Saltie/tree/master/bot_code).

The [agents folder](https://github.com/inXS212/Saltie/tree/master/agents) contains bots you would train copying/record play-troughs.

Everything else is related to [RLBot](https://github.com/RLBot/RLBot), give it a look over there.

# Setup Instructions

_Since theses scripts include RLBot._
**will not work on Mac or Linux (RLBot only run on Windows)**

### Everybody

For this project you will need python3 : [page](https://www.python.org/download/releases/3.0/) ; [windows download](https://www.python.org/ftp/python/3.6.4/python-3.6.4.exe)

Make sure you have Tensorflow installed (CPU minimum, GPU recommended) : [page]() ; CPU => `pip install tensorflow` GPU => `pip install tensorflow-gpu`

for GPU make sure you have correct an NVIDIA Card and CUDA Driver up to date

If you have Tensorflow 1.5, use : CuDNN 7 ; CUDA 9

If Tensorflow < 1.5 : [CUDNN 6](https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v6/prod/8.0_20170307/cudnn-8.0-windows10-x64-v6.0-zip) ; [CUDA 8](https://developer.nvidia.com/cuda-80-ga2-download-archive)

Install requests: `pip install requests`

### Streamers

As you want your Chat to enjoy your stream, you might want to have cool graphs displaying statistics about the bot performances. for this you would need to :

install pyqtgraph : `pip install pyqtgraph`

Run the fancy graph in a separate window by running `python live_graph.py` from the livedata directory. This can be run before or after runner.py.

### Trainers

If you would like to train your own bot you will need to install tqdm for timing info

Install tqdm `pip install tqdm`


### Developers 

Most of us are using an IDE and starting the project at root level. The trainers are not at root level so an IDE is suggested to make it easier to run the trainers. If you run them and get an import error saying 'bot_code' does not exist an alternative option is to add the entire saltie directory to the python path.

# Running Instructions

_Refer to [RLBot](https://github.com/RLBot/RLBot/wiki/Setup-Instructions-(current)#running-bots) for Debuging and Running it_

* Start Rocket League
* Execute in your root, as admin `RLBot_Injector.exe` and wait for activation confirmation
* Then you can either start an exibition match with defined parameters or not (the next command will start one with default parameters)
* Execute in your root `python runner.py`
* Enjoy

As you run the RLBot runner.py, you will be recording data. We have a leaderboard exposing who exported the most replays, to have your name displayed on it, change in `rlbot.cfg` `[User Info] username = unknown` to your username.

check out your position on the [Saltie Leaderboard](http://saltie.tk:5000/)
