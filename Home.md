## Welcome to the Saltie wiki!

_This will be the documentations for Saltie's code._

Our purpose is to make an open-source framework to enable the creation of Rocket League bots using machine learning. Feel free to download the repository and test it yourself, but never republish it without permission of the owner! This framework uses the features of RLBot to get its inputs and give its outputs. As there is no consensus as to the best way to train a machine learning bot for Rocket League, multiple avenues are currently being explored.

On this wiki you can find info about the framework, instructions for how to set up your own bot, some information about the inputs from the bot, and later on probably a lot more!

### How our bot learns

This bot mainly learns through mimicry. It learns to play Rocket League by learning to output the same controls as other bots. Thus, we record games where other bots play against each other to obtain sufficient training data. Recording games also makes the data easier to manipulate (such as if new features were made based on existing ones). Instead of having one game running in realtime, Saltie trains on multiple games simultaneously, hugely improving its learning capacities.

If you want to train in a reinforcement manner, Saltie's framework provides a good start for integration with RLbot. Supervised learning is the current priority because it gives us a baseline, from which the bot can start improving itself.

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

Make sure you have Tensorflow installed (CPU minimum, GPU recommended) : [page](https://www.tensorflow.org/install/install_windows) ; CPU => `pip install tensorflow` GPU => `pip install tensorflow-gpu`

If using the GPU version, make sure you have a supported NVIDIA Card and that your CUDA Driver up to date.

If you have Tensorflow 1.5, use : CuDNN 7 ; CUDA 9

If Tensorflow < 1.5 : [CUDNN 6](https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v6/prod/8.0_20170307/cudnn-8.0-windows10-x64-v6.0-zip) ; [CUDA 8](https://developer.nvidia.com/cuda-80-ga2-download-archive)

Install requests: `pip install requests`

### Streamers

You can get cool graphs displaying statistics about the bot performances (to make up to your viewers for making them endure you). To display these graphs, you will need pyqtgraph.

Install pyqtgraph: `pip install pyqtgraph`

Run the fancy graph in a separate window by running `python live_graph.py` from the livedata directory. This can be run before or after runner.py.

### Trainers

If you would like to train your own bot you will need to install tqdm for timing info.

Install tqdm: `pip install tqdm`


### Developers 

Most of us are using an IDE and starting the project at root level. The trainers are not at root level so an IDE is suggested to make it easier to run the trainers. If you run them and get an import error saying 'bot_code' does not exist an alternative option is to add the entire saltie directory to the python path.

# Running Instructions

_Refer to [RLBot](https://github.com/RLBot/RLBot/wiki/Setup-Instructions-(current)#running-bots) for Debugging and Running it_

* Start Rocket League
* Execute `RLBot_Injector.exe`(in the root folder) as admin. A window should pop up confirming activation.
* Then you can either start an exhibition match, optionally with defined parameters 
* Execute `python runner.py` in your root folder. This runs Saltie with the default parameters.
* Enjoy

As you run `runner.py`, you will record and upload data. We have a leaderboard showing who has created the most replays. To have your name displayed on it, change `[User Info] username = unknown` in `rlbot.cfg` to your desired username.

Check out your position on the [Saltie Leaderboard](http://saltie.tk:5000/)
