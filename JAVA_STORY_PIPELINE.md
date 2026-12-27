# Java Story Pipeline — Whisper Integration

This repository is the OpenAI Whisper reference implementation. Its upstream implementation is Python-based; the Java-only story application does **not** execute this repository or install Python.

For the Java application's no-Python constraint, speech recognition is provided by the separate native C/C++ project [whisper.cpp](https://github.com/ggml-org/whisper.cpp). Build/install its `whisper-cli` executable and download a compatible GGML model. Then run the Java project with:

```bash
mvn javafx:run -Djavafx.args="--audio narration.wav --model models/ggml-base.en.bin --whisper /path/to/whisper-cli"
```

The Java application starts the CLI using `ProcessBuilder` and requests SRT output. No Python files are added to this repository or the Java application.

Main Java project: [ikvsonn/blender](https://github.com/ikvsonn/blender) (see `pom.xml`, `src/main/java/com/story/MainAnimator.java`, and `README.md`).
