It can be useful to submit batch system jobs from inside a container, for instance if the code deciding which jobs should be run and when is part of the container and would be difficult to port to the host operating system. This turns out to be possible with Univa Grid Engine and Singularity, although it requires some gymnastics.

The steps are:
1. Bind-mount the SGE_ROOT directory (for example, /usr/gridengine)
2. Parse ports for sge_qmaster and sge_execd out of /etc/services and set the corresponding environment variables
3. Optionally, set the path to the drmaa library if you want to submit jobs programmatically

For example, you can run `qstat` from inside the container:

    getport() { getent services $1 | awk '{split($2,a,"/"); print a[1]}'; }
    SGE_QMASTER_PORT=$(getport sge_qmaster) \
    SGE_EXECD_PORT=$(getport sge_execd) \
        singularity exec -B $SGE_ROOT alpine-miniconda.img $SGE_ROOT/bin/$($SGE_ROOT/util/arch)/qstat 

Or run the example from the [drmaa-python docs](http://drmaa-python.readthedocs.io/en/latest/tutorials.html#getting-job-status):

    getport() { getent services $1 | awk '{split($2,a,"/"); print a[1]}'; }
    SGE_QMASTER_PORT=$(getport sge_qmaster) \
    SGE_EXECD_PORT=$(getport sge_execd) \
    DRMAA_LIBRARY_PATH=$SGE_ROOT/lib/$($SGE_ROOT/util/arch)/libdrmaa.so \
        singularity exec -B $SGE_ROOT alpine-miniconda.img python drmaa_demo.py
```

