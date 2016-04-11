# **Snowball gene assembler**

ALGORITHM DESCRIPTION

http://arxiv.org/abs/1510.03923 (preprint)

LICENSE

GNU General Public License version 3 (http://www.gnu.org/licenses/).

(some python modules may have less restrictive license)

SYSTEM REQUIREMENTS
* Linux or OS X (tested on: OS X 10.10.5, Ubuntu 14.10, Debian 7.8)
* Python 2.7, biopython
* HMMER 3 (http://hmmer.janelia.org, tested with HMMER 3.0)

MINIMUM HARDWARE REQUIREMENTS
* 1 CPU (but use as many as you can)
* 4GB RAM (typically 1-4GB per CPU)

DATABASE
* Pfam profile HMMs can be downloaded from: http://pfam.xfam.org
* Tested with Pfam v27, the decompressed `Pfam-A.hmm file`
* Amphora 2 profile HMMs can be downloaded from: https://github.com/martinwu/AMPHORA2/tree/master/Marker
* The program was tested with the following Amphora 2 profile HMMs: dnaG, infC, pgk, rpoB, tsf, frr, nusA, pyrG, rpmA, smpB, rpsC, rpsI, rpsK, rpsS, rpsB, rpsE, rpsJ, rpsM, rplA, rplB, rplC, rplD, rplE, rplF, rplK, rplL, rplM, rplN, rplP, rplS and rplT.
* To use several profile HMMs, please concatenate all respective HMM files and run Snowball with a single HMM file. 

INSTALLATION
* Install Python, biopython, HMMER (if not already available)
* Download the latest version of _Snowball_ from: https://github.com/algbioi/snowball/releases (click on `snowball_1_1.tar.gz`)
* Decompress the downloaded file (e.g. `tar -zxvf snowball_1_1.tar.gz`)
* Let `$INSTALL_DIR` be the directory that contains the `algbioi` directory that you just decompressed. 
* Set the `PYTHONPATH` variable:
 
`export PYTHONPATH=$INSTALL_DIR:$PYTHONPATH`

BENCHMARK DATASETS

https://figshare.com/articles/Snowball_benchmark_datasets/3124909 (10.6084/m9.figshare.3124909)

RUNNING _Snowball_

* Run _Snowball_ with `-h` to learn all available parameters: 

`python $INSTALL_DIR/algbioi/ga/run.py -h`

* For instance, you could run _Snowball_ with parameters: 

`python $INSTALL_DIR/algbioi/ga/run.py -f pair1.fq.gz -s pair2.fq.gz -m Pfam-A.hmm -i 225`

Note

* Although this software has been thoroughly tested, please report any issue, by creating an _Issue_ on the download site. 
* The tool is being further evaluated.