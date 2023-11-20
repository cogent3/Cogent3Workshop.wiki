In this section, we will take a close look at the data obtained from a publication. The first two parts will introduce the background behind data wrangling and the issue of unexpected file format. All these experiences will then be secured in the last part by using Cogent3 Apps.

# Aims of the data sampling

  - the nature of the problem

    In my study, the published data sets were required for developing my novel model-based measure for phylogenetic inference limit. Divergent sequences in these published data have been curated to develop the measure of site-saturation (paper URL: https://pubmed.ncbi.nlm.nih.gov/34508605/). It was believed that the statistical test associated with this measure could detect the limit of inference. Therefore, I want to investigate the relationship between my measure of the limit of inference and the site-saturation measure using the same data sets in the paper provided. 


       
  - the information required
  
     The original data sets cited in the above paper are necessary to inspect the behaviours of the published site-saturation measurement and mine. In order to reveal the distribution of site-saturation measurement extensively, I want data sets spanning in a gradient of site-saturation. 

      <img width="600" alt="image" src="https://github.com/cogent3/Cogent3Workshop/assets/88304818/047e4423-11c4-4d07-b5db-475a94d1629c">



     Each data set consists of alignments of different, homologous genes. To link two measures, the alignment for a single locus and the corresponding site-saturation measure are needed in the files below:  

      1. Compressed file of alignments -- for developing the novel model-based measure of the phylogenetic inference limit. In the next part, I will demonstrate how to read this file and tackle the unexpected format indicated by the file extension. Consequently, the phylogenetic models can be estimated based on these alignments, which makes the development of the phylogenetic method possible.  
      
         <img width="600" alt="image" src=https://github.com/cogent3/Cogent3Workshop/assets/88304818/49380f17-341f-40a9-9ac3-cab8f191eab9)>

         

      2. Statistics of site-saturation -- the existing measure of site-saturation. The retrieving will not be covered in this demonstration.  
      

# Parsing the alignments files     

  - The properties of alignments files 
    - Alignment formats are inconsistent across different studies. (e.g. fasta, NEXUS, Phylip) 
    - For one study, alignments of each locus are stored in the same format. 

  - The difficulty when parsing the data

      Some files did not follow the definition of formats indicated by the file extension. Take the Phylip format as an example:   

    - strict Phylip format definition (from [PHYLIP documentation](http://home.cc.umanitoba.ca/~psgendb/doc/Phylip/main.html#description)):  
        - begins with a line indicating the number of taxa and sequence length 
        - restricts 10 characters for the taxa names with blanks filled
        - the sequence can continue for more than one line
        
    - an example of bad Phylip  😞😢😭
       
      <img width="400" alt="image" src=https://github.com/cogent3/Cogent3Workshop/assets/88304818/967e06fa-c5ac-457f-b5ed-aff8f0f0473f>


        - more characters for the taxa names with blanks  
        Hence, an error message will be reported when running the strict Phylip parser.  
  

# Demo for parsing bad Phylip by creating a Cogent3 App
  To achieve the workflow in section 2, we need a customised function to load the bad Phylip formats. After that, the phylogenetic models can be estimated on all alignments sequentially by the feature of the Cogent3 App.
 
  An instance of a study is here: [phy_data.zip](https://github.com/cogent3/Cogent3Workshop/files/13385311/phy_data.zip)


- [ ] Step1: Write Python function to read relaxed Phylip format with key components:

   1.  read the first line to get the indicated num. taxa and seq. length
   2. read taxa names preceding the first several lines
   3. concatenate the sequences following the names

- [ ] Step2: Wrap the function into C3 App, by using the decorator `@define_app(app_type=LOADER)`.
   
     The script can be downloaded here: [parse_bad_phylip.py.zip](https://github.com/cogent3/Cogent3Workshop/files/13387310/parse_bad_phylip.py.zip)

- [ ] Step3: Construct the whole phylogenetic analysis with the composable apps. 


```
from cogent3 import open_data_store, get_app

in_dstore = open_data_store("data/phy_data.zip", suffix="phy", mode="r") # change "data/phy_data.zip" to your data path 

out_dstore = open_data_store("data/outdb.sqlitedb", mode="w") # "data/outdb.sqlitedb" where your data base for output are 


# the way to construct the prior trees for each locus
dist_cal = get_app("fast_slow_dist", fast_calc="paralinear", moltype="DNA")
est_tree = get_app("quick_tree", drop_invalid=False)
calc_tree = dist_cal + est_tree

loader = load_bad_phylip() # your customised cogent3 app
model = get_app("model", "GTR", tree_func = calc_tree) # the phylogenetic modeller 
writer = get_app("write_db", data_store=out_dstore) # the function to write estiamtions into data base. 

# construct the whole process of the phylogenetic analysis 
process= loader + model + writer
process.apply_to(ds[:5]) # fine to change the number it applied to 

     
```   