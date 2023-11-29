In _run.sh_, make the following modifications:

--token_type char

You can modify token_type to ["char", "bpe", "word", "phn"]. “bpe” requires bpemodel. 

**(Note: For phone-based text, the token_type should still be “char”, unless you use any grapheme to phoneme rules inside the code for text processing)**

--cleaner tacotron to --cleaner None (as cleaner customised to ljspeech data)

For Fastspeech2, ensure that train_config=conf/tuning/train_fastspeech2.yaml and inference_config=conf/tuning/decode_fastspeech.yaml
