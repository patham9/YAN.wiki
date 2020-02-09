Current state, master:

```
python3.6 evaluation.py 
<<YAN Follow test successful goods=555 bads=55 ratio=0.909836

System tests successful!

Now running Q&A experiments:

Q&A stress test results for test ./examples/nal/example1.nal
Total questions = 20.0
Correctly answered ones = 7.0
Answer ratio = 2.857142857142857

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story3.english
Average answer time = 10.0
Average answer confidence = 0.9
Combined loss = 0.9999999999999998

Q&A metrics for test ./examples/english/story2.english
Average answer time = 506.0
Average answer confidence = 0.596314
Combined loss = 204.265116

Q&A metrics for test ./examples/english/story1.english
Average answer time = 26.0
Average answer confidence = 0.5481845
Combined loss = 11.747203

English integration tests successful!

Q&A metrics global
Average answer time = 214.8
Average answer confidence = 0.6377993999999999
Combined loss = 77.80068888000002

Q&A answer rate global
Total questions = 34.0
Correctly answered ones = 13.0
Answer ratio = 0.38235294117647056

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=441 misses=144 ratio=0.753846 time=29642
Pong2 metrics: Hits=153 misses=188 ratio=0.448680 time=14999
Alien metrics: shots=1621 hits=1345 ratio=0.829735 time=16334
```

Note: successful tests without metrics are not printed, but if they fail they would appear.