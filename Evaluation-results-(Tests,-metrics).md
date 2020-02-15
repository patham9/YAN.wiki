Current state, master:

```
<<YAN Follow test successful goods=502 bads=2 ratio=0.996032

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
Average answer time = 530.5
Average answer confidence = 0.596314
Combined loss = 214.15542299999998

Q&A metrics for test ./examples/english/story3.english
Average answer time = 27.5
Average answer confidence = 0.5894055
Combined loss = 11.29134875

English integration tests successful!

Q&A metrics global
Average answer time = 194.66666666666666
Average answer confidence = 0.577968
Combined loss = 82.15556266666665

Q&A answer rate global
Total questions = 35.0
Correctly answered ones = 31.0
Answer ratio = 0.8857142857142857

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=487 misses=98 ratio=0.832479 time=29534
Pong2 metrics: Hits=149 misses=195 ratio=0.433140 time=14995
Alien metrics: shots=1820 hits=1745 ratio=0.958791 time=16734

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.