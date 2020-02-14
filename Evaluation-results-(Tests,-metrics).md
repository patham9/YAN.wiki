Current state, master:

```
<<YAN Follow test successful goods=555 bads=55 ratio=0.909836

System tests successful!

Now running Q&A experiments:

Q&A stress test results for test ./examples/nal/example1.nal
Total questions = 20.0
Correctly answered ones = 16.0
Answer ratio = 0.8

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story1.english
Average answer time = 26.0
Average answer confidence = 0.5481845
Combined loss = 11.747203

Q&A metrics for test ./examples/english/story2.english
Average answer time = 528.5
Average answer confidence = 0.596314
Combined loss = 213.348051

Q&A metrics for test ./examples/english/story3.english
Average answer time = 27.5
Average answer confidence = 0.5894055
Combined loss = 11.29134875

English integration tests successful!

Q&A metrics global
Average answer time = 194.0
Average answer confidence = 0.577968
Combined loss = 81.874208

Q&A answer rate global
Total questions = 35.0
Correctly answered ones = 31.0
Answer ratio = 0.8857142857142857

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=441 misses=144 ratio=0.753846 time=29642
Pong2 metrics: Hits=153 misses=188 ratio=0.448680 time=14999
Alien metrics: shots=1621 hits=1345 ratio=0.829735 time=16334

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.