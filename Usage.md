
## Steps

### Create and submit training jobs

```bash
export DPGEN_ITER_ID=5

snakemake dp_run_train_target -j8
cd dp_run/iter.$(printf "%06d" DPGEN_ITER_ID)
for f in 000 001 002 003 ; do ; cd $f ; sbatch job.sh ; cd .. ;  done
```