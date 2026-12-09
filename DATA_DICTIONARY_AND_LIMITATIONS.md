# SpeakBridge data dictionary and limitations

## Assignment 7.1
30 manually prepared English → Spanish sentences, six each in five required categories: statements, questions, idioms, numbers, proper names. Reference translations are *one acceptable phrasing*, not the only correct one. The 7.1 sheet includes empty human-review columns for ASR, translation, audio synthesis, and round-trip meaning. A status must not be marked as correct solely by string matching.

## Assignment 7.2
1,220 **synthetic/templated** phrase pairs, not genuine natural multilingual corpus. `origin` identifies generated templates and manually written extras. The dataset supports a small educational Seq2Seq demonstration, but templating creates repetition, limited language diversity and potential train/test pattern overlap. Do not make commercial-quality or general language claims from its BLEU score. For a rigorous extension, compare on a separate independently sourced phrase dataset with proper licenses.

## Service
MyMemory translation API is used as an optional live *external service*, not a local pretrained model. Public anonymous requests have quotas and are subject to rate limiting and availability. A service outage must be reported as missing evidence, not replaced by fabricated results. Do not place personal information or secrets into external translation requests.

## Audio
The notebook can generate controlled source audio using espeak-ng and target speech using espeak-ng. Controlled synthetic speech tests the pipeline, but cannot substitute for testing varied real microphones and voices. Gradio microphone input is offered as an optional extension; users must grant permission. Students must listen to the audio when attributing TTS errors.
