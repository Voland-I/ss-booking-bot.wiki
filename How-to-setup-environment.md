Clone project repository:
`$ git clone https://github.com/Voland-I/ss-booking-bot.git`

To create virtual environment for the project you can use [virtualenv](https://virtualenv.pypa.io/en/latest/userguide/) tool:

```
<some/working/dir>$ virtualenv <env_name>
<some/working/dir>$ source <some/working/dir/env_name/bin/activate
```

When environment activated you need to install all requirenments:

```
$ python -m pip install --upgrade pip !? 
$ pip3 install -r requirements.txt
```

Then you have install [Microsoft Bot Framework Emulator](https://github.com/microsoft/BotFramework-Emulator)

To run bot localy open terminal and enter next commands:
```
<project/root/dir>$ export FLASK_APP=application.py
<project/root/dir>$ export FLASK_ENV="development" - optionally (it's command set development mode)
<project/root/dir>$ flask run
```
Open bot in emulator.
