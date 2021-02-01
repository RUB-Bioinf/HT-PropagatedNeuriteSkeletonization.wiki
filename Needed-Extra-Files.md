# metadata.csv

Place a `metadata.csv` file each here: `resources/<RK_Folder_Name>`

Use this as an example template. It contains the metadata of the provided example data:
```
Rotenone
A;R250
B;ctrlctrl
C;R1000
D;ctrlDMSO
E;R2500
F;R500
G;R5000
H;R100
```
Basically, the input of this metadata file, represents the strings in the output data.
Use it to label your wells and controls / compound concentrations.
The first line should be the name of the compound used.

# run.sh

If you want to compile and run the pipeline directly from docker and GitHub, create `run.sh` with these contents:

```
docker build . --no-cache --pull --progress tty --force-rm --tag compskel:1.0 && docker run -v </path/to/your/input/directory>:/HT-NeuriteDurixSkSkeletonization/ressources -v </path/to/your/output/directory>:/HT-NeuriteDurixSkSkeletonization/output compskel:1.0
```

Note, how this is all a single line input.

***

Make sure to replace all pointy brackets with your own folder paths.