## Introduction

LiveBoards allows real-time visualization of your data as events occur, using one single application. Events are published using a RESTful API and stored into an in-memory database loosely following a tabular format familiar from relational databases. Changes in the database are immediately picked up by the filter and aggregation pipelines, and results are calculated on-the-fly for every set of defined boards (views) to your data. Completed results, again, are immediately pushed to boards where visualizations are automatically updated, without the need for any interaction.

## Quick Start

**Note!** Examples for MacOS, Unix, & Linux.

### Requirements

- Make sure you have Java Development Kit version **17** or newer installed
- Make sure you have Apache Ant **1.10** or newer installed
- Make sure you have Apache Ivy **2.5** or newer installed (path to JAR file)

### Build

Clone this repository (and check out a specific version if needed):

```
$ git clone https://github.com/rtswstudio/LiveBoards
$ cd LiveBoards
```

Compile the code and create a distribution package:

```
$ ant clean
$ ant -lib [PATH_TO_IVY_JAR]
```

### Run

Start the application:

```
$ cd dist
$ sh ./run.sh
```

Or build and run using a Docker Image:

```
$ docker image build -t liveboards:0.1 .
$ docker run -p 8888:8888 liveboards:0.1
```

To quit, press `CTRL-C`.

### Check

Check that the application is up and running:

```
$ curl "http://localhost:8888/api/v1/health"
```
