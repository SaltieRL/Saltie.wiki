To get this bot better we need your help! You can collect data yourself by following the steps down below, and with doing so you will help us out a lot! IF you encouter any errors or such, please have a look at the error solving page, or join the discord if it didnt help you out!

Here are the steps, they are better explained beneath this summation
1. Download python
2. Get in the command prompt, Download tensorflow, Download requests
3. Pull the master repo
4. Download config.py from the #replays channel on the discord
5. Run Rocket League
6. Run RLBot_Injector.exe
7. Get to team selection of an unlimited match
8. Edit rlbot.cfg and add your username so you get credit for uploading!
9. Run runner.py
10. Don't turn your pc off ;)

## Download Python
Please make sure to download python 3. Download links can be found here: 
[Windows](https://www.python.org/downloads/windows/)

## Install Tensorflow + Requests
To get in command prompt:
Type `cmd` in the search bar of Windows and execute it (you might need to execute as administrator).

### Installing Tensorflow
Here are detailed instructions for installing tensorflow on windows

[Tensorflow setup For Windows](https://www.tensorflow.org/install/install_windows)

#### Install Tensorflow CPU version
If you don't own a NVIDIA GPU, you can download the cpu version through:
`pip install tensorflow`

#### Install Tensorflow GPU version
_Using a GPU is not necessary for this project. Everything can be run on the CPU as it is not training the bot while playing._

If you have a NVIDIA GPU and you have a tensorflow version <1.5 you will need:

- [CuDNN 6 for Windows 10](https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v6/prod/8.0_20170307/cudnn-8.0-windows10-x64-v6.0-zip)

- [CUDA 8 for Windows 10](https://developer.nvidia.com/cuda-80-ga2-download-archive)

Note: CuDNN 7+ does not currently work

Note: CUDA 9+ does not currently work

If you have Tensorflow 1.5 You can use:
CuDNN 7
CUDA 9

After installing both, execute this in CMD:
`pip install tensorflow-gpu`
### Install Requests

Install requests:
`pip install requests`

## Pull the master repo
Should be self-explanatory, if not, just [click here](https://github.com/RLBots/Saltie), press the green button over there, download the zip and extract it.

## Download the config.py
This file is needed to upload everything to the server, you can download it at the #replays channel in the [Discord server](https://discord.gg/aCHWD3E). Place it in the same folder as `RLBot.dll` and `saltie.py`.

## Open up Rocket League 

Open up Rocket League and go to the team selection for an unlimited exhibition match. Then, run `RLBot_Injector.exe` and wait until it says `Activated`. It should be instantaneous.

## Run the bot

Open up CMD and **make sure to `cd` into the directory with `runner.py`**. If you want to run a CMD prompt in the folder, hold shift and right click in Saltie's directory and click "Open command prompt here". This will automatically open up a command prompt in the correct folder.

Then, run `python runner.py` and it should automatically run the bot and upload data to our servers. Thanks for contributing! Check out the leaderboard and see how you stack up.


### Optional
#### Streamers
For streamers of the bot to get the fancy graphs you must install pyqtgraph

`pip3 install pyqtgraph`

`pip3 install PyQt5`

Run the fancy graph in a separate window by running 'python live_graph.py' from the livedata directory. This can be run before or after runner.py.

#### Trainers
If you would like to train your own bot you will need to install tqdm for timing info

`pip3 install tqdm`

You will also need tensorflow version 1.5

Most everyone is using an IDE and starting the project at the root level.  The trainers are not at the root level so an IDE is suggested to make it easier to run the trainers.  If you run them and get an import error saying 'bot_code' does not exist an alternative option is to add the entire saltie directory to the python path.