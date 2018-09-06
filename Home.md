Welcome to the AtlasLearning wiki!

There I will demonstrate some of the features of the packages provided by this git.

First of all the main motivation for this whole project was to deepen the machine learning methods to the data of clusters in jets.

Those files focuses on getting an efficient way (in time, reproductibility and modularity) to train a neural network with keras + tensorflow using root TTrees as inputs.

For doing so, among the files attached to this github, two classes are implemented in process_clean_files.py.
root_path, that enables one to manage with entire directories of files to define processing operations on them and apply those operations.

clean_file_tree: that mainly operates on root trees inside files and which implementations comes on top of the TTree class of rootpy. its main purpose is to manage more intuitively the trees and to generate batches from these trees to feed a neural network in training as in testing.

Here i will put in light some of the mechanics of these classes:

# root_path class:
## Attributes:

directory: it is the path to the directory that one instance of the root_path class is attached to, and in which it will look for files of the later specified type.

output_dir: it is the path to the directory where all the preocessings on the files in directory will be stored

input_suffix: it is the extension of the files that one wants to access via an instance of root_path class

output_suffix: it is the extension in which one wants to write processed files.

tfiles: if the directory attribute is a path to a file: root_path.tfiles will store the path to the file,
       if the directory attribute is a path to a directory, root_path.tfiles will store all the instances of files that have a root_files.input_suffix extension in the directory

sizes: stores a dictionnary in the form {filename: size (in Gb on the hard disk) of the file}

totsize: stores the sum of all the sizes on hard disk of the files in root_path.tfiles

## Methods

root_path.preprocess_tree(input_treeName, output_treeName = None, output_fileName = None, max_clusters = 70, masking_length = 10)
Arguments:
input_treeName: string, name of the tree in the TFile
output_treeName: string, name of the tree created by the preprocessing
output_fileName: string, name of the output file
max_clusters: integer, better to choose a big value, it is a parameter that is present here only because of implementation limitations of rootpy
masking_length: integer, the length of the sequences of clusters that one wants to feed the neural net with.
will process a tree according to the TreeProcessing function (see TreeProcessing.py)
in its original state, among other variables, it will produce normalized clusters sequence variables with masking and


