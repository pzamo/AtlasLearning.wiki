Welcome to the AtlasLearning wiki!

There I will demonstrate some of the features of the packages provided by this git.

First of all the main motivation for this whole project was to deepen the machine learning methods to the data of clusters in jets.

Those files focuses on getting an efficient way (in time, reproductibility and modularity) to train a neural network with keras + tensorflow using root TTrees as inputs.

For doing so, among the files attached to this github, two classes are implemented in process_clean_files.py.

1. root_path, that enables one to manage with entire directories of files to define processing operations on them and apply those operations.

2. clean_file_tree: that mainly operates on root trees inside files and which implementations comes on top of the TTree class of rootpy. its main purpose is to manage more intuitively the trees and to generate batches from these trees to feed a neural network in training as in testing.

Here i will put in light some of the mechanics of these classes:

# root_path class:
## Attributes:

* directory: it is the path to the directory that one instance of the root_path class is attached to, and in which it will look for files of the later specified type.

* output_dir: it is the path to the directory where all the preocessings on the files in directory will be stored

* input_suffix: it is the extension of the files that one wants to access via an instance of root_path class

* output_suffix: it is the extension in which one wants to write processed files.

* tfiles: if the directory attribute is a path to a file: root_path.tfiles will store the path to the file,
       if the directory attribute is a path to a directory, root_path.tfiles will store all the instances of files that have a root_files.input_suffix extension in the directory

* sizes: stores a dictionnary in the form {filename: size (in Gb on the hard disk) of the file}

* totsize: stores the sum of all the sizes on hard disk of the files in root_path.tfiles

## Methods

### root_path.preprocess_tree(input_treeName, output_treeName = None, output_fileName = None, max_clusters = 70, masking_length = 10)

will process a tree according to the TreeProcessing function (see TreeProcessing.py)
in its original state, among other variables, it will produce normalized clusters sequence variables with masking and normalization applied.

**Arguments**:

* input_treeName: string, name of the tree in the TFile

* output_treeName: string, name of the tree created by the preprocessing

* output_fileName: string, name of the output file

* max_clusters: integer, better to choose a big value, it is a parameter that is present here only because of implementation limitations of rootpy

* masking_length: integer, the length of the sequences of clusters that one wants to feed the neural net with.



### root_path.create_batches(batch_size = 3)

Will create batches to parallelize the processing of data

**Arguments**:

* batch_size: float, the size in Gb of the batches wanted.

### root_path.process_with_script(script, on_cc = False, name = None, ressources = None, queue = None, log_dir = None)

Will send batches of files that are in root_path.tfiles to be processed with a custom script

**Arguments**:

* on_cc: to be continued, the idea is that it is a boolean to be able to use this method on another machine than those of the cc, maybe unnecessary.

* name: string, the name of the jobs to be sent

* ressources: string, in standard ressources requirement format, querying for the ressources to be used by the jobs

* queue: string, the name of the queue the jobs are to be sent on

* log_dir: string, path to the directory the logs are to be sont on, if None the logs will be sent on /home/ directory

### root_path.file_generator(chunksize = 1000, fit = False, treename = 'PreprocTree')

A method that returns a generator that yields chunks of data, it is useful to not load the entire dataset in memory, which is a thing that you should not do, and will not even be able to in general.

**Arguments**:

* chunksize: int, only useful if the input_suffix is '.csv', it is the size of the sample that the generator will yield at each call

* fit: Boolean, if True, the generator will yields batches in an infinite loop, which permits to train a model on many times the same data. if False the generator will yield one time every chunk of data then raise StopIteration (see generators python)

* treename: string, the name of the tree in tfiles to yield data from.



# clean_file_tree class.

## Attributes:

* branches: numpy dtype, an array with the names and types of all the variables in the tree

* ENTRIES: integer, number of events in the tree

* vars_dic: dictionnary, a dictionnary of type: {'scalar': [...], 'tuple': [...]}. in 'scalar' are stored the scalar variables, and in 'tuple' are stored all the variables that are tuples or ntuples.

* tree: ROOT.TTree, stores the root tree.

* MAX_ENTRIES: integer, maximum number of event per batch. useful for dividing any processing into batches

* MAX_SIZE: float, maximum size of file (in GB). useful to divide any processing into batches

## Methods

### clean_file_tree.array_generator(self, chunk_size, branches = None, as_df = False)

### clean_file_tree.write_csv

### clean_file_tree.batching_jobs

### clean_file_tree.job_definition




