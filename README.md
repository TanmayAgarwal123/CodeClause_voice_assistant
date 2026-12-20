# Voice Assistant (CodeClause Internship)

A simple voice assistant in Python: it listens through the microphone, turns speech into text, and answers out loud. Built as a project during an internship at CodeClause.

Demo video: https://www.youtube.com/watch?v=uJaVERJfbSE

## How it works

`Voice_Assistant.py` has two helpers and a loop:

- `listen()` records from the microphone with the `speech_recognition` library, adjusts for background noise, and transcribes the audio with Google's speech recognition service.
- `speak(text)` reads a reply aloud with `pyttsx3`, an offline text-to-speech engine.
- The main loop greets you, then matches each command against a set of known phrases.

## Commands it understands

| You say | It replies |
|---|---|
| "hello" | A greeting |
| "what's your name" | Its name |
| "tell me a joke" | A joke |
| "what's the weather like" | A fixed weather reply |
| "goodbye" | Says goodbye and exits |
| anything else | Says it does not know how to respond |

## Run it

```bash
git clone https://github.com/TanmayAgarwal123/CodeClause_voice_assistant.git
cd CodeClause_voice_assistant
pip install SpeechRecognition pyttsx3 pyaudio
python Voice_Assistant.py
```

You need a working microphone and an internet connection (transcription uses an online service). On some systems PyAudio needs PortAudio installed first.

## Extending it

Add another `elif "<phrase>" in command.lower():` branch in the main loop and call `speak()` with the reply, or call an API there (for example a real weather service).

## License

See [LICENSE](LICENSE).
