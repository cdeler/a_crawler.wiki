To prepare your local dev env you should folow these steps:

install virtualenv, pip and python3-dev. On Ubuntu you might do something like this:
```
sudo apt install python-pip python-virtualenv python3-dev
```

create your own virtual environment:
```
# run in from the project directory
virtualenv -p python3 ACR
source ACR/bin/activate
pip install -r crawler/requirement.txt
```

Now you are able to execute the crawler: ```python crawler/crawler1.py```