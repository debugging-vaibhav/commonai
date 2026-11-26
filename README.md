# CommonAI

A prototype for running one large language model across several small machines, so that students and researchers can pool idle computers. The model is LLaMA 3 8B.

## What works today

A prompt travels across three processes and comes back with an answer.

1. `server.py` serves a small web page on port 5000 where you type a prompt.
2. `client1.py` receives the prompt on port 5001 and passes it to the second client over gRPC.
3. `client2.py` is a gRPC service on port 60051. It runs LLaMA 3 8B Instruct (Q4_0 GGUF) through `llama-cpp-python` and returns the text.

`commonai.proto` is the gRPC contract between the two clients. `commonai_pb2.py` and `commonai_pb2_grpc.py` are generated from it.

## Stated limits

- The layer split is not built yet. The goal is for client 1 to run the first part of the model's forward pass and client 2 the rest. Today client 1 only forwards the prompt, and client 2 runs the whole model.
- Everything runs on one machine, over localhost.
- `embedding.pkl` is not used by the three scripts.
- There are no tests and no measurements yet.

## Run it

You need Python 3.8 or later and a GGUF copy of LLaMA 3 8B Instruct at `Llama/Meta-Llama-3-8B-Instruct.Q4_0.gguf`. The model file is more than 4 GB and is not in this repository.

```bash
pip install flask requests grpcio grpcio-tools llama-cpp-python
python client2.py
python client1.py
python server.py
```

Then open http://localhost:5000. Loading the model takes a while and a lot of memory, so do not try this on a small laptop.

To regenerate the gRPC code after changing the contract:

```bash
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. commonai.proto
```
