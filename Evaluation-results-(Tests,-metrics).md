Current state, master:

```
python3.6 evaluation.py 
<<YAN Follow test successful goods=555 bads=55 ratio=0.909836

System tests successful!

Q&A metrics for test ./examples/nal/example1.nal
Average answer time = 17.0
Average answer confidence = 0.295727
Combined loss = 11.972641

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story3.english
Average answer time = 10.0
Average answer confidence = 0.9
Combined loss = 0.9999999999999998

Q&A metrics for test ./examples/english/story2.english
Average answer time = 536.5
Average answer confidence = 0.4897865
Combined loss = 273.72954275

Q&A metrics for test ./examples/english/story1.english
Average answer time = 61.5
Average answer confidence = 0.560461
Combined loss = 27.0316485

English integration tests successful!

Q&A metrics global
Average answer time = 203.83333333333334
Average answer confidence = 0.5493703333333334
Combined loss = 91.85334705555555

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=430 misses=153 ratio=0.737564 time=29657
Pong2 metrics: Hits=178 misses=168 ratio=0.514451 time=15024
Alien metrics: shots=1598 hits=1360 ratio=0.851064 time=16352

Procedure learning metrics done
tc@box:~/YAN$ python3.6 evaluation.py 
<<YAN Follow test successful goods=555 bads=55 ratio=0.909836

System tests successful!

Q&A metrics for test ./examples/nal/example1.nal
Average answer time = 17.0
Average answer confidence = 0.295727
Combined loss = 11.972641

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story3.english
Average answer time = 10.0
Average answer confidence = 0.9
Combined loss = 0.9999999999999998

Q&A metrics for test ./examples/english/story2.english
Average answer time = 536.5
Average answer confidence = 0.4897865
Combined loss = 273.72954275

Q&A metrics for test ./examples/english/story1.english
Average answer time = 61.5
Average answer confidence = 0.560461
Combined loss = 27.0316485

English integration tests successful!

Q&A metrics global
Average answer time = 203.83333333333334
Average answer confidence = 0.5493703333333334
Combined loss = 91.85334705555555

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=430 misses=153 ratio=0.737564 time=29657
Pong2 metrics: Hits=178 misses=168 ratio=0.514451 time=15024
Alien metrics: shots=1598 hits=1360 ratio=0.851064 time=16352

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.