# DictionaryCLI

A fast, lightweight command-line dictionary tool written in Go. It fetches definitions, parts of speech, and examples for a given English word directly in your terminal.

## Features
* **Quick Lookups:** Get word definitions instantly without leaving the terminal.
* **Formatted Output:** Clearly separates multiple meanings by their part of speech (noun, verb, adjective, etc.).
* **Contextual Examples:** Provides sentence examples where available.
* **API Powered:** Utilizes the free and open-source [Free Dictionary API](https://dictionaryapi.dev/).

## Prerequisites
To build and run this tool, you need to have [Go installed](https://go.dev/doc/install) on your system.

## Installation

1. **Clone or download the repository:**
   Save the source code into a file named `main.go`.

2. **Build the executable:**
   Open your terminal, navigate to the directory containing `main.go`, and run the following command:
   ```bash
   go build -o dict main.go
