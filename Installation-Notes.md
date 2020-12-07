# Notes on creation process for image asm-ngs-workshop

## Create VM 

Created workshop-ubuntu VM with ubuntu 20.04
    - with GUI (currently e2-medium for setup)

## OS and general purpose installation commands 

I installed these as I went along, many may not be necessary, but made the working environment nicer for me to work in interactively (e.g., unminimize, visidata, vim, tmux). 

```bash
    sudo unminimize # gets a bunch of stuff including man pages since first image was accidentally minimal Ubuntu
    sudo apt update
    sudo apt install vim
    sudo apt-get install build-essential
    sudo apt-get install autotools-dev 
    sudo apt-get install libicu-dev 
    sudo apt install libboost-dev
    sudo apt install libxml2-utils tmux
    sudo apt install libbz2-dev
    sudo apt install visidata
    sudo apt install python3-q-text-as-data
```

These are for the default shell setup:
```bash
    sudo bash -c 'echo "export HISTCONTROL=ignoredups" >> /etc/skel/.bashrc'
    sudo bash -c "echo \"alias ll='ls -ltrF'\" >> /etc/skel/.bashrc"
    sudo bash -c "echo 'export PATH=\$HOME/bin:\$PATH' >> /etc/skel/.bashrc"
    wget https://raw.githubusercontent.com/evolarjun/scripts/main/d2l
    wget https://raw.githubusercontent.com/evolarjun/scripts/main/d2f
    sudo mv d2l d2f /usr/local/bin
    sudo chmod 755 /usr/local/bin/d2l /usr/local/bin/d2f
    # I later copied the scripts to /etc/skel/bin
```

## Install google cloud sdk
```bash
        echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
        sudo apt-get install apt-transport-https ca-certificates gnupg
        curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
        sudo apt-get update && sudo apt-get install google-cloud-sdk
    # Make sure compute, storage, Cloud life sciences, and Genomics apis are enabled 
```

## Install GSFuse
Allows mounting buckets like a directory, we didn't use this for the workshop
```bash
    export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s`
    echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list
    curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install gcsfuse
#   this should probably be for the students to do. Will need to be done for every user
#   Could be added to startup scripts
#     mkdir bucket
#     gcsfuse pathogen-workshop-aprasad bucket
```

## Install readfinder
ReadFinder is from https://github.com/morgulis/ReadFinder

```bash
    # Install boost
        sudo apt-get install libboost-dev
    # Install NGS
        sudo apt-get install git
        sudo apt-get install gcc  # doesn't make g++ link ?!?
        cd /usr/bin
        sudo ln -s gcc g++
        cd /usr/share
        sudo bash # to make things easier
            mkdir -p NGS/ngs-src NGS/ngs NGS/vdb-src NGS/vdb NGS/build
            pushd NGS/ngs-src
            git init
            git remote add -f origin https://github.com/ncbi/ngs.git
            git config core.sparseCheckout true
            echo "ngs-sdk" >> .git/info/sparse-checkout
            git pull origin master
            cd ngs-sdk
            ROOT=/usr/share
            ./configure --prefix=$ROOT/NGS/ngs --build-prefix=$ROOT/NGS/build
            make
            make install
            # Installing libraries to /usr/share/NGS/ngs/lib64
			# installing 'libngs-sdk.so.2.10.8'... success
			# installing 'libngs-c++.a.2.10.8'... success
			# installing 'libngs-adapt-c++.a.2.10.8'... success
			# Installing includes to /usr/share/NGS/ngs/include
			# Installing examples to /usr/share/NGS/ngs/share
			# Updating /usr/include/ngs
			# Updating /etc/profile.d/ngs-sdk.[c]sh
			# Use $NGS_LIBDIR in your link commands, e.g.:
				  # ld -L$NGS_LIBDIR -lngs-sdk ...
            exit

    # install ncbi-vdb
        pushd $ROOT/NGS/vdb-src
        git clone https://github.com/ncbi/ncbi-vdb.git
        cd ncbi-vdb
        sudo ./configure --prefix=$ROOT/NGS/vdb --build-prefix=$ROOT/NGS/build --with-ngs-sdk-prefix=$ROOT/NGS/ngs
        sudo make
        sudo make install
        ...
		# Installing includes to /usr/share/NGS/vdb/include
		# Installing configuration files to /etc/ncbi
		# Updating /usr/include/ncbi-vdb
		# Updating /etc/profile.d/ncbi-vdb.[c]sh
		# Use $NCBI_VDB_LIBDIR in your link commands, e.g.:
		# ld -L$NCBI_VDB_LIBDIR -lncbi-vdb ...
		# Please add /usr/share/NGS/vdb/lib64 to your LD_LIBRARY_PATH, e.g.:
		# export LD_LIBRARY_PATH=/usr/share/NGS/vdb/lib64:$LD_LIBRARY_PATH
		# Use /usr/share/NGS/vdb/lib64 in your link commands, e.g.:
		# export NCBI_VDB_LIBDIR=/usr/share/NGS/vdb/lib64
		# ld -L$NCBI_VDB_LIBDIR -lncbi-vdb ...

    # Install ReadFinder
		sudo mkdir -p $ROOT/readfinder/build
        pushd $ROOT/readfinder
        sudo git clone https://github.com/morgulis/ReadFinder
        cd build
        sudo NGS_ROOT=$ROOT/NGS/ngs VDB_ROOT=$ROOT/NGS/vdb cmake -DENABLE_NGS=static -DCMAKE_BUILD_TYPE=Release ../ReadFinder/src
        sudo make
        # Add /usr/share/readfinder/build/readfinder/ to path
        sudo bash -c "echo 'export PATH=\$PATH:/usr/share/readfinder/build/readfinder/' >> /etc/skel/.bashrc"
```

## Install SRA toolkit 
```bash
    cd
    wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.10.8/setup-apt.sh
    sudo bash setup-apt.sh
    ### Please 'source /etc/profile.d/sra-tools.sh' to setup your path
    ### To configure vdb-config --interactive
    ### Get credentials.json and add them to the vdb-config --interactive
    fastq-dump --stdout -X 2 SRR13013253 # to test
```

## Install elastic-blast
```bash 
    curl -sO https://storage.googleapis.com/elastic-blast/release/0.0.16/elastic-blast
    curl -sO https://storage.googleapis.com/elastic-blast/release/0.0.16/elastic-blast.md5
    md5sum -c elastic-blast.md5
    chmod +x elastic-blast
    sudo mv elastic-blast /usr/local/bin
    elastic-blast --version
    sudo apt-get install -yq python3-distutils
    sudo apt-get install kubectl
```


## BigQuery
```bash
    # Should be installed with gcloud sdk
    # need to run gcloud auth login process to use
    ### gcloud auth login
    bq show bigquery-public-data:samples.shakespeare
```


## Skesa
```bash
    git clone https://github.com/ncbi/SKESA
    cd skesa
    make
    sudo cp gfa_connector kmercounter skesa /usr/local/bin
```

## Install AMRFinderPlus (outside of bioconda)
```bash
    # Install blast hmmer libcurl curl 
        sudo apt-get install -y hmmer ncbi-blast+ git libcurl4-openssl-dev curl
    git clone https://github.com/ncbi/amr.git
    cd amr
        make
        ./amrfinder -u
        make test
        sudo make install
        amrfinder -u
    cd ..
```

## samtools
```bash
    sudo apt-get install samtools
```

## pyfaidx
```bash
    curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
    sudo python3 get-pip.py
    sudo pip install pyfaidx
```


## Install docker
```bash
    sudo apt-get update
    sudo apt-get install     apt-transport-https     ca-certificates     curl     software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo apt-key fingerprint 0EBFCD88
    sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
        $(lsb_release -cs) \
        stable"
    sudo apt-get update
    sudo apt-get install docker-ce
    sudo docker run hello-world
    sudo usermod -a -G docker aprasad
    sudo adduser klimke docker
    ### NOTE we will need to add any users to group docker
    sudo vim /etc/adduser.conf
# Set EXTRA_GROUPS="docker"
# and ADD_EXTRA_GROUPS=1
```


## Install dsub
```bash
    git clone https://github.com/DataBiosphere/dsub.git
    cd dsub
    sudo python setup.py install
    gcloud auth application-default login # to use
```


## google cloud life sciences API already enabled
Just test to make sure it's working since it should have been installed with the google cloud tools.
```bash
    # test google cloud life sciences
    export BUCKET=gs://ncbi-pd-amr-life-sciences
    gsutil mb ${BUCKET}
    gcloud beta lifesciences pipelines run \
        --regions us-east1 \
        --command-line 'samtools index ${BAM} ${BAI}' \
        --docker-image "gcr.io/genomics-tools/samtools" \
        --inputs BAM=gs://genomics-public-data/NA12878.chr20.sample.bam \
        --outputs BAI=${BUCKET}/NA12878.chr20.sample.bam.bai
    gcloud beta lifesciences operations wait 14774024116059224834
    gsutil ls ${BUCKET}
    # clean up
    gsutil rb ${BUCKET}
```


## MUMmer
```bash
    sudo apt-get install fig2dev gnuplot xfig
    cd 
    # https://github.com/mummer4/mummer
    wget https://github.com/mummer4/mummer/releases/download/v4.0.0rc1/mummer-4.0.0rc1.tar.gz
    tar xvfz mummer-4.0.0rc1.tar.gz
    cd mummer-4.0.0rc1
    ./configure
    make
    sudo make install
    # update LD_LIBRARY_PATH
    sudo bash -c "echo 'export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:/usr/local/lib' >> /etc/skel/.bashrc"
```

##  NCBI eUtils
```bash
    sudo apt-get install ncbi-entrez-direct
```

## parsnp
```bash
    mkdir parsnp
    cd parsnp
    wget https://github.com/marbl/parsnp/releases/download/v1.2/parsnp-Linux64-v1.2.tar.gz
    tar xvfz parsnp-*.tar.gz
    sudo cp parsnp /usr/local/bin

# harvesttools
    wget https://github.com/marbl/harvest-tools/releases/download/v1.2/harvesttools-Linux64-v1.2.tar.gz
    tar xvfz harvest*.tar.gz
    cd harvest*
    sudo cp harvesttools /usr/local/bin
```


## saute
    just copying binary because it is not released publicly yet
```bash
    sudo gsutil cp gs://pathogen-workshop-aprasad/saute /usr/local/bin
```

#### NOTE anything placed in /etc/skel will end up in new users home directories
