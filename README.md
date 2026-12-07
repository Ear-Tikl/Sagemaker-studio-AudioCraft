# Running MusicGen in the cloud

There are two ways to follow a prompt through these notebooks. The Flask notebook serves a small model from Jupyter and sends the clips to Cloudinary. The SageMaker notebooks package a larger model’s inference code, submit jobs to an asynchronous endpoint, and pick up the WAVs from S3. Either path runs on its own.

## Serve MusicGen from Jupyter

Open [Audio_Craft_Flask_Ngrok (2).ipynb](Audio_Craft_Flask_Ngrok%20%282%29.ipynb) in a Python kernel with Git, PyTorch, AudioCraft, Flask, SciPy, Cloudinary, and pyngrok. The notebook downloads MusicGen `small` and sets the clip length to eight seconds. It uses CUDA if available. It writes WAV data under temporary filenames ending in `.mp3`, then uploads the files to Cloudinary.

In a local copy, replace the Cloudinary settings with values from `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`. Keep `start_server()` to listen on port 6060. If you only need localhost, skip the lines that open ngrok and print its URL. To use the tunnel, give pyngrok your own `NGROK_AUTHTOKEN`.

```bash
curl 'http://127.0.0.1:6060/api/musics/generate/MUSIC_GEN' \
  -H 'Content-Type: application/json' \
  --data '{"prompts":["Quiet acoustic guitar over a jazz rhythm"]}'
```

## Send a job to SageMaker

```mermaid
flowchart LR
    Notebook["Inference notebook"] -->|Upload request JSON| Input["S3 input"]
    Notebook -->|Invoke endpoint| Endpoint["SageMaker async endpoint"]
    Input -->|Read the prompt| Endpoint
    Endpoint -->|Save WAVs and result JSON| Output["S3 output"]
    Output -->|Download and play clips| Notebook
```

1. Open [deploy-musicgen-large.ipynb](deploy-musicgen-large.ipynb) in SageMaker Studio. Use your own AWS account, region, execution role, S3 bucket, and endpoint quota. The role needs access to the model archive and the request and result objects in S3. The container needs network access to fetch `facebook/musicgen-large`.
2. The deploy notebook uploads [model/model.tar.gz](model/model.tar.gz) and creates the asynchronous endpoint. The archive contains the Python handler and requirements. On startup the handler downloads the weights through Transformers.
3. Open [infer-async.ipynb](infer-async.ipynb) and use the endpoint name and bucket saved by the deploy notebook. It writes a JSON request to S3, invokes SageMaker, and waits for the result. The result’s `generated_outputs_s3` field tells the notebook which WAV files to download.

The handler accepts a payload like this with your own bucket name.

```json
{
  "texts": ["Warm hip-hop beat with a soft synth and brushed drums"],
  "bucket_name": "<your-s3-bucket>",
  "generation_params": {"max_new_tokens": 128, "do_sample": true}
}
```

The deploy notebook requests an `ml.c6i.xlarge` CPU instance and a Transformers 4.28 container. The handler requirements pin Transformers 4.34.1. Reconcile those versions and check memory for the Large model before deploying. The notebooks include an SNS import error and an output-parsing error in their saved cells. The local checks covered the archive contents and handler syntax. The cloud steps were reviewed from the notebooks.

## Sources

The Flask notebook uses [Meta AudioCraft](https://github.com/facebookresearch/audiocraft), whose [code is MIT](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE). The [small](https://huggingface.co/facebook/musicgen-small) and [large](https://huggingface.co/facebook/musicgen-large) MusicGen weights are CC BY-NC 4.0. The SageMaker notebook credits the [AWS asynchronous inference example](https://github.com/aws/amazon-sagemaker-examples/blob/main/async-inference/Transcription_on_SM_endpoint.ipynb).
