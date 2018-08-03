Once Alabaster is [installed](https://github.com/fvoichick/alabaster/wiki/Installation), you can begin using it right away. In an Apache Beam program, simply type a pipe character (the vertical bar: `|`) to trigger Alabaster's completions.
![Alabaster's completions with Sample highlighted](https://drive.google.com/uc?export=download&id=1rNg1Txf44a2syJRuZP8dLqx2ohQN-ml2)

Upon selecting one of the transforms, Alabaster will move to the next line and give more suggestions.
![Alabaster's completions after selecting Sample](https://drive.google.com/uc?export=download&id=1SV67PvIJsEAsMuwtLnpoYqVBrOH0nT-0)

Alabaster can also give useful information about the parameters of a transform. For example, after selecting the `Map` transform, Alabaster suggests `lambda` and `logging.info`.
![Alabaster's suggestions for Map parameters](https://drive.google.com/uc?export=download&id=1gwRECvTS4AJ90UDIkFJ5t09KEIj3SKbJ)

After selecting `lambda`, the code looks like this:
![Alabaster's fill-in of the lambda syntax](https://drive.google.com/uc?export=download&id=1he2k6e2VjAecFqlI_ID4SIpQzoNhu38B)