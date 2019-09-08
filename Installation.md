# Installation

There is no installation script at this time, so you will need to clone the
GitHub repository. The recommended location to clone the repo to is
`/opt/mqttany`, these instructions will assume this location.

<br>

1.  We need to make sure Python 3 and PIP are installed.
    ```shell
    sudo apt-get install python3 python3-pip
    ```

2.  Now we will change to the download directory and clone the repo. Replace
    `VERSION` with the version you want to download (ex `v0.5.0`).

    ```shell
    cd /opt
    git clone -b VERSION https://github.com/CrazyIvan359/mqttany.git
    cd mqttany
    ```

3.  Next we need to make sure all of the requirements to run MQTTany are met.

    ```shell
    pip3 install -r requirements.txt
    ```

4.  Lastly we need to copy the configuration file to where MQTTany expects it.
    You can also specify a configuration file when launching MQTTany if you want,
    run `mqttany.py -h` for more information.

    ```shell
    sudo mkdir /etc/mqttany
    sudo cp mqttany/config/mqttany.yml /etc/mqttany/mqttany.yml
    ```

Check out the module pages for details about the settings for each module.
Only modules with a section in the configuration file will be loaded.
