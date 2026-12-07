# MusicGen notebook experiments

Two standalone experiments with Meta's pretrained MusicGen. One serves a small model from a notebook with Flask and ngrok. The other packages a Transformers handler for SageMaker Asynchronous Inference. The public player, Spring API, and Flask repository have no verified dependency on either notebook. This repository contains no training or systematic model evaluation.

## Flask and ngrok

[Audio_Craft_Flask_Ngrok (2).ipynb](Audio_Craft_Flask_Ngrok%20%282%29.ipynb) installs AudioCraft from upstream, loads MusicGen `small`, and sets an eight-second duration. It runs Flask on port 6060 with `POST /api/musics/generate/MUSIC_GEN`, which reads a JSON `prompts` array. The helper uses SciPy to write WAV bytes into files named `.mp3`, uploads them to Cloudinary, and returns `urls`. The route belongs to this notebook.

Use a Python Jupyter kernel with Git, PyTorch, AudioCraft, Flask, pyngrok, SciPy, and the Cloudinary SDK. A CUDA-capable GPU is the practical setup, and the notebook selects CPU if CUDA is unavailable. Model weights are fetched on first use unless cached. Before running the setup cells, replace checked-in credential values in a private copy. Read your own Cloudinary account values from `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`. Pass your own `NGROK_AUTHTOKEN` to pyngrok if you choose to connect the tunnel. The local Flask route can be inspected without opening a public tunnel. There is no authentication on that route.

With local Flask, working model weights, and your own configured Cloudinary upload account:

```bash
curl 'http://127.0.0.1:6060/api/musics/generate/MUSIC_GEN' \
  -H 'Content-Type: application/json' \
  --data '{"prompts":["Soft guitar over a brushed jazz rhythm"]}'
```

## SageMaker asynchronous inference

1. In [deploy-musicgen-large.ipynb](deploy-musicgen-large.ipynb), review the Python 3.10 deployment and its SageMaker SDK and container versions. Use a SageMaker Studio kernel with AWS credentials for your account, an execution role, an S3 bucket, endpoint quota in your region, and model download access for `facebook/musicgen-large`. The notebook sets `ml.c6i.xlarge`, a CPU instance. The handler selects CUDA if available and otherwise uses CPU. Memory and performance on that instance are unverified.
2. The deploy notebook builds and uploads [model/model.tar.gz](model/model.tar.gz), deploys an asynchronous endpoint, and saves `endpoint_name` and `sagemaker_session_bucket` using IPython `%store`. The archive contains `code/inference.py` and `code/requirements.txt`. It does not contain weights. The handler loads MusicGen through Transformers, writes WAVs and uploads them to S3. Its dependency list combines Transformers 4.34.1 with two AudioCraft declarations, while the deployment requests a Transformers 4.28 image. Treat this as a historical environment that needs dependency reconciliation.
3. In [infer-async.ipynb](infer-async.ipynb), restore those variables from the same IPython profile or set them to your own endpoint and bucket. The notebook uploads JSON to S3, invokes the endpoint, polls the output and failure locations, and reads `generated_outputs_s3` to download and display WAVs. Caller permissions must cover endpoint invocation and S3 reads and writes. The execution role also needs access to the model artifact, input, and output objects.

The handler accepts this request shape. Replace the bucket placeholder with your own bucket.

```json
{
  "texts": ["Warm hip-hop beat with a soft synth and brushed drums"],
  "bucket_name": "<your-s3-bucket>",
  "generation_params": {"max_new_tokens": 128, "do_sample": true}
}
```

The deploy notebook has a saved import error in the optional SNS setup and the active async config leaves notifications disabled. The client notebook has a saved output-parsing error and cleanup cells that assume notification settings and a local SNS helper. Review the endpoint, model, endpoint config, and any S3 or SNS resources in your AWS account at the end of a run. Saved notebook output is not evidence of a current working endpoint.

## Inspection and upstream sources

The archive listing and Python syntax were checked locally. Its handler matches the deploy notebook's generated handler cell. Notebook execution, model downloads, uploads, and cloud deployment were inspected in source only. There is no checked-in test suite or automated deployment workflow.

The experiments use [Meta AudioCraft](https://github.com/facebookresearch/audiocraft) and [Hugging Face Transformers' MusicGen implementation](https://huggingface.co/docs/transformers/model_doc/musicgen). Upstream AudioCraft code is under [MIT](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE) and the [small](https://huggingface.co/facebook/musicgen-small) and [large](https://huggingface.co/facebook/musicgen-large) MusicGen weights are under CC BY-NC 4.0. The deploy notebook credits the [AWS asynchronous inference example](https://github.com/aws/amazon-sagemaker-examples/blob/main/async-inference/Transcription_on_SM_endpoint.ipynb). This repository has no top-level licence file for the notebook code.
