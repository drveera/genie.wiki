1. download and install anaconda python 3.6 version (https://www.continuum.io/downloads)
   
 1a. add certificate `conda config --set ssl_verify /com/etc/ssl-proxy-cert.pem` (this is only for ipsych users)

2. create a new project (give some name for example `smake`) for python=3.6 (`conda create -n smake python=3.6 anaconda`)

3. download snakemake repository (https://bitbucket.org/snakemake/snakemake/downloads/)

4. activate your project `source activate smake`

5. install by `python setup.py install`

6. install docopt `conda install docopt`

