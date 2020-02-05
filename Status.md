Basic NAL-5/7/8 supported due to MSC heritage.
Basic NAL-1/2/3/4 reasoning is supported as well, and the corresponding Narsese.
Variable support, corresponding to NAL-6, is now supported as well.

TODO:

- Tests: evaluation.py runs ./YAN to check the C tests result, and fails if they fail. Also then all multistep examples are run (both Narsese and NLP), and "//expected:" specifiers are parsed, if the corresponding output did not happen, the example counts as failed, please note this also includes the expected execution of operators.
- Metrics: Q&A: higher conf, less time span, will increase the metric's value (as in OpenNARS!)
Procedure learning examples are run as well, and the output performance appened to the generated evaluation report.

- First release
- Add more NAL features where possible without making the system worse.
- Create a Wiki for MSC, and a wiki for YAN.
