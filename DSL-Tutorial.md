# DSL Tutorial
DSL is a tool that allows game authors to write games on the Chiventure engine, without necessarily understanding and learning all of the syntax and formatting associated with WDL files. Instead, game authors write largely in plain text and the DSL module generates the WDL file for them. 

In this tutorial, we will make and run a game using the DSL tools provided.

## Setup
Before we can run DSL files, we will need to set up the environment. This tutorial will assume that we are using the Linux CS Machine, and more information on how to set up the environment on a personal machine can be found in the README.

First make sure your working directory is set to chiventure/src/dsl. 
Next we install the environment with 

```conda env create -f conda_environment.yml```

This command will likely take a little bit to run to completion. Afterwards, when we are ready to convert a DSL file to WDL, we run:
```conda activate cs220-dsl```

## Writing a DSL File
Writing a DSL File
While more simple than WDL files (which follow json format), there are still syntax patterns and rules to follow when writing a DSL file.

Let’s consider the following example, and see how we can convert it to DSL.


