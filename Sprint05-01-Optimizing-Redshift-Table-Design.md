[Improving Performance with DistKey Sortkey](https://github.com/Jeremy-Tian/Data-Lake/blob/master/Screen%20Shot%202020-08-09%20at%202.04.59%20PM.png)

Code:

%load_ext sql

from time import time

import configparser

import matplotlib.pyplot as plt

import pandas as pd

config = configparser.ConfigParser()
config.read_file(open('dwh.cfg'))
KEY=config.get('AWS','key')
SECRET= config.get('AWS','secret')

DWH_DB= config.get("DWH","DWH_DB")
DWH_DB_USER= config.get("DWH","DWH_DB_USER")
DWH_DB_PASSWORD= config.get("DWH","DWH_DB_PASSWORD")
DWH_PORT = config.get("DWH","DWH_PORT")
