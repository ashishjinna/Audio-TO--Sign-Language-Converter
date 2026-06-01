# Audio to Sign Language Converter

A Python-based application that converts spoken words into sign language gestures to assist hearing-impaired individuals. The system captures speech input, converts it into text, and displays corresponding Indian Sign Language (ISL) images or GIFs.

## Features

* Real-time speech-to-text conversion
* Support for online and offline speech recognition
* Sign language GIF and image visualization
* Interactive graphical user interface
* Alphabet-based sign language translation

## Technologies Used

* Python
* SpeechRecognition
* Tkinter
* EasyGUI
* NumPy
* Matplotlib
* OpenCV
* PIL (Python Imaging Library)

## Project Structure

* online_version.py – Online speech recognition using Google Speech API
* offline_version.py – Offline speech recognition using CMU Sphinx
* ISL_Gifs/ – Sign language GIF dataset
* letters/ – Alphabet sign language images
* signlang.png – Application interface image

## Workflow

1. Capture speech input from the microphone.
2. Convert speech into text using speech recognition.
3. Process the text and identify matching sign language phrases.
4. Display corresponding sign language GIFs or alphabet images.
5. Continue translation until the user exits the application.

## Future Enhancements

* Real-time sentence translation
* Expanded ISL vocabulary support
* Mobile application deployment
* Improved speech recognition accuracy

## Applications

* Assistive communication for hearing-impaired individuals
* Educational sign language learning tools
* Accessibility-focused communication systems
