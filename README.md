Voice Cloning Project 🎤🤖
Overview
This project implements a Voice Cloning system that allows for:
Text-to-Speech (TTS) conversion based on user-input text. Speech Cloning using a user-inputted voice sample.

Goals & Objectives 🎯
Text-to-Speech (TTS): Convert text input into speech using Coqui TTS.
Voice Cloning: Use a voice sample from the user to generate speech in the same voice as the user.
Interactive Interface: The system accepts both text and voice input for personalized speech generation.

Workflow 🔄
1. User Input: The user provides a voice sample (audio file). The user enters text to be converted to speech.
2. Model Training (if required): The system extracts features from the provided voice sample. If necessary, fine-tuning is done to adapt the model to the user's voice.
3. Text-to-Speech Conversion: The system uses the user’s voice to read the text input.
4. Output: The synthesized speech is saved as an audio file (e.g., output.wav) and can be played or downloaded.
Libraries Used 📚
Coqui TTS: A popular library for generating speech from text and supporting voice cloning.
torch: Deep learning framework for model training.
numpy: Numerical operations for data processing.
soundfile: For audio file reading/writing.
