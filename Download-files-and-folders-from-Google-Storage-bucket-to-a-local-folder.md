Take a look of the [gsutil](https://cloud.google.com/storage/docs/gsutil/commands/cp) tool. You can use the cp command with the -R (recursive) and -m (multithreading) option.

`gsutil -m cp -R gs://<bucket_name> .`

And if you want to try it with a public bucket try

`gsutil -m cp -R gs://uspto-pair .`

The speedup granted by multithreading can be quite significant:

`$ time gsutil cp -R gs://uspto-pair/docs/2010-08-28 .`
...

real    0m12.534s
vs

`$ time gsutil -m cp -R gs://uspto-pair/docs/2010-08-28 .`
...

real    0m3.345s