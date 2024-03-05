Welcome to the PapyrusChat:

Server
1. FastAPI Server
> Routes:
> > POST upload
> > GET query

Main():
> StartFast 
> Init lightweight Milvus instance
> init ui server

[Upload] Pipeline: 
1. Upload Video
2. Key Frame Detection 
3. MMLM OCR Inference (API Call) 
4. Get Embeddings
6. Index in Milvus

[Query] 
1. Embed Query
2. Query Milvus
(Refactor Query to use LlamaIndex) 

