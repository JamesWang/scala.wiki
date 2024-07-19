## [Project Loom - Structured Concurrency](https://www.youtube.com/watch?v=0mXGfsy7_Qo)
* Structured Concurrency treats groups of related tasks running in different threads as a single unit of work. 
  It streamlines error handling and cancellation, improves reliability,  enhances observability and is a great 
  match for virtual threads. In this session we will introduce the topic and the API that is currently in preview 
  to support this feature.
* Concurrency is structured when the syntactic code structure bounds the lifetime of threads. When new threads 
  are spawned within a syntactic block, we can be sure that these threads are terminated when executing the block 
  ends.

[Go statement considered harmful](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/)