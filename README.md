# Vchitect/SEINE Cog model

This is an implementation of [Vchitect/SEINE](https://github.com/Vchitect/SEINE) as a [Cog](https://github.com/replicate/cog) model.

## Development

Follow the [model pushing guide](https://replicate.com/docs/guides/push-a-model) to push your own model to [Replicate](https://replicate.com).

## Basic Usage

Download weights first

    cog run script/download-weights

Then for predictions,

    cog predict -i image=@demo.png


# Example

![alt text](output.gif)

## License

The code in this repository is licensed under the [Apache License 2.0](LICENSE).

The model weights are not covered by this license. [SEINE](https://github.com/Vchitect/SEINE#license) says its weights are open for academic research and allow free commercial use, with a commercial license available from the authors; it also uses Stable Diffusion 1.4 (CreativeML Open RAIL-M).
