# securityCamera

Experiments from 2016-2017 in training convolutional neural networks with Torch7 to classify frames from a home security camera.

## What it is

Motion-triggered frames were sorted into three classes: `other`, `pp` (a person) and `car`.
`securityCamera.lua` loads them as a `dp` (dp library) data source. The scripts then train and
compare network shapes on that data:

- `convolutionneuralnetwork.lua`, `deepinception.lua`, `neuralnetwork.lua`: model definitions, adapted from the `dp` examples
- `convExperiment*.sh`, `deepExperiment*.sh`, `doall*.sh`: parameter sweeps; the settings are in `*Parameters.xlsx`
- `judgePhotos.lua`, `judgeBatch.lua`, `categoriseImages.lua`, `incomingImages.lua`: run a trained model over new images
- `plotDir.lua`, `plotManyDir.lua`, `report2csv.lua`: summarise the experiment results
- `archive/`: the unmodified `dp` example scripts

## Stack

- Lua, Torch7, the `dp` and `torchx` libraries, optionally CUDA (`cutorch`/`cunn`)
- `runDocker.sh`: starts an `nvidia-docker` Torch container with the code, data and results mounted

The camera images, trained models and results are not included (see `.gitignore`).

## Running it

You need a Docker image called `torch` with Torch7 and `dp` installed. `install_all.sh` is Facebook's
fblualib installer, kept for reference. Run `./runDocker.sh <gpu-number>`. Inside the container,
put the images under `/root/data/securityCamera/<size>/{other,pp,car}` and launch one of the
experiment scripts. Torch7 is no longer maintained, so this is mainly of historical interest.

## Status

Unmaintained. Archived 2026-12. The last commit notes an unfixed error in the 2-category variant.
