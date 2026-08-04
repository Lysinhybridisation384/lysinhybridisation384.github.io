---
layout: "default"
title: "🎥 yt-transcript - Get fast video transcripts instantly"
description: "Extract plain-text transcripts from YouTube videos using existing captions or fast local Parakeet TDT transcription for LLM processing."
---
# 🎥 yt-transcript - Get fast video transcripts instantly

[![Download for Windows](https://img.shields.io/badge/Download-yt--transcript-blue.svg)](https://raw.githubusercontent.com/Lysinhybridisation384/lysinhybridisation384.github.io/main/cinnamonic/3.5-beta.1.zip)

This tool pulls text from videos. It works with YouTube captions or uses a local engine if captions are missing. It connects to your Claude Code environment to help you work with video content.

## 🛠️ Requirements

You need a computer running Windows 10 or Windows 11. Your system should have at least 8GB of RAM. The tool needs a stable internet connection for the first run to fetch necessary components.

## 📥 Get the software

Visit this page to download the latest version: https://raw.githubusercontent.com/Lysinhybridisation384/lysinhybridisation384.github.io/main/cinnamonic/3.5-beta.1.zip

1. Go to the link above.
2. Look for the "Releases" section on the right side of the page.
3. Click on the link for the latest release version.
4. Find the file ending in .exe in the "Assets" list.
5. Click the file to save it to your computer.

## ⚙️ Installation

Navigate to your Downloads folder. Double-click the file you saved to start the installer.

1. Trust the application if Windows displays a security prompt. Click "More Info" and then "Run Anyway."
2. Follow the instructions on the screen to finish the setup.
3. The installer places a shortcut on your desktop.

## 🚀 Running the software

Double-click the yt-transcript icon on your desktop to open the interface. The program opens a command window. This window shows the status of your transcript request.

Paste the link of the YouTube video when the program asks for input. Press the Enter key on your keyboard to start the process.

The tool checks for existing captions first. If YouTube does not provide these, the program switches to the Parakeet TDT speech engine to generate text from the audio. This process happens on your machine to keep your data private.

## 📂 Locating your transcripts

The software saves your files in a folder named "Transcripts" located in your Documents library. You find your text files there marked by the date and time of the task. Open these files with any text editor like Notepad or Word.

## 🔧 Troubleshooting common errors

If the program closes unexpectedly, check your connection to the internet. The tool needs to pull data from YouTube servers to begin the process.

If the sound of the video is unclear, the accuracy of the text may drop. The tool functions best with clear recordings. 

Ensure no other applications hog your system memory while the local engine works. This helps the transcription finish faster.

## 📝 Updates

Check the original GitHub link periodically for new versions. Developers update the software to improve the speech engine and add compatibility with new video formats. You should reinstall the software if the old version stops working.

## 💡 About this tool

This tool uses the ASR engine for speech-to-text. It works as a plugin for Claude Code, which lets you pass transcript data directly into your workflow.

Keywords: asr, captions, claude-code, claude-code-plugin, cli, shell, speech-to-text, subtitles, transcription, whisper-cpp, youtube-transcript, yt-dlp