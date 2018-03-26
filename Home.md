Welcome to the Saltie wiki!

This will be the documentations for Saltie's code.
### Brief root presentation
There are multiples bot config files stored in root([saltie.cfg](https://github.com/inXS212/Saltie/blob/master/saltie.cfg), [saltie2.cfg](https://github.com/inXS212/Saltie/blob/master/saltie2.cfg), [saltieRNN.cfg](https://github.com/inXS212/Saltie/blob/master/saltieRNN.cfg), [saltiek.cfg](https://github.com/inXS212/Saltie/blob/master/saltiek.cfg), [tutor_bot.cfg](https://github.com/inXS212/Saltie/blob/master/tutor_bot.cfg),... ) because depending on which model you want to use there are different sets of parameters you would need to input.(layer numbers, layer size, is_learning, ...). 

All the code used by Saltie are stored in the [bot_code folder](https://github.com/inXS212/Saltie/tree/master/bot_code).

The [agents folder](https://github.com/inXS212/Saltie/tree/master/agents) contains bots you would train copying/record play-troughs.

Everything else is related to [RLBot](https://github.com/RLBot/RLBot), give it a look over there.

# Setup Instructions

_Since theses scripts include RLBot._
**will not work on Mac or Linux (RLBot only run on Windows)**

For this project you will need python3 : [page](https://www.python.org/download/releases/3.0/) ; [windows download](https://www.python.org/ftp/python/3.6.4/python-3.6.4.exe)

Make sure you have Tensorflow installed (CPU minimum, GPU recommended) : [page]() ; CPU => `pip install tensorflow` GPU => `pip install tensorflow-gpu`

for GPU make sure you have correct an NVIDIA Card and CUDA Driver up to date

If you have Tensorflow 1.5, use : CuDNN 7 CUDA 9

If Tensorflow < 1.5 : [CUDNN 6](https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v6/prod/8.0_20170307/cudnn-8.0-windows10-x64-v6.0-zip) [CUDA 8](https://developer.nvidia.com/cuda-80-ga2-download-archive)

Install requests: `pip install requests`
