# Running MusicGen in the cloud

These notebooks try two ways to serve MusicGen. In Jupyter, Flask returns a link to each clip. On SageMaker, the client submits a job and picks up the clips from S3.

## Flask from a notebook

Open [Audio_Craft_Flask_Ngrok (2).ipynb](Audio_Craft_Flask_Ngrok%20%282%29.ipynb) in a Python kernel with PyTorch, AudioCraft, Flask, SciPy, Cloudinary, and pyngrok. It loads MusicGen `small`, generates eight-second clips, and uploads them to Cloudinary. It writes WAV data even though the temporary filenames end in `.mp3`. A CUDA GPU is preferable for inference, and the notebook can select CPU.

In a local copy, replace the notebook’s Cloudinary settings with values from `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`. To run without a tunnel, keep `start_server()` and skip the two lines that open ngrok and print its URL. Send a POST to `http://127.0.0.1:6060/api/musics/generate/MUSIC_GEN` with a body like `{"prompts":["Quiet acoustic guitar over a jazz rhythm"]}`. The tunnel requires your own `NGROK_AUTHTOKEN`.

## SageMaker

```mermaid
flowchart LR
    Notebook["Inference notebook"] -->|Uploads request JSON| Input["S3 input"]
    Notebook -->|Invokes endpoint| Endpoint["SageMaker async endpoint"]
    Input --> Endpoint
    Endpoint -->|Writes WAVs and result JSON| Output["S3 output"]
    Output -->|Downloads clips| Notebook
```

1. [Deploy](deploy-musicgen-large.ipynb) packages the handler and creates the endpoint. Use SageMaker Studio with your own AWS credentials, execution role, S3 access, endpoint quota, and network access to fetch `facebook/musicgen-large`. The [archive](model/model.tar.gz) contains the handler and requirements. The weights are downloaded separately.
2. [Run inference](infer-async.ipynb) uses the endpoint name and bucket from the deploy notebook. It sends `texts` and `bucket_name` in a JSON request and uses `generated_outputs_s3` in the result to find the WAVs.

The deploy notebook requests a CPU instance with a Transformers 4.28 container. The handler pins 4.34.1. Check instance memory and reconcile those versions before deploying. The notebooks show an SNS import error and an output-parsing error. Local checks covered the archive contents and the handler’s Python syntax.

[Meta AudioCraft](https://github.com/facebookresearch/audiocraft) code is [MIT](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE). The [small](https://huggingface.co/facebook/musicgen-small) and [large](https://huggingface.co/facebook/musicgen-large) model weights are CC BY-NC 4.0. The deploy notebook credits an [AWS async inference example](https://github.com/aws/amazon-sagemaker-examples/blob/main/async-inference/Transcription_on_SM_endpoint.ipynb). The notebooks have no top-level licence file of their own.
