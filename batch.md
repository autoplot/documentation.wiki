Purpose: describe usage of the Run Batch Tool

Audience: scientists

# Introduction

The Run Batch tool generates inputs to a script, and runs the script
with each value of the inputs. For example, suppose you have a process
you need to apply to each of the files of a two-spacecraft mission. It
would be nice to be able to run a script for each day and each
spacecraft of the mission, and this is what the "Run Batch" tool does.
It lets you select a list of inputs for a parameter, and the script is
run with each of those inputs as one long process. A second parameter
can be set as well, and each combination is then run (for example, each
day, each spacecraft).

To show an example suppose we have a pile of plot pngs and we want to
find the one with a black background. (Of course, the pngwalk tool could
be used for the task as well.) Here's a script that counts the number of
black or white pixels in an image:

```
tr= getParam( 'timerange', '2008-01-01', 'timerange to load' )
wb= getParam( 'color', 'white', 'the color to count', ['white','black'] )
ds= getDataSet( 'https://autoplot.org/data/pngwalk/product_$Y$m$d.png?channel=greyscale', tr )
if wb=='white': iwb=255 
else: iwb=0
r= where( ds.eq( iwb ) )
print r.length()
```

The batch tool can be used to used to run this on each image in a set of
files. In Autoplot, select \[menubar\]&rarr;Tools&rarr;Run Batch..., and then
in the GUI select the script
"https://github.com/autoplot/dev/blob/master/demos/2026/20260206/countColors.jy" and hit the
green play button. On the left window, the parameters of the script are
listed in the droplist. Select timerange, and then in the area below,
enter each timerange. Typically this would be copy-and-pasted, and there
is a context popup for generating lists. Right-click (or context click
on a Mac), and press "Generate". "Jan 2008" and "$Y-$m-$d" will enter in
the 31 intervals. Click the go button, and see that the console output
contains the pixel counts.

The following script parameter types are supported:

| Parameter Type | Supported | How                                                      |
| -------------- | --------- | -------------------------------------------------------- |
| resourceURI    | yes       | File Chooser Dialog allows selection of multiple files.  |
| enumeration    | yes       | Checkbox list allows selection of values to use.         |
| floats         | yes       | Dialog for creating linspace list (0.1,0.2,0.3,...,99.9) |

# Write PNG
The "Write" checkbox will write the canvas out to a PNG or PDF file.  The name of the file is controlled with a template
string, where each $x wildcard is replaced with the field value.  The number of "wildcards" must match the number of
parameters.  Time strings have slashes (/), spaces, and colons (:) replaced with underscores.

Some simple formatting controls are available as well.  These include:
* %d format the integer value
* %04d integer value is formatted into four characters with leading zeros.
* %06.3f floats are formatted with three decimal places.

# Other Use Cases

  - rename weblogs by the last date in the file
  - reformatting files
  - run IDL script for each day, using <a href="https://github.com/autoplot/dev/blob/master/rfe/sf/487/demoCallIDL.jy">adapter</a>.

# Export Results File

The results can be saved to a file, see File-\>"Export Results". Once
the file name FILE is set, the results will be written to FILE.pending
as the batch is run.

# multi argument

Since v2022a\_2 Autoplot allows either parameter to be a semicolon-separated list of
parameters, so that you can just run through a list of values.

For example, using the script
<https://github.com/autoplot/dev/blob/master/rfe/sf/772/script.jy>,

set the left box (param1) to "seed;red;green;blue" and then give it a
list of seed, red, green, and blue values, split by a semicolon:

```
0;200;200;0
1;0;200;200
2;0;100;200
3;200;100;0
4;100;200;0
0;100;200;100
1;100;0;100
2;100;0;200
```

This will set seed, red, green, and blue parameters for each step.

# .batch files
A batch file is a JSON text file with the base script URI and all the parameter values to run the script with.  This
can be saved and loaded in the Run Batch Tool, or run from the command line (v2026a_2) using the --runBatch command
line argument.  

The batch will be managed in memory, or if the --runBatchDirectory is set then the state of the batch job is written
to disk.  The jobs will be enumerated in the subdirectory "jobs" and as the batch is run (from the command line), they will
be moved from "jobs" to "pending" and then to "complete".  On filesystems where move (or rename) is an atomic operation 
(like with Linux and Mac, and modern Windows filesystems), multiple machines can work together to complete a batch job. 

# Multi-threaded runs
Processors can handle multiple tasks simultaneously, each task is done on a "thread".  When a processor is described as an
64-core processor, it means it can efficiently handle 64 tasks simultaneously.  (This simplifies things greatly, and note that
other tasks such as painting the canvas and take time too, not to mention other processes running on the machine.)  But
often you can run many jobs at the same time without any performance loss (per job).  So when running with the Run Batch Tool
it will ask how many threads to use, and for an eight-core CPU you might see if eight threads gives eight times speedup.  The
command line can also accept --runBatchThreads to explicitly control this, and the default is eight.  Note the Run Batch Tool
with multiple parameters does not support parallel execution, so save to a .batch file and run from the command line.

The command line argument --runBatchDirectory is the name of the directory where the batch is managed.  When this is created, empty
directories are created:
* <code>jobs</code> - text files forming a queue of jobs to perform.  
* <code>pending</code> - a batch processor has claimed a job and is performing the work.
* <code>completed</code> - a job has been run successfully.
* <code>exceptions</code> - jobs which raised an exception are put here.
* <code>stdout</code> - the standard output of each job.
* <code>images</code> - links to images created by the batch job. "testPngFilename" is used to set the template.

When the batch is started, the processor which set up the job is the "host".  It creates the file main.batch at the root of the batch
directory.  When this file exists already and jobs are found in the jobs directory, the batch processor is started in "guest" mode,
meaning it will start pulling jobs from the jobs directory to assist in the batch run.  In this way, many Autoplot processes on multiple
machines can cooperate to complete the batch job more quickly.  Note that the filesystem containing the run batch directory must support 
atomic moves, so that only one process will become custodian of any job.  All modern filesystems do.

If the file "shutdown.txt" is found in the directory, all guests and the host should quit processing soon.

Note job files in <code>completed</code> will have useful data about which batch processor and machine was used to complete the job.

As an example, on the U. Iowa campus we have a task where example plots of 65000 files need to be computed.  This is run on 8 machines on 16 threads each, completing the task in about an hour.

# What's To-Be-Done

This is a long-overdue facility written to solve a problem one day,
which turns out to be quite useful. As such, the feature set is still
incomplete and needs to be flushed out. New features include:

  - A GUI for writing the output file template.
  - Run Batch Tool will connect to Run Batch Directory and show status of the run.

Let us know ([1](https://groups.google.com/forum/#!forum/autoplot)) if
you have ideas for how to make this more effective\!

# See Also

HTML Tutorial:
http://autoplot.org/data/tutorials/20170223_runBatch/20170223_1231.html

