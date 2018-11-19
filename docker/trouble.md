# Troubleshooting, tips and tricks


## File system issues

Docker uses something called Overlay in order to separate disk space inside the docker image from that available to the whole host. See the [development page]{docker/dev} for more information about swapping out the normal docker disk for a larger native size, or if docker is consuming all of your disk space during the build process.

If you are using the export command with docker run, and you are still running out of space, check out the folder /export/resources and delete any unnecessary tar.gz files. These were probably used to build your libraries, but once all is built and well, you won't need those files anymore.

## Issues with STAR

STAR is ususally a pretty happy-go-lucky program, and does not usually cause issues. Howerver, there are a few circumstances to be careful of.

The most common cause of failure for STAR is memory. Generally, 40gb of memory should be set aside for running STAR against a human reference. Make sure your VM can support that.

## Permissions issues

## Data managers

The following errors can happen while you are building your resource libaries:

RuntimeError: Error, didn't locate single mutation_lib.*.tar.gz in /export/resource/ctat_lib/GRCh38_v27_CTAT_lib_Feb092018/ctat_genome_lib_build_dir

This can happen when more than one mutation tar file is present in the Resource Library directory. You should choose either hg19 or hg38.

## Other considerations

