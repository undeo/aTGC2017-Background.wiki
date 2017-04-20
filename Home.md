BACKGROUND ESTIMATION

This script creates the Pdfs for the background contributions and extracts the alpha function for the W+jets background. All input files are here: `/afs/cern.ch/work/c/crenner/public/InputRootFiles/Background`.  

use CMSSW_5_3_32 (needs `ROOT 5.32/00`)

clone the repository with  
`git clone https://github.com/undeo/aTGC2017-Background.git`  
you first have to combine the originally created background trees using  
`root -l Modify_tree.cc`  
which has to be executed inside the folder containing the old trees, i.e. `samples_76X_12July2016_v3`. It creates one TTree per background component and channel which are stored in `InputTrees/el` or `InputTrees/mu`.  

run the main script with  
    `python prepare_bkg_oneCat.py -b --channel el --readtrees`  
        `-b`:             batch mode  
        `-c`:             channel (el or mu)  
        `--readtrees`:    read the TTrees and save to RooDataHists (only needed once per channel)  

plots are saved in      `plots_{channel}_HPV_900_3500`  
the workspace is saved in   `cards_{channel}_HPV_900_3500`   
the workspace has to be copied to the `Input` folder in the directory of the signal estimation script

new PDFs can be added in PDFs/HWWLVJRooPdfs.cxx, which has to be compiled in `ROOT` using (in this order)  
    `.L PdfsDiagonalizer.cc+`  
    `.L Util.cxx+`  
    `.L hyperg_2F1.c+`  
    `.L HWWLVJRooPdfs.cxx+`  
