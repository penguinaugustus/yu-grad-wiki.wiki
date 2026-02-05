* some contents on this page are from Taylor's slides
## Useful Ref
[Yale Center for Research Computing users' doc](https://docs.ycrc.yale.edu/clusters-at-yale/job-scheduling/)  
[Intro to HPC slides by Yale Center for Research Computing](https://docs.google.com/presentation/d/1yvAVzakPn9nbSDvKitXJtlYDsgjpSOEK613f7WFMhio/edit?slide=id.g383e56abdd0_0_117#slide=id.g383e56abdd0_0_117)  
[Statt group HPC tutorial](https://github.com/stattlab/.github/wiki/Campus-Cluster)  
[Taylor's tutorial (you need to be in Machta group to open it...) (Thanks to Taylor!)](https://yaleedu.sharepoint.com/:p:/r/sites/MachtaGroup/_layouts/15/Doc.aspx?sourcedoc=%7BACABB5C8-17D6-43B9-A943-728241908646%7D&file=Do%20YOU%20computers.pptx&action=edit&mobileredirect=true) 
## Log in 
```
ssh <username>@<clustername>.ycrc.yale.edu
``` 
In my case: 
```
ssh yf328@grace.ycrc.yale.edu
```
## Computation resources
use `sinfo` to check partitions and nodes available on the cluster.

## Transfer files 
### From the local env to the cluster
Drag your local cluster folder into the VS Code window
### From the cluster to your local env 
```
rsync -avP yf328@grace.ycrc.yale.edu:/home/yf328/project/tcellmontecarlo_zeroth_order/results/scanE_feb4/ \
/Users/yufu/Library/CloudStorage/OneDrive-YaleUniversity/Tcell_masonsidea/Montecarlo/zeroth_order_montecarlo/scanE_feb4
```
## interactive development environment
When you log into Grace, you land on a login node, which is only for editing files, submitting jobs, or quick file transfers. You should not run Python simulations directly there. Instead, you can request a temporary interactive compute node with the salloc command: 
```
salloc -t 6:00:00 --mem=8G --partition=devel
```
```
salloc --x11 -t 6:00:00 --mem=8G --partition=devel
```
(`--x11` allows you to show plots)
In the terminal, you can check with `hostname`. If you see something like `grace-dev002`
instead of `login1` or `login2`, you’re on a development node.

## slurm
`chmod +x scan_cluster.sh`
`sbatch scan_cluster.sh`

## check your job
```
squeue -u yf328
```

## kill your job
```
scancel -u yf328
```


## Mathematica
[Mathematica Doc](https://docs.ycrc.yale.edu/clusters-at-yale/guides/mathematica/)

## Storage 
use `getquota` to check storage.
#### Three options we have
- Palmer.home.grace: per USER storage – also where you end up when logging in​
- gibbs.project: per GROUP storage
- Palmer.scratch: Large amount of file input/output—per GROUP storage also temporary (wiped after 60 days
automatically)
<details>
<summary>Quota Summary (Nov 1, 2025)</summary>

**User:** `yf328`
#### Home (`palmer:home.grace`)
- **Type:** User (USR)  
- **Usage:** 0 / 125 GiB  
- **Files:** 13 / 500 k  
- **Backed up:** Yes  
- **Purge:** No  
> For code, scripts, and small files. Safe and backed up.
#### Project (`gibbs:project`)
- **Type:** Group (GRP)  
- **Usage:** 2.7 TB / 4 TB (~67%)  
- **Files:** 3.25 M / 5 M  
- **Backed up:** No  
- **Purge:** No  
> Shared group storage — good for results, not backed up.
#### Scratch (`palmer:scratch`)
- **Type:** Group (GRP)  
- **Usage:** 0 / 10 TB  
- **Files:** 16 / 15 M  
- **Backed up:** No  
- **Purge:** After 60 days  
> Temporary fast storage for active jobs. Don’t keep important data here.
</details>


