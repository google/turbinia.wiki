## Install Instructions
Basic installation steps (very rough for now)

* Install virtualenv
  * sudo apt-get install python-virtualenv
* Create and activate Virtualenv
  * virtualenv turbinia-env && . turbinia-env/bin/activate 
* Install google-cloud-sdk: https://cloud.google.com/sdk/docs/quickstart-linux
* Run 'gcloud auth login' (may require you to copy/paste url to browser).  This
  currently uses your users cloud oauth, but we will move to service accounts
  later.
  * Or run 'gcloud auth application-default login'
* sudo apt-get install liblzma-dev
* pip install --upgrade pip 
* pip install --upgrade google-api-python-client
* git clone https://github.com/google/turbinia.git
* curl -O https://raw.githubusercontent.com/log2timeline/plaso/master/requirements.txt
* pip install -r requirements.txt
* pip install psq
* Copy and update Turbinia config (can either put into ~/.turbiniarc or just keep the copy in turbinia/config/turbinia_config.py)