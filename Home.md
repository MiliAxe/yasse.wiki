Welcome to the yasse wiki!

This is a project intended for the Data Structure course at IUST.

# Code design
This project is designed to have a modular code design as much as possible. This may lead to a little bit of confusion when studying the code. In order to reduce this confusion a little bit more, this wiki tries to reduce this confusion a little bit.

# Modules

This project contains some modules that each tries to:
`Do one thing and do it well`

## [dataprocessor.py](https://github.com/MiliAxe/yasse/wiki/dataprocessor.py)
This module is responsible for extracting all the information needed from the raw data files.

## [searchengine.py](https://github.com/MiliAxe/yasse/wiki/searchengine.py)
This module is responsible for doing the required calculations for finding the most relevant sentences and documents.

## [visualizer.py](https://github.com/MiliAxe/yasse/wiki/visualizer.py)
This module is responsible for converting data to a visualizable format and plotting the converted format.

## argparser.py
This modules is responsible for defining the required CLI arguments for the program.

## jsonparser.py
This module is responsible for extracting the needed information for the test cases in the JSON file provided in the project.

## main.py
This module does the necessary communication between modules to give the output needed.

