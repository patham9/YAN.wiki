Current state, master:

```
python3.6 evaluation.py 
<<YAN Follow test successful goods=555 bads=55 ratio=0.909836

System tests successful!

Q&A metrics for test ./examples/nal/example1.nal
Average answer time = 15.0
Average answer confidence = 0.295727
Combined loss = 10.564094999999998

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story1.english
Average answer time = 30.0
Average answer confidence = 0.5481845
Combined loss = 13.554465

Q&A metrics for test ./examples/english/story2.english
Average answer time = 508.5
Average answer confidence = 0.596314
Combined loss = 205.274331

Q&A metrics for test ./examples/english/story3.english
Average answer time = 10.0
Average answer confidence = 0.9
Combined loss = 0.9999999999999998

English integration tests successful!

Q&A metrics global
Average answer time = 183.66666666666666
Average answer confidence = 0.5807873333333333
Combined loss = 76.99539311111111

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=402 misses=182 ratio=0.688356 time=29667
Pong2 metrics: Hits=176 misses=171 ratio=0.507205 time=15022
Alien metrics: shots=1597 hits=1365 ratio=0.854728 time=16357

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.