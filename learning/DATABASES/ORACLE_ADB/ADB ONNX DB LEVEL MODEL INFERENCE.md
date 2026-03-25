OML4Py enables the use of text transformers from Hugging Face by converting them into ONNX format models. OML4Py also adds the necessary tokenization and post-processing. The resulting ONNX pipeline is then imported into the database and can be used to generate embeddings for AI Vector Search.

- In-database embedding models must include tokenization and post-processing. Providing only the core ONNX model to `DBMS_VECTOR.LOAD_ONNX_MODEL` is insufficient because you need to handle tokenization externally, pass tensors into the SQL operator, and convert output tensors into vectors.

| Parameter                | Description                                                                |
| :----------------------- | :------------------------------------------------------------------------- |
| `Transformer Model Type` | Currently supported only for text transformers.                            |
| `Model Size`             | Model size should be less than 1GB. Quantization can help reduce the size. |
| `Tokenizers`             | Must be either `BERT`, `GPT2`, `SENTENCEPIECE`, or `ROBERTA`.              |
- The model size is limited to 1 gigabyte. For models larger than 400MB, Oracle recommends quantization.
    
    **Quantization** reduces the model size by converting model weights from high-precision representation to low-precision format. The quantization option converts the weights to INT8. The smaller model size enables you to cache the model in shared memory further improving the performance.
    



