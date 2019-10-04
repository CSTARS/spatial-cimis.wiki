A CIMIS GOES-R Zero alert comes when bad data gets interjected into the goes16 processing.  These data need to be removed from the solar mapset for proper processing.

## Recovery procedure

Once a bad data set is added, that particular instantaneous radiation `????-Gi` data is corrupt, and therefore, all subsequent `????-G` are bad as well.  You need to remove the offending time, and all subsequent `????_G` files, and then you can catch up again with a new `solar` command for the day as well.  Below is an example of a typical recovery.

```bash
grass ~/gdb/solar/cimis  # Interactive mode start in cimis mapset for .bashrc goodness
time=0830PST
date=20191004
g.mapset ${date}         # Go to bad day
g.remove -f type=rast pattern=${time}-*
for i in $(g.list pattern=*-G type=rast); do 
  if [[ $i > $time ]]; then 
    g.remove type=rast name=$i
  fi; 
done
make --directory=~/spatial-cimis/g.cimis/etc/ -f solar.mk solar $date
```

## Examples

Multiple Dates around 2019-10-01 thru 2019-10-?? had consistent zero alerts for the 0830PST-B2 images